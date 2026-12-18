# Índice de ADRs — Horalis (2019–2025)

Este catálogo reúne as decisões arquiteturais reconstruídas da **Horalis** no formato **MADR**, com base exclusivamente no código, no histórico completo do git (2019–2025) e nos rastros recuperados (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`).

- **Status utilizados:** `Proposed`, `Accepted`, `Rejected`, `Deprecated`, `Superseded`.
- **Lacunas documentais:** onde as fontes não informam o motivo ou as alternativas avaliadas, a ADR usa explicitamente **`Needs Input`** em vez de especular.
- **Divergências entre fontes:** onde as fontes discordam sobre o porquê ou o desenho de uma decisão (caso da [ADR-011](ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md)), a divergência e o critério de escolha da fonte adotada estão registrados na própria ADR.

---

## Linha do Tempo das ADRs

| Nº | Título | Status | Data | Relações |
|----|--------|--------|------|----------|
| 001 | [Adotar monólito PHP com Laravel e renderização server-side em Blade](ADR-001-monolito-laravel-com-blade.md) | `Accepted` | 2019-04-02 | — |
| 002 | [Isolar dados de multi-tenancy por schema por clínica no PostgreSQL](ADR-002-multi-tenancy-schema-por-clinica.md) | `Superseded` | 2019-04-02 | `superseded by` [ADR-011](ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md) |
| 003 | [Processar lembretes de forma assíncrona com fila Redis e worker dedicado](ADR-003-fila-redis-e-worker-para-lembretes.md) | `Accepted` | 2020-02-12 | — |
| 004 | [Abstrair canais de lembrete com interface CanalLembrete e adotar SMS via Twilio](ADR-004-interface-canais-lembrete-e-sms-twilio.md) | `Accepted` | 2020-03-10 | `depends on` [ADR-003](ADR-003-fila-redis-e-worker-para-lembretes.md); `amended by` [ADR-013](ADR-013-whatsapp-cloud-api-principal-com-fallback-sms.md) |
| 005 | [Expor API REST versionada na URL (/api/v1) no mesmo monólito para o app do paciente](ADR-005-api-rest-versionada-url-no-monolito.md) | `Accepted` | 2021-02-17 | `depends on` [ADR-001](ADR-001-monolito-laravel-com-blade.md) |
| 006 | [Autenticar pacientes na API com Laravel Sanctum (tokens opacos por dispositivo)](ADR-006-autenticacao-api-com-laravel-sanctum.md) | `Accepted` | 2021-02-17 | `depends on` [ADR-005](ADR-005-api-rest-versionada-url-no-monolito.md); `relates to` [ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md), [ADR-011](ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md) |
| 007 | [Migrar infraestrutura de VPS única para AWS com serviços gerenciados e scheduler dedicado](ADR-007-migracao-infraestrutura-vps-para-aws.md) | `Accepted` | 2021-06-07 | `relates to` [ADR-003](ADR-003-fila-redis-e-worker-para-lembretes.md) |
| 008 | [Armazenar anexos de agendamentos no Amazon S3 com URLs pré-assinadas](ADR-008-armazenamento-anexos-s3-url-pre-assinada.md) | `Accepted` | 2021-08-10 | `depends on` [ADR-007](ADR-007-migracao-infraestrutura-vps-para-aws.md); `relates to` [ADR-009](ADR-009-sessoes-http-no-redis.md) |
| 009 | [Armazenar sessões HTTP do painel no Redis](ADR-009-sessoes-http-no-redis.md) | `Accepted` | 2021-08-10 | `depends on` [ADR-007](ADR-007-migracao-infraestrutura-vps-para-aws.md), [ADR-003](ADR-003-fila-redis-e-worker-para-lembretes.md); `relates to` [ADR-008](ADR-008-armazenamento-anexos-s3-url-pre-assinada.md) |
| 010 | [Criptografar CPF e notas clínicas em nível de campo com busca via cpf_hash (HMAC-SHA256)](ADR-010-criptografia-por-campo-e-hash-cpf.md) | `Accepted` | 2022-05-04 | — |
| 011 | [Unificar multi-tenancy em schema único com coluna tenant_id e escopo global na aplicação](ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md) | `Accepted` | 2022-05-20 | `supersedes` [ADR-002](ADR-002-multi-tenancy-schema-por-clinica.md); `depends on` [ADR-010](ADR-010-criptografia-por-campo-e-hash-cpf.md); `relates to` [ADR-006](ADR-006-autenticacao-api-com-laravel-sanctum.md) |
| 012 | [Desacoplar efeitos colaterais de agendamento com eventos de domínio e listeners](ADR-012-eventos-de-dominio-mudanca-status-agendamento.md) | `Accepted` | 2022-10-04 | — |
| 013 | [Adotar WhatsApp via Meta Cloud API direta como canal principal de lembretes com fallback para SMS](ADR-013-whatsapp-cloud-api-principal-com-fallback-sms.md) | `Accepted` | 2023-09-12 | `amends` [ADR-004](ADR-004-interface-canais-lembrete-e-sms-twilio.md); `depends on` [ADR-003](ADR-003-fila-redis-e-worker-para-lembretes.md) |

---

## Grafo de Relações entre ADRs

O diagrama abaixo reflete exatamente todas as relações declaradas nos metadados das ADRs (uma seta por par de ADRs relacionadas):

```mermaid
flowchart TD
    ADR001["ADR-001: Monólito Laravel e Blade (Accepted)"]
    ADR002["ADR-002: Multi-tenancy por Schema (Superseded)"]
    ADR003["ADR-003: Fila Redis e Worker (Accepted)"]
    ADR004["ADR-004: Interface CanalLembrete e SMS Twilio (Accepted)"]
    ADR005["ADR-005: API REST /api/v1 no Monólito (Accepted)"]
    ADR006["ADR-006: Autenticação API com Sanctum (Accepted)"]
    ADR007["ADR-007: Migração VPS para AWS (Accepted)"]
    ADR008["ADR-008: Anexos no S3 com URL Pré-assinada (Accepted)"]
    ADR009["ADR-009: Sessões HTTP no Redis (Accepted)"]
    ADR010["ADR-010: Criptografia por Campo e cpf_hash (Accepted)"]
    ADR011["ADR-011: Multi-tenancy Schema Único tenant_id (Accepted)"]
    ADR012["ADR-012: Eventos de Domínio Agendamento (Accepted)"]
    ADR013["ADR-013: WhatsApp Cloud API e Fallback SMS (Accepted)"]

    ADR004 -->|depends on| ADR003
    ADR005 -->|depends on| ADR001
    ADR006 -->|depends on| ADR005
    ADR006 -.->|relates to| ADR002
    ADR007 -.->|relates to| ADR003
    ADR008 -->|depends on| ADR007
    ADR008 -.->|relates to| ADR009
    ADR009 -->|depends on| ADR007
    ADR009 -->|depends on| ADR003
    ADR011 -->|supersedes| ADR002
    ADR011 -->|depends on| ADR010
    ADR011 -.->|relates to| ADR006
    ADR013 -->|amends| ADR004
    ADR013 -->|depends on| ADR003

    style ADR002 fill:#f5f5f5,stroke:#999,stroke-dasharray: 5 5,color:#666
```

---

## Candidatos Avaliados e Descartados (Regra dos 3 Es)

Pela **regra dos 3 Es**, uma decisão pede ADR somente quando é simultaneamente **Estrutural** (altera fronteiras, módulos, dados, contratos ou topologia), **Evidente** (escolha arquitetural deliberada e significativa, não bugfix ou detalhe operacional rotineiro) e **Estável** (difícil ou custosa de reverter no futuro). Os candidatos abaixo foram analisados no histórico e nos rastros e descartados por falharem nesses critérios:

| Candidato avaliado | Evidência | Avaliação pelos 3 Es (por que ficou de fora) |
|--------------------|-----------|----------------------------------------------|
| **Prova de conceito (POC) de busca de pacientes com Laravel Scout e Meilisearch** | Commits da POC `a08461f`, `0494bd3` (`2023-05-16`), `8629f57` (`2023-05-18`) e reverts `a9de541`, `307e564`, `c99efbb` (`2023-06-06`); `contexto/slack/geral.md` (`2023-05-09` a `2023-06-07`) | **Não Estável, não Estrutural no sistema atual:** experimento temporário aprovado como teste de duas semanas e revertido integralmente em três commits (`a9de541`, `307e564`, `c99efbb`) antes de se consolidar, sem deixar vestígios no código ou na topologia vigentes (a busca por nome permaneceu no PostgreSQL). Uma POC descartada e trivialmente revertida não atende ao critério de estabilidade nem altera de forma duradoura a estrutura do sistema. |
| **Troca do `php-cs-fixer` pelo Laravel Pint** | Commits `d179407` e `97ab0bf` (`2023-01-10`); `contexto/slack/geral.md` (`2023-01-10`) | **Não Estrutural, não Estável:** ferramenta de formatação de estilo em tempo de desenvolvimento (`pint.json`). Não afeta arquitetura, contratos ou execução em produção e pode ser trocada facilmente. |
| **Ajuste de `timeout`, `tries` e `backoff` dos jobs de lembrete e worker** | Commit `83763e2` (`2024-03-12`); `contexto/slack/arquitetura.md` (`2024-03-12`) | **Não Estrutural, não Estável:** calibração operacional de parâmetros de resiliência (`$timeout = 30`, `$tries = 3`, `$backoff = [30, 120, 300]`, `--timeout=60`) sobre a fila já decidida na ADR-003; ajustável em poucas linhas sem impacto estrutural. |
| **Correção do fuso horário no disparo de lembretes (3h adiantados)** | Commit `81c9949` (`2022-11-08`); `contexto/slack/geral.md` (`2022-11-08`) | **Não Estrutural, não Evidente:** correção de bug (hotfix) substituindo `now()` em UTC do PostgreSQL pelo horário da clínica calculado em PHP. Não constitui escolha arquitetural. |
| **Upgrades rotineiros de Laravel, PHP, PostgreSQL e Redis** | Commits `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`, `3962b4f`, `c83bd4a`; `contexto/slack/arquitetura.md` (`2023-07-05`) | **Não Estrutural:** atualizações periódicas de ciclo de vida de framework, runtime e imagens de banco sem mudança de arquitetura ou contrato (como registrado por Rafael Lima em 2023-07-05: *"nada, só dependência"*). |
| **Extração do serviço `App\Agenda\Disponibilidade`** | Commits `e3b2252` (`2025-01-21`) e `8cd4f7d` (`2025-02-18`) | **Não Estrutural, não Estável:** refatoração interna para eliminar duplicação de lógica de horários livres entre painel e API dentro do mesmo monólito; não altera fronteiras de sistema nem contratos externos e é facilmente reversível. |
| **Habilitação de compressão `gzip` no Nginx** | Commit `239b90b` (`2024-11-12`) | **Não Estrutural, não Estável:** ajuste pontual de duas diretivas em `docker/nginx/default.conf` para compressão HTTP de resposta, trivialmente reversível. |
| **Substituição de MinIO por Adobe S3Mock no `docker-compose.yml` de dev** | Commit `23ac85a` (`2025-07-08`) | **Não Estrutural, não Estável:** mudança restrita ao emulador local de S3 no ambiente de desenvolvimento para inicializar o bucket automaticamente; não altera o protocolo S3 nem o ambiente de produção. |
| **Lock pessimista com retorno 409 na marcação pela API** | Commit `7be0a67` (`2021-04-06`) | **Não Estrutural, não Evidente:** correção pontual de concorrência (`fix(api)`) localizada em um único método de controller (`Api\V1\AgendamentoController::store`), sem definir padrão transversal (o painel web nem sequer adota o mesmo lock). |
