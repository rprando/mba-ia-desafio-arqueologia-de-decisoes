# ADR-006: Autenticar pacientes na API com Laravel Sanctum (tokens opacos por dispositivo)

- **Status:** Accepted
- **Date:** 2021-02-17
- **Depends on:** [ADR-005](ADR-005-api-rest-versionada-url-no-monolito.md)
- **Relates to:** [ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md), [ADR-011](ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md)

## Contexto

Com a criação da API REST `/api/v1` para o aplicativo mobile do paciente ([ADR-005](ADR-005-api-rest-versionada-url-no-monolito.md)), era necessário definir o mecanismo de autenticação dos pacientes, distinto da sessão por cookie usada pela equipe da clínica no painel Blade. Um requisito crítico levantado durante a discussão foi a capacidade de revogar imediatamente o acesso em cenários como perda de celular pelo paciente ou bloqueio pela clínica.

Na época da decisão (fevereiro de 2021), o banco ainda operava com um schema por clínica ([ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md)), o que também exigia definir onde armazenar os tokens e como identificar a clínica antes da autenticação.

## Opções Consideradas

- **Opção 1 — Laravel Sanctum com tokens opacos armazenados no banco (um token por dispositivo):** pacote oficial do Laravel que persiste tokens na tabela `personal_access_tokens`, permitindo revogação imediata simplesmente removendo o registro do banco.
- **Opção 2 — JWT stateless com tymon/jwt-auth (com blacklist em cache ou tokens curtos + refresh token):** proposta inicial de Beatriz Nogueira com base em experiência anterior. Descartada após Juliana Prado apontar a dificuldade de revogação em tokens stateless e Rafael Lima observar que adicionar blacklist/refresh equivaleria a reinventar sessão sobre JWT, além de introduzir dependência de terceiros.
- **Needs Input:** Os rastros não registram se alternativas oficiais mais pesadas como Laravel Passport (OAuth2) foram consideradas.

## Decisão

Adotar o **Laravel Sanctum** para autenticação da API `/api/v1`, emitindo **tokens Bearer opacos por dispositivo** no endpoint `POST /api/v1/auth/token` para o model `Paciente` (`HasApiTokens`), com persistência em `personal_access_tokens`.

Inicialmente (sob a [ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md)), os tokens ficavam no schema da clínica e o app enviava o cabeçalho `X-Clinica`. Após a unificação do banco ([ADR-011](ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md)), o cabeçalho `X-Clinica` foi removido em `9356b12` e o tenant passou a ser derivado diretamente do paciente dono do token autenticado.

## Consequências

### Positivas
- Permite revogação imediata e granular por dispositivo diretamente no banco de dados.
- Utiliza pacote oficial mantido pelo ecossistema Laravel, reduzindo risco de abandono de dependência externa durante upgrades de versão do framework (Laravel 8 → 9 → 10).
- Simplificou a resolução do tenant na API após a unificação do banco, eliminando o cabeçalho `X-Clinica`.

### Negativas
- Toda requisição autenticada na API exige consulta à tabela `personal_access_tokens` no PostgreSQL (ao contrário de validação puramente criptográfica em memória).
- Na configuração atual (`config/sanctum.php`), `expiration` está definido como `null`, fazendo com que tokens emitidos não expirem automaticamente sem revogação explícita.
- **Needs Input:** As fontes não informam se manter `expiration => null` (sem expiração automática) e não expor endpoint de logout/revogação na API foram escolhas deliberadas ou apenas o padrão inicial do pacote não alterado.

## Evidências

### Commits
- `4381c6b` (`2021-03-02`): `feat(api): instala sanctum` — adiciona o pacote Sanctum ao `composer.json`, cria `config/sanctum.php` e a migration `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- `e75f608` (`2021-03-04`): `feat(api): login do paciente por token` — implementa `app/Http/Controllers/Api/V1/AuthController.php` e adiciona `HasApiTokens` e `senha` em `app/Models/Paciente.php`.
- `9356b12` (`2022-07-12`): `fix(api): tenant identificado pelo dono do token` — remove `app/Http/Middleware/IdentificarTenantPorCabecalho.php` e passa a usar o middleware `tenant` com base no dono do token Sanctum.

### Arquivos do repositório
- `app/Http/Controllers/Api/V1/AuthController.php` — valida credenciais do paciente por clínica e emite token Sanctum por dispositivo.
- `app/Models/Paciente.php` — utiliza o trait `Laravel\Sanctum\HasApiTokens`.
- `config/sanctum.php` — configuração do Sanctum.
- `routes/api.php` — protege os endpoints v1 com o middleware `auth:sanctum`.
- `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php` — tabela de tokens opacos.

### Rastros
- `contexto/slack/arquitetura.md` (`2021-02-17` e `2021-02-18`, Beatriz Nogueira, Juliana Prado, Rafael Lima) — registra a avaliação de JWT (tymon/jwt-auth) vs. Sanctum, o requisito de revogação e a decisão inicial de `X-Clinica`.
