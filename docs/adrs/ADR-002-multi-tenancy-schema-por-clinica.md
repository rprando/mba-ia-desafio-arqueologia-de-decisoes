# ADR-002: Isolar dados de multi-tenancy por schema por clínica no PostgreSQL

- **Status:** Superseded
- **Date:** 2019-04-02
- **Superseded by:** [ADR-011](ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md)

## Contexto

A Horalis armazena dados de saúde de pacientes (consultas, anexos de exames e notas clínicas), classificados como dados pessoais sensíveis pela LGPD. Na reunião de kickoff técnico de 2019-04-02, a CEO Helena Duarte trouxe a orientação do advogado da empresa (Dr. Otávio) recomendando o maior isolamento viável entre clínicas para que um erro de programação não expusesse pacientes de uma clínica a outra.

## Opções Consideradas

- **Opção 1 — Um schema por clínica no PostgreSQL (`clinica_<slug>`):** mantém apenas `tenants` e `users` no schema `public` e cria um schema isolado por clínica contendo as tabelas operacionais (`profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `pacientes`, `agendamentos`, `anexos`), com o middleware trocando o `search_path` a cada requisição.
- **Opção 2 — Schema único com coluna `clinica_id` em cada tabela e filtro nas consultas:** descartada no kickoff pelo risco de vazamento de dados entre clínicas caso uma única consulta esquecesse o filtro de clínica.

## Decisão

Adotar multi-tenancy baseado em **um schema PostgreSQL por clínica** (`clinica_<slug>`), com:
- middleware `DefinirSchemaTenant` configurando o `search_path` para `clinica_<slug>, public` conforme o usuário autenticado;
- migrations das tabelas de clínica separadas em `database/migrations/tenant` e executadas via comando `php artisan tenants:migrate`;
- provisionamento de novas clínicas pelo comando `php artisan tenants:criar`.

## Consequências

### Positivas
- Forneceu isolamento físico de tabelas entre clínicas desde o MVP, reduzindo o risco de vazamento acidental por ausência de cláusula `WHERE` em consultas.
- Atendeu diretamente à orientação jurídica inicial referente à LGPD sem exigir um banco de dados separado por cliente.

### Negativas
- O tempo de execução de migrations passou a crescer linearmente com o número de clínicas porque `tenants:migrate` executava schema por schema em sequência.
- Em 2022-04-12, com 380 clínicas, a migration da release 2.14 levou cerca de 5h30 para percorrer todos os schemas, gerando estado misto em produção e erros HTTP 500 generalizados para clínicas ainda não migradas.
- Exigiu comandos operacionais customizados (`tenants:migrate`, `tenants:criar`) e tratamento específico de roteamento de tenant na API (cabeçalho `X-Clinica`), levando à sua substituição pela [ADR-011](ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md).

## Evidências

### Commits
- `3b304c1` (`2019-05-06`): `wip tenancy` — inicia a estrutura de tenants.
- `7a4da6a` (`2019-05-08`): `schema por clinica: migrations da clinica separadas e search_path no middleware` — implementa `DefinirSchemaTenant`, `GerenciadorSchemas` e separa as migrations de tenant.
- `797ec44` (`2019-05-10`): `comando tenants:migrate` — cria `TenantsMigrate`.
- `47031f4` (`2019-05-17`): `comando pra criar clinica nova (tenants:criar)` — cria `CriarTenant`.
- `827b1b7` (`2022-06-28`): `refactor: remove schema por clínica` — remove os artefatos desse modelo após a migração para schema único.

### Arquivos do repositório
- `app/Http/Middleware/DefinirSchemaTenant.php` — middleware que alternava o `search_path` do PostgreSQL (removido em `827b1b7`).
- `app/Tenancy/GerenciadorSchemas.php` — gerenciador de schemas por clínica (removido em `827b1b7`).
- `app/Console/Commands/TenantsMigrate.php` — comando de migração iterativa por schema (removido em `827b1b7`).
- `app/Console/Commands/CriarTenant.php` — comando de criação de clínica e schema (removido em `827b1b7`).

### Rastros
- `contexto/atas/2019-04-02-kickoff-tecnico.md` (`2019-04-02`) — documenta a orientação jurídica (Dr. Otávio), a decisão pelo schema por clínica e o descarte de `clinica_id`.
- `docs/ARQUITETURA.md` (`2019-07`, Rafael Lima) — detalha o funcionamento de `clinica_<slug>`, `DefinirSchemaTenant` e `tenants:migrate`.
- `contexto/slack/arquitetura.md` (`2019-05-14`) — confirma testes do middleware `search_path` e `tenants:migrate`.
- `docs/postmortems/2022-04-12-deploy-travado.md` (`2022-04-14`, Thiago Fonseca) — documenta o incidente de 5h30 causado pelas limitações desse modelo com 380 schemas.
