# ADR-011: Unificar multi-tenancy em schema único com coluna tenant_id e escopo global na aplicação

- **Status:** Accepted
- **Date:** 2022-05-20
- **Supersedes:** [ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md)
- **Depends on:** [ADR-010](ADR-010-criptografia-por-campo-e-hash-cpf.md)
- **Relates to:** [ADR-006](ADR-006-autenticacao-api-com-laravel-sanctum.md)

## Contexto

Em 2022-04-12, o deploy da release 2.14 (adição da coluna `convenio` em `agendamentos`) precisou aplicar a migration em 380 schemas `clinica_<slug>` sequencialmente via `php artisan tenants:migrate` ([ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md)). O processo levou cerca de 5h30, expondo todas as 380 clínicas a erros HTTP 500 por conviverem em estado misto (código novo no ar com schemas antigos), gerando 112 chamados de suporte e atraso/perda de lembretes.

Com a previsão comercial de superar 600 clínicas até o fim de 2023, o postmortem (`docs/postmortems/2022-04-12-deploy-travado.md`) definiu a ação de reavaliar o modelo de multi-tenancy para resolver dois problemas estruturais: (1) o tempo de migration crescendo linearmente com o número de clínicas e (2) o estado misto durante deploys. A reunião de engenharia de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`) consolidou a decisão, condicionada à entrada prévia em produção da criptografia de dados sensíveis ([ADR-010](ADR-010-criptografia-por-campo-e-hash-cpf.md)).

### Divergências entre fontes

1. **Divergência sobre o motivo principal da unificação (deploy vs. economia no RDS):**
   - **Fonte A (`contexto/atas/2022-05-20-reuniao-tenancy.md` e `docs/postmortems/2022-04-12-deploy-travado.md`, abril–maio de 2022):** registros contemporâneos à decisão afirmam explicitamente que o motivo foi resolver o tempo linear de migrations e o estado misto em deploy. Na ata de 2022-05-20, Thiago Fonseca cita que reduzir o tamanho da instância do RDS seria um "efeito colateral bem-vindo", e a ata registra literalmente: **"Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."**
   - **Fonte B (`contexto/slack/geral.md`, `2023-10-17`):** quase um ano e meio depois, ao montar slides para o conselho, Helena Duarte escreve *"a unificação do banco foi pra economizar no RDS"*, e Thiago Fonseca responde brevemente *"sim, a conta caiu bastante depois disso"*.
   - **Fonte adotada e justificativa:** Adotou-se a **Fonte A** (ata técnica contemporânea corroborada pelo postmortem), por serem documentos primários redigidos no momento da decisão pelos responsáveis técnicos, enquanto a mensagem no `#geral` em 2023-10-17 é um relato retrospectivo em contexto executivo que confunde o efeito colateral financeiro posterior com a motivação original.

2. **Divergência entre ata e implementação sobre `tenant_id` no payload dos jobs:**
   - **Fonte A (`contexto/atas/2022-05-20-reuniao-tenancy.md`):** descreve que *"os jobs carregam o `tenant_id` no payload"*.
   - **Fonte B (código em `827b1b7` e `HEAD`, `app/Jobs/EnviarLembreteAgendamento.php`):** o commit `827b1b7` removeu `$tenantId` do construtor do job, mantendo apenas `int $agendamentoId` e consultando `Agendamento` sem `TenantContext`.
   - **Fonte adotada e justificativa:** Para o desenho acordado em reunião, registra-se a ata; para o comportamento efetivamente implementado, adota-se o **código** como fonte de verdade (documentando o risco correspondente no HLD).

## Opções Consideradas

- **Opção (a) — Manter schema por clínica e paralelizar `tenants:migrate` com workers:** prototipada por Juliana Prado (8 processos em paralelo reduziriam 5h30 para ~50 minutos). Descartada porque apenas atenua o sintoma sem mudar a natureza do problema: o tempo continua crescendo com o número de clínicas, o estado misto no deploy permanece e criar índices em paralelo degradaria o banco para todos os clientes.
- **Opção (b) — Um banco de dados por clínica:** levantada por Thiago Fonseca por completude. Descartada por agravar o problema de migrations (380 bancos separados) e multiplicar conexões e custos no RDS, onde o limite de conexões já preocupava.
- **Opção (c) — Schema único com Row Level Security (RLS) no PostgreSQL:** trazida por Beatriz Nogueira. Descartada por dois motivos: (1) conflito com pool de conexões — risco de variável de sessão vazar entre requisições/jobs se uma conexão reaproveitada não for limpa; e (2) falta de domínio do time em operar e testar políticas RLS com segurança em produção.
- **Opção (d) — Schema único (`public`) com coluna `tenant_id` e escopo global na aplicação (`BelongsToTenant`):** escolhida por resolver de forma definitiva os dois problemas: cada migration executa uma única vez independentemente do número de clínicas e elimina o estado misto em deploy.

## Decisão

Substituir o isolamento por schema ([ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md)) por **multi-tenancy em schema único (`public`) com discriminador `tenant_id` em todas as tabelas da clínica** e isolamento lógico na aplicação:
- adicionar `tenant_id` (com foreign key e índice) às tabelas da clínica unificadas no schema `public`;
- aplicar o trait `App\Tenancy\BelongsToTenant` e o escopo global `App\Tenancy\TenantScope` nos models de domínio, abastecidos pelo singleton `App\Tenancy\TenantContext`;
- resolver o tenant da requisição no middleware `IdentificarTenant` (a partir do usuário logado no painel ou do paciente dono do token Sanctum na API, eliminando o cabeçalho `X-Clinica` em `9356b12`);
- migrar os dados existentes em janela de sábado via comando temporário `UnificarSchemas`, remover `DefinirSchemaTenant`, `GerenciadorSchemas`, `TenantsMigrate`, `CriarTenant` e a coluna `tenants.schema`, voltando ao fluxo padrão `php artisan migrate`;
- manter a execução condicional à finalização prévia da criptografia por campo ([ADR-010](ADR-010-criptografia-por-campo-e-hash-cpf.md)) e adicionar suíte automatizada de testes de isolamento entre clínicas (`IsolamentoEntreClinicasTest`).

## Consequências

### Positivas
- Migrations passaram a executar uma única vez para todas as clínicas em tempo independente da quantidade de clientes (permitindo escalar até 900 clínicas ativas em fevereiro de 2025), eliminando o estado misto em deploys.
- Eliminou comandos customizados de migração/provisionamento de schemas e simplificou a identificação de tenant na API ([ADR-006](ADR-006-autenticacao-api-com-laravel-sanctum.md), commit `9356b12`).
- Como efeito colateral (não motivador), reduziu metadados e conexões no banco, possibilitando redução posterior no custo da instância RDS.

### Negativas
- Removeu o isolamento físico por schema: qualquer consulta que contorne o Eloquent (`DB::table`, SQL cru, `withoutGlobalScopes`) ou rode fora de uma requisição HTTP sem `TenantContext` ativo (como commands/jobs — incluindo `EnviarLembreteAgendamento`, que não recebeu `tenant_id` no payload) precisa filtrar `tenant_id` explicitamente sob risco de vazamento entre clínicas.
- A reescrita do comando `lembretes:enfileirar` durante a unificação introduziu temporariamente um bug de fuso horário (`now()` em UTC do Postgres), corrigido posteriormente em `81c9949` (`2022-11-08`).

## Evidências

### Commits
- `396964c` (`2022-06-07`): `feat: escopo global de tenant nos models` — cria `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantContext.php` e `app/Tenancy/TenantScope.php`.
- `e75b0d0` (`2022-06-08`): `feat: middleware IdentificarTenant` — cria `app/Http/Middleware/IdentificarTenant.php`.
- `08fab1a` (`2022-06-09`): `feat: tabelas da clínica no schema public com tenant_id` — consolida migrations e cria `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`.
- `f60eb60` (`2022-06-14`): `chore: comando para copiar os dados dos schemas` — cria `app/Console/Commands/UnificarSchemas.php` (removido após uso em `d7a7363`).
- `f61f605` (`2022-06-21`): `test: isolamento entre clínicas` — adiciona `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- `827b1b7` (`2022-06-28`): `refactor: remove schema por clínica` — remove `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php` e a coluna `tenants.schema`.
- `9356b12` (`2022-07-12`): `fix(api): tenant identificado pelo dono do token` — remove `app/Http/Middleware/IdentificarTenantPorCabecalho.php`.

### Arquivos do repositório
- `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantContext.php`, `app/Tenancy/TenantScope.php` — mecanismo de escopo global e preenchimento automático de `tenant_id`.
- `app/Http/Middleware/IdentificarTenant.php` — middleware que popula `TenantContext` por requisição autenticada.
- `app/Jobs/EnviarLembreteAgendamento.php` — comprova a divergência de implementação (recebe apenas `agendamentoId`, sem `tenant_id` no payload).
- `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` — adiciona `tenant_id` às tabelas da clínica.
- `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php` — remove a coluna `schema` de `tenants`.
- `app/Console/Commands/UnificarSchemas.php` — comando temporário de cópia dos dados (removido em `d7a7363`).
- `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` — testes automatizados de isolamento entre clínicas.

### Rastros
- `docs/postmortems/2022-04-12-deploy-travado.md` (`2022-04-14`, Thiago Fonseca) — detalha o incidente de 5h30 com 380 schemas e cria a ação de reavaliar o multi-tenancy.
- `contexto/atas/2022-05-20-reuniao-tenancy.md` (`2022-05-20`, Marcos Teixeira) — registra as 4 opções avaliadas, a escolha de schema único + `tenant_id`, a condição da criptografia e o registro explícito de que economia no RDS não foi o motivo.
- `contexto/slack/arquitetura.md` (`2022-06-27`, Thiago Fonseca) — confirma a conclusão da janela de migração com contagens batendo.
- `contexto/slack/geral.md` (`2023-10-17`, Helena Duarte e Thiago Fonseca) — registra a visão divergente atribuindo a mudança à economia no RDS.
