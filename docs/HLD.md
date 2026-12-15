# High Level Design (HLD) — Horalis (Estado Atual)

> Este documento retrata a arquitetura da **Horalis** exatamente como ela se encontra no `HEAD` do repositório (PHP 8.2 / Laravel 10), conferida diretamente no código-fonte, nas migrations e nas configurações. Decisões arquiteturais vigentes são referenciadas pelas respectivas ADRs em [docs/adrs/](adrs/README.md).

---

## 1. Objetivo Técnico

A **Horalis** é uma plataforma SaaS multi-tenant de gestão de agendamentos para clínicas médicas e odontológicas (atendendo centenas de clínicas — mais de 900 ativas segundo registro de fevereiro de 2025). Tecnicamente, o sistema provê em uma única base de código:

1. **Painel web server-side** para a equipe das clínicas (administradores, recepção e profissionais de saúde) gerenciar agenda diária, marcações, alterações de status, cadastro e busca de pacientes (por nome ou CPF), anexos de exames/documentos, lista de espera e consulta de profissionais/disponibilidades.
2. **API REST versionada (`/api/v1`)** consumida pelo aplicativo mobile externo do paciente (fora deste repositório) para autenticação por dispositivo, consulta de horários livres, marcação, reagendamento, listagem paginada e cancelamento de consultas.
3. **Motor assíncrono de lembretes de consultas**, que identifica agendamentos ativos nas próximas 24 horas (respeitando o fuso horário de cada clínica) e envia notificações via WhatsApp (canal primário com opt-in) com fallback automático para SMS.
4. **Utilitários administrativos via CLI** para relatórios de absenteísmo por profissional (`relatorios:faltas`) e rotina idempotente de criptografia retroativa (`pacientes:criptografar`).

---

## 2. Arquitetura Geral

A Horalis segue o estilo de **monólito modular em PHP 8.2 com Laravel 10** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)), renderizando o painel em Blade sem front-end SPA separado e hospedando a API REST `/api/v1` no mesmo deploy ([ADR-005](adrs/ADR-005-api-rest-versionada-url-no-monolito.md)).

A topologia de execução em produção roda na **AWS** com serviços gerenciados e contêineres especializados ([ADR-007](adrs/ADR-007-migracao-infraestrutura-vps-para-aws.md)), espelhada no `docker-compose.yml` de desenvolvimento pelos **7 contêineres** abaixo:

| Container / Serviço | Tecnologia (Dev / Produção) | Responsabilidade |
|---------------------|-----------------------------|------------------|
| **Reverse Proxy (`nginx`)** | `nginx:1.27.5-alpine` (atrás de Load Balancer na AWS) | Terminação/roteamento HTTP, compressão `gzip`, entrega de ativos estáticos (`public/css/painel.css`), limite de upload de 20 MB e encaminhamento FastCGI (`app:9000`). |
| **Aplicação Web/API (`app`)** | PHP 8.2.34-FPM + Laravel 10 | Serve o painel Blade (`routes/web.php`), a API REST `/api/v1` (`routes/api.php`) e o endpoint `/health`. Camada stateless graças a sessões no Redis e anexos no S3. |
| **Worker de Filas (`worker`)** | Mesma imagem `app` (`queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`) | Consome jobs assíncronos das filas `notificacoes` e `default` no Redis ([ADR-003](adrs/ADR-003-fila-redis-e-worker-para-lembretes.md)). |
| **Agendador (`scheduler`)** | Mesma imagem `app` (`php artisan schedule:work`) | Executa tarefas recorrentes do `Console\Kernel` — atualmente `lembretes:enfileirar` a cada 10 minutos com `withoutOverlapping()` ([ADR-007](adrs/ADR-007-migracao-infraestrutura-vps-para-aws.md)). |
| **Banco de Dados (`postgres`)** | PostgreSQL 16 (dev) / Amazon RDS (prod) | Persistência relacional em schema único `public` com isolamento multi-tenant via `tenant_id` ([ADR-011](adrs/ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md)), tokens Sanctum e `failed_jobs`. |
| **Cache, Filas e Sessões (`redis`)** | Redis 7.2 (dev) / Amazon ElastiCache (prod) | Broker de filas e locks distribuídos/`withoutOverlapping` (`db 0`, conexão `default`); sessões HTTP do painel ([ADR-009](adrs/ADR-009-sessoes-http-no-redis.md)) e cache de deduplicação/rate limiting (`db 1`, conexão `cache`). |
| **Object Storage (`s3`)** | Amazon S3 (prod) / `adobe/s3mock:4.7.0` (dev) | Bucket privado `horalis-anexos` para exames e documentos anexados, servidos via URLs pré-assinadas de 10 minutos ([ADR-008](adrs/ADR-008-armazenamento-anexos-s3-url-pre-assinada.md)). |

**Integrações externas ativas:**
- **Meta WhatsApp Cloud API** (`graph.facebook.com`, v18.0): canal principal de envio de lembretes ([ADR-014](adrs/ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md)).
- **Twilio SMS API** (`api.twilio.com`): canal de fallback para lembretes ([ADR-004](adrs/ADR-004-interface-canais-lembrete-e-sms-twilio.md), [ADR-014](adrs/ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md)).
- **Sentry** (`sentry/sentry-laravel` v4): rastreamento centralizado de exceções não tratadas.

---

## 3. Componentes

Dentro do contêiner da aplicação Laravel (`app/`, compartilhado em imagem com `worker` e `scheduler`), os módulos organizam-se da seguinte forma:

| Componente | Localização principal | Responsabilidade |
|------------|-----------------------|------------------|
| **Painel Web (Controllers + Blade)** | `app/Http/Controllers/` (`AgendaController`, `AgendamentoController`, `PacienteController`, `ProfissionalController`, `AnexoController`, `ListaEsperaController`, `Auth\LoginController`), `resources/views/` | Fluxos HTTP renderizados no servidor para a equipe da clínica, protegidos por sessão web + middleware `tenant`. |
| **API REST v1** | `app/Http/Controllers/Api/V1/` (`AuthController`, `HorarioController`, `AgendamentoController`), `app/Http/Resources/AgendamentoResource.php` | Endpoints JSON versionados sob `/api/v1` ([ADR-005](adrs/ADR-005-api-rest-versionada-url-no-monolito.md)) autenticados com Sanctum ([ADR-006](adrs/ADR-006-autenticacao-api-com-laravel-sanctum.md)). |
| **Multi-tenancy Lógico** | `app/Tenancy/` (`TenantContext`, `TenantScope`, `BelongsToTenant`), `app/Http/Middleware/IdentificarTenant.php` | Identifica a clínica a partir do usuário/paciente autenticado, armazena no singleton por requisição e aplica escopo global + preenchimento automático de `tenant_id` nos models ([ADR-011](adrs/ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md)). |
| **Serviço de Disponibilidade** | `app/Agenda/Disponibilidade.php`, `config/feriados.php` | Calcula slots livres a partir de disponibilidades semanais, feriados fixos/móveis, bloqueios e agendamentos não cancelados; verifica conflitos de horário para painel e API. |
| **Armazenamento de Anexos** | `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php` | Salva arquivos no disco `s3` sob `tenants/{tenant_id}/agendamentos/{id}/{uuid}.{ext}` e assina localmente URLs temporárias pré-assinadas válidas por 10 minutos ([ADR-008](adrs/ADR-008-armazenamento-anexos-s3-url-pre-assinada.md)). |
| **Criptografia e Hash de CPF** | `app/Criptografia/HashCpf.php`, `app/Rules/Cpf.php`, casts em `Paciente` e `Agendamento` | Criptografa `cpf` e `notas_clinicas` em nível de campo (`encrypted` / AES-256-CBC) e calcula `cpf_hash` (HMAC-SHA256 com `CPF_HASH_KEY`) para busca exata e unicidade ([ADR-010](adrs/ADR-010-criptografia-por-campo-e-hash-cpf.md)). |
| **Eventos de Domínio e Listeners** | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` (`RegistrarMudancaDeStatus`, `AvisarListaEspera`), `app/Providers/EventServiceProvider.php` | Dispara efeitos colaterais síncronos quando `Agendamento::alterarStatus()` altera o status: registra log de auditoria e marca entradas compatíveis da lista de espera como avisadas em cancelamentos ([ADR-012](adrs/ADR-012-eventos-de-dominio-mudanca-status-agendamento.md)). |
| **Módulo de Lembretes e Canais** | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` (`CanalLembrete`, `CanalComFallback`, `FabricaDeCanais`, `WhatsAppCloud`, `SmsTwilio`, `LogCanal`, `Telefone`) | Enfileira lembretes das próximas 24h com deduplicação em cache Redis e realiza o envio no worker com cadeia `whatsapp → sms` (ou wrapper `LogCanal` quando driver=`log`) ([ADR-003](adrs/ADR-003-fila-redis-e-worker-para-lembretes.md), [ADR-004](adrs/ADR-004-interface-canais-lembrete-e-sms-twilio.md), [ADR-014](adrs/ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md)). |
| **Camada de Domínio (Models Eloquent)** | `app/Models/` (`Tenant`, `User`, `Paciente`, `Profissional`, `Servico`, `Disponibilidade`, `Bloqueio`, `Agendamento`, `Anexo`, `ListaEspera`) | Mapeamento relacional, regras de transição de status, hooks de hash de CPF e escopo global multi-tenant. |
| **Observabilidade e Exceções** | `app/Exceptions/Handler.php`, `config/sentry.php`, `config/logging.php` | Captura exceções não tratadas para o Sentry no callback `reportable` e emite logs estruturados em `stderr`/canal configurado. |
| **Comandos Operacionais CLI** | `app/Console/Commands/RelatorioFaltas.php`, `app/Console/Commands/CriptografarDadosPacientes.php` | Emite tabela de taxa de faltas por profissional no mês e oferece conversão idempotente de dados legados em texto claro. |

---

## 4. Fluxo de Requisição

### 4.1 Painel Web (Equipe da Clínica)
1. O navegador envia requisição HTTP ao `nginx`, que encaminha via FastCGI ao `app` (PHP-FPM).
2. O grupo de middleware `web` restaura a sessão do usuário a partir do **Redis** ([ADR-009](adrs/ADR-009-sessoes-http-no-redis.md)) e valida CSRF.
3. O middleware `auth` valida a sessão de `User`; em seguida, `IdentificarTenant` (`tenant`) carrega `Tenant::find($user->tenant_id)` e define o `TenantContext` da requisição ([ADR-011](adrs/ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md)).
4. O controller consulta ou grava models Eloquent (automaticamente filtrados pelo `TenantScope` via `tenant_id`), acionando serviços como `Disponibilidade`, `HashCpf`, `ArmazenamentoAnexos` ou `Agendamento::alterarStatus()` (que dispara `AgendamentoStatusAlterado` sincronamente).
5. No download de anexos (`GET /anexos/{id}`), `AnexoController::show` busca o anexo no tenant atual, assina localmente uma URL pré-assinada do **S3** válida por 10 minutos e responde com redirecionamento HTTP (`302`) para que o navegador baixe o arquivo diretamente do S3 ([ADR-008](adrs/ADR-008-armazenamento-anexos-s3-url-pre-assinada.md)). Nas demais telas, o Laravel renderiza HTML via Blade.

### 4.2 API REST `/api/v1` (App Mobile do Paciente)
1. **Login (`POST /api/v1/auth/token`):** o app envia `email`, `senha`, `clinica` (slug) e `dispositivo` opcional. `AuthController` resolve o `Tenant` pelo slug, define o `TenantContext`, valida o hash da senha do `Paciente` e gera um token Bearer opaco via **Laravel Sanctum** em `personal_access_tokens` ([ADR-006](adrs/ADR-006-autenticacao-api-com-laravel-sanctum.md)).
2. **Operações autenticadas:** o app envia `Authorization: Bearer <token>`. O grupo `api` aplica rate limiting (`throttle:api`, 60 req/min apoiado no cache Redis); `auth:sanctum` resolve o `Paciente` dono do token; `IdentificarTenant` define o `TenantContext` a partir de `$paciente->tenant_id`.
3. **Marcação / Reagendamento (`POST /api/v1/agendamentos`):** abre transação no PostgreSQL, aplica **lock pessimista** (`Profissional::where('ativo', true)->lockForUpdate()->findOrFail(...)`), valida conflito (retornando HTTP `409` se ocupado) e disponibilidade (HTTP `422` se fora da grade), cria o novo `Agendamento` e, se `reagendar_de` foi enviado, cancela o agendamento anterior via `alterarStatus(CANCELADO)` disparando `AgendamentoStatusAlterado`.

### 4.3 Fluxo Assíncrono de Lembretes
1. A cada 10 minutos, o contêiner `scheduler` dispara `php artisan lembretes:enfileirar` com trava `withoutOverlapping()` (lock distribuído no Redis `db 0`).
2. O comando percorre todos os `Tenant`s, calcula `$agora = $tenant->agora()` no fuso horário da clínica e busca agendamentos com status `agendado` ou `confirmado`, `lembrete_enviado_em IS NULL` e `inicio` dentro das próximas 24 horas.
3. Para cada agendamento elegível, tenta adquirir a chave `lembretes:enfileirado:{id}` no cache Redis (`db 1`) por 1 hora (`Cache::add`); se bem-sucedido, despacha `EnviarLembreteAgendamento` na fila `notificacoes` do Redis (`db 0`) ([ADR-003](adrs/ADR-003-fila-redis-e-worker-para-lembretes.md)).
4. O contêiner `worker` (`--tries=3 --timeout=60`) consome o job (`$timeout = 30`, `$tries = 3`, `$backoff = [30, 120, 300]`), recarrega o agendamento e confere idempotência (`ativo()` e `lembrete_enviado_em === null`).
5. O job invoca `CanalLembrete` (`CanalComFallback` montado por `FabricaDeCanais`): tenta **WhatsApp Cloud API** se o paciente tiver `aceita_whatsapp = true` e telefone; caso não aceite ou ocorra erro HTTP, faz fallback para **Twilio SMS** ([ADR-014](adrs/ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md)).
6. Em sucesso, grava `lembrete_enviado_em = now()`. Se todos os canais falharem, lança `FalhaNoEnvioDoLembrete`, acionando retentativas com backoff e, esgotadas as 3 tentativas, gravação em `failed_jobs` e reporte ao Sentry.

---

## 5. Modelo de Dados

Todas as tabelas residem no **schema único `public`** do PostgreSQL 16 ([ADR-011](adrs/ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md)). O isolamento entre clínicas é feito por chave estrangeira `tenant_id` (indexada) nas tabelas de domínio.

| Tabela | Multi-tenant (`tenant_id`) | Principais colunas e regras |
|--------|----------------------------|-----------------------------|
| `tenants` | Raiz | `id`, `nome`, `slug` (único), `timezone` (padrão `America/Sao_Paulo`). |
| `users` | Sim (indexado) | `id`, `tenant_id`, `name`, `email` (único global), `password` (hash), `papel` (`admin`, `recepcao`, `profissional`). |
| `profissionais` | Sim (FK + índice) | `id`, `tenant_id`, `nome`, `especialidade`, `registro`, `email`, `ativo`. |
| `servicos` | Sim (FK + índice) | `id`, `tenant_id`, `nome`, `duracao_minutos` (padrão 30). |
| `disponibilidades` | Sim (FK + índice) | `id`, `tenant_id`, `profissional_id` (FK cascade), `dia_semana` (0–6), `hora_inicio`, `hora_fim`. |
| `bloqueios` | Sim (FK + índice) | `id`, `tenant_id`, `profissional_id` (nullable — nulo bloqueia a clínica inteira), `data`, `data_fim` (nullable), `motivo`. |
| `pacientes` | Sim (FK + índice) | `id`, `tenant_id`, `nome`, `cpf` (`text`, **criptografado** via AES-256-CBC), `cpf_hash` (HMAC-SHA256, indexado sem constraint `UNIQUE` no banco — unicidade validada em aplicação; [ADR-010](adrs/ADR-010-criptografia-por-campo-e-hash-cpf.md)), `telefone`, `email` (único composto `[tenant_id, email]`), `data_nascimento`, `senha` (hash para app), `aceita_whatsapp` (boolean, padrão `false` — [ADR-014](adrs/ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md)). |
| `agendamentos` | Sim (FK + índice) | `id`, `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `notas_clinicas` (`text`, **criptografado** — [ADR-010](adrs/ADR-010-criptografia-por-campo-e-hash-cpf.md)), `link_teleconsulta`, `convenio` (indexado), `lembrete_enviado_em`. Índice composto em `[profissional_id, inicio]`. |
| `anexos` | Sim (FK + índice) | `id`, `tenant_id`, `agendamento_id` (FK cascade), `caminho` (chave no bucket S3), `nome_original`, `tipo`, `tamanho`. |
| `lista_espera` | Sim (FK + índice) | `id`, `tenant_id`, `paciente_id`, `profissional_id` (nullable), `servico_id` (nullable), `data_desejada`, `observacao`, `avisado_em`. Índice em `[tenant_id, data_desejada]`. |
| `personal_access_tokens` | Indireto (via `tokenable` → `Paciente`) | Tabela padrão do Laravel Sanctum (`tokenable_type`, `tokenable_id`, `name`, `token` único, `abilities`, `last_used_at`, `expires_at`). |
| `failed_jobs` / `password_resets` | Não | Suporte operacional a falhas de fila (`uuid`, `connection`, `queue`, `payload`, `exception`, `failed_at`) e reset padrão do Laravel. |

---

## 6. Interfaces Públicas

### 6.1 Rotas Web (`routes/web.php`)
- **Públicas / Operacionais:**
  - `GET /health` → JSON `{"status": "ok"}` (health check sob o grupo de middlewares `web`).
  - `GET /login`, `POST /login` (middleware `guest`).
  - `POST /logout` (middleware `auth`).
- **Painel autenticado (middlewares `auth`, `tenant`):**
  - `GET /` → redireciona para `/agenda`.
  - `GET /agenda` — agenda diária com resumo de status e filtro por data/profissional.
  - `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`.
  - `POST /agendamentos/{id}/anexos` (upload max 10 MB; `pdf,jpg,jpeg,png,txt`), `GET /anexos/{id}` (redirect para URL pré-assinada S3).
  - `GET /pacientes` (listagem paginada em 20/página com filtro opcional `?q=` por nome via `ILIKE`), `GET /pacientes/busca` (busca exata por CPF via `cpf_hash`), `GET /pacientes/{id}`, `POST /pacientes`.
  - `GET /profissionais`, `GET /lista-espera`.

### 6.2 API REST v1 (`routes/api.php`, prefixo `/api/v1`)
Definida conforme [ADR-005](adrs/ADR-005-api-rest-versionada-url-no-monolito.md) e autenticada via [ADR-006](adrs/ADR-006-autenticacao-api-com-laravel-sanctum.md), com rate limit `throttle:api` (60 req/min por usuário ou IP):

| Método e Caminho | Autenticação | Função e Respostas principais |
|------------------|--------------|-------------------------------|
| `POST /api/v1/auth/token` | Pública | Autentica paciente (`email`, `senha`, `clinica`, `dispositivo?`). Retorna `201` com `token`, `tipo: Bearer` e dados básicos do paciente, ou `422`. |
| `GET /api/v1/horarios` | `auth:sanctum`, `tenant` | Recebe `profissional_id`, `servico_id`, `data` (`>=` hoje no fuso da clínica). Retorna JSON com array `horarios` (`HH:mm`). |
| `GET /api/v1/agendamentos` | `auth:sanctum`, `tenant` | Lista agendamentos do paciente autenticado ordenados por `inicio` descendente, paginados (20 por página) via `AgendamentoResource`. |
| `POST /api/v1/agendamentos` | `auth:sanctum`, `tenant` | Cria agendamento ou reagendamento (`reagendar_de?`) com lock pessimista no profissional. Retorna `201`, `409` (conflito) ou `422` (fora da grade). |
| `DELETE /api/v1/agendamentos/{id}` | `auth:sanctum`, `tenant` | Cancela agendamento pertencente ao paciente autenticado (`204 No Content`, ou `404` se pertencer a outro paciente). |

### 6.3 Integrações de Saída
- **Meta WhatsApp Cloud API:** `POST https://graph.facebook.com/{WHATSAPP_API_VERSION}/{WHATSAPP_PHONE_NUMBER_ID}/messages` (Bearer token, timeout 10s, template `pt_BR`).
- **Twilio SMS API:** `POST https://api.twilio.com/2010-04-01/Accounts/{TWILIO_SID}/Messages.json` (HTTP Basic Auth, form-encoded, timeout 10s).
- **Amazon S3 / S3-compatible:** API S3 via Flysystem AWS S3 v3 para upload (`put` com `ContentType`); geração de `temporaryUrl` ocorre por assinatura criptográfica local (SigV4).
- **Sentry:** envio HTTPS síncrono via SDK `sentry/sentry-laravel` no callback `reportable` do `Handler`.

---

## 7. Escalabilidade

- **Camada Web/API (`app`):** stateless em disco graças a sessões no Redis ([ADR-009](adrs/ADR-009-sessoes-http-no-redis.md)) e anexos no S3 ([ADR-008](adrs/ADR-008-armazenamento-anexos-s3-url-pre-assinada.md)), permitindo escalar horizontalmente múltiplas instâncias PHP-FPM atrás de load balancer ([ADR-007](adrs/ADR-007-migracao-infraestrutura-vps-para-aws.md)).
- **Downloads de anexos:** o redirecionamento para URL pré-assinada retira o tráfego de mídia dos workers PHP-FPM, transferindo-o diretamente ao S3.
- **Processamento assíncrono (`worker`):** desacoplado do tráfego HTTP e escalável por múltiplos workers consumindo a fila `notificacoes` no Redis ([ADR-003](adrs/ADR-003-fila-redis-e-worker-para-lembretes.md)), com timeout de job (30s) coordenado com worker (60s) e `retry_after` (90s).
- **Banco de dados (`postgres`):** a unificação em schema único ([ADR-011](adrs/ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md)) eliminou o gargalo `O(N)` de migrations por clínica e reduziu metadados/conexões no RDS.
- **Limites e gargalos atuais:**
  - `EnfileirarLembretes` itera clínica a clínica (uma consulta por tenant a cada 10 minutos); com 900+ clínicas e crescimento contínuo, o número de queries sequenciais por ciclo cresce linearmente com o total de tenants.
  - O banco PostgreSQL é único (sem réplicas de leitura configuradas em `config/database.php`) e o `scheduler` deve rodar como instância única (mitigado por `withoutOverlapping()` no Redis `db 0`).
  - A busca de pacientes por nome (`GET /pacientes?q=`) executa `ILIKE` no PostgreSQL sem índice especializado (`pg_trgm`).

---

## 8. Segurança

- **Autenticação separada por público:**
  - Equipe da clínica: sessão PHP armazenada no Redis (`http_only = true`, `same_site = lax`, `lifetime = 120` min), proteção CSRF em rotas `web`, regeneração de sessão no login e invalidação no logout.
  - Pacientes (app mobile): tokens Bearer opacos por dispositivo via Laravel Sanctum ([ADR-006](adrs/ADR-006-autenticacao-api-com-laravel-sanctum.md)), revogáveis no banco; senhas de usuários e pacientes armazenadas com hash (`hashed` / bcrypt).
- **Isolamento multi-tenant:** middleware `IdentificarTenant` deriva o tenant do usuário/paciente autenticado e popula `TenantContext`; `TenantScope` injeta `WHERE tenant_id = ?` automaticamente nos models com `BelongsToTenant`, coberto por `IsolamentoEntreClinicasTest` ([ADR-011](adrs/ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md)). Na API, operações de cancelamento/reagendamento filtram adicionalmente por `$request->user()->agendamentos()`, retornando `404` para recursos de outro paciente.
- **Proteção de dados sensíveis (LGPD):**
  - `pacientes.cpf` e `agendamentos.notas_clinicas` criptografados em nível de campo pela aplicação (`AES-256-CBC` via `APP_KEY`), com `cpf` e `cpf_hash` ocultos na serialização (`$hidden`) ([ADR-010](adrs/ADR-010-criptografia-por-campo-e-hash-cpf.md)).
  - `cpf_hash` gerado com HMAC-SHA256 usando chave secreta independente (`CPF_HASH_KEY`).
  - Opt-in explícito `aceita_whatsapp` antes de envio pela Meta Cloud API ([ADR-014](adrs/ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md)).
  - Anexos armazenados em bucket S3 privado com role IAM restrita e acesso apenas via URL temporária de 10 minutos ([ADR-008](adrs/ADR-008-armazenamento-anexos-s3-url-pre-assinada.md)); uploads validados por extensão/MIME (`pdf,jpg,jpeg,png,txt`) e limite de 10 MB.
- **Proteção contra abuso:** rate limiting `throttle:api` (60 req/min) em `routes/api.php`, validação de entrada em todos os controllers e bloqueio de arquivos ocultos no Nginx.

---

## 9. Observabilidade

- **Rastreamento de erros:** `App\Exceptions\Handler` envia exceções não tratadas ao **Sentry** (`sentry/sentry-laravel` v4) via `Integration::captureUnhandledException($e)`, com `SENTRY_TRACES_SAMPLE_RATE` configurável (padrão `0` no `.env.example`, ou seja, tracing de performance desligado por padrão).
- **Logging de aplicação:** canal padrão `stderr` no `.env.example` (pronto para coleta por agregador de logs de contêineres), com eventos de domínio e operacionais registrados explicitamente:
  - mudanças de status de agendamento (`RegistrarMudancaDeStatus`, com `agendamento_id`, `tenant_id`, `de`, `para`, `usuario_id`);
  - aviso de horário liberado na lista de espera (`AvisarListaEspera`);
  - falhas individuais de canal antes do fallback (`CanalComFallback`, `Log::warning`);
  - envios simulados em desenvolvimento (`LogCanal`).
- **Health checks:** endpoint HTTP `GET /health` retornando `{"status": "ok"}`, além de healthchecks nos contêineres Docker (`postgres`, `redis` e `/tmp/horalis-pronto` no `app`).
- **Monitoramento de filas:** falhas definitivas de jobs são persistidas em `failed_jobs` para inspeção e `queue:retry`.
- **Lacunas atuais:** não há métricas estruturadas (Prometheus/OpenTelemetry/StatsD), correlação distribuída de `request_id`/`trace_id` nos logs, nem verificação ativa de PostgreSQL ou S3 dentro de `GET /health`.

---

## 10. Riscos

Os riscos abaixo foram identificados diretamente na inspeção do código-fonte no `HEAD` e nos rastros históricos:

1. **Ausência de controle de autorização por papel (`RBAC`):** o model `User` define papéis (`admin`, `recepcao`, `profissional`) e o método `ehAdmin()`, mas **nenhuma rota ou controller verifica papéis ou Policies** (`AuthServiceProvider` está vazio). Qualquer usuário autenticado da clínica tem acesso irrestrito a todas as telas do painel, incluindo notas clínicas e anexos de qualquer profissional.
2. **Isolamento multi-tenant puramente lógico e dependente de `TenantContext`:** `TenantScope` só aplica o filtro `tenant_id` quando `$contexto->ativo()` é verdadeiro. Qualquer consulta via `DB::table`, SQL cru, `withoutGlobalScopes()` ou execução em CLI/Jobs sem filtro manual pode cruzar dados entre clínicas — inclusive `EnviarLembreteAgendamento` carrega apenas `agendamentoId` sem `tenant_id` no payload (divergindo do previsto na ata de `2022-05-20`). Além disso, `tenant_id` foi criado como `nullable` nas 7 tabelas migradas em `2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, sem constraint `NOT NULL` em nível de banco.
3. **Regressão em `TrustProxies` após o upgrade para Laravel 10:** no commit `40d1dc9` (upgrade para Laravel 10), `app/Http/Middleware/TrustProxies.php` voltou de `protected $proxies = '*'` (configurado em `69b2887` para o load balancer da AWS) para `protected $proxies;` (`null`). Atrás de um load balancer, isso pode fazer o Laravel ignorar cabeçalhos `X-Forwarded-For`/`X-Forwarded-Proto`, quebrando geração de URLs HTTPS, cookies `secure` e detecção de IP real para rate limiting (`throttle:api`).
4. **Condição de corrida na marcação pelo painel web:** enquanto a API (`Api\V1\AgendamentoController::store`) usa `DB::transaction` + `lockForUpdate()` no profissional para impedir agendamento duplo concorrente, o controller do painel (`App\Http\Controllers\AgendamentoController::store`) faz apenas checagem `conflita()` seguida de `create()` sem transação nem lock — permitindo agendamentos sobrepostos sob concorrência entre recepção e app.
5. **Tokens Sanctum sem expiração automática:** `config/sanctum.php` mantém `'expiration' => null`, fazendo com que tokens Bearer do app do paciente permaneçam válidos indefinidamente caso não sejam revogados manualmente (e não há endpoint de logout/revogação em `routes/api.php`).
6. **Dependência crítica única no Redis e compartilhamento de instância:** o Redis sustenta simultaneamente filas e locks distribuídos (`db 0`), sessões HTTP do painel, cache de deduplicação e rate limiting (`db 1`). Indisponibilidade ou eviction agressiva de chaves derruba todas as sessões ativas e pode causar duplicação de lembretes se chaves `lembretes:enfileirado:{id}` forem descartadas.
7. **Feriados móveis congelados em 2020:** `config/feriados.php` contém datas móveis apenas para `2019` e `2020` (Carnaval, Sexta-Feira Santa, Corpus Christi). Em anos posteriores, feriados móveis nacionais não bloqueiam automaticamente a agenda a menos que cada clínica cadastre bloqueios manuais.
8. **Notificação da lista de espera apenas em log (incompleta funcionalmente) e síncrona:** `AvisarListaEspera` marca `avisado_em = now()` e escreve apenas `Log::info(...)`, sem disparar notificação real à recepção ou ao paciente; além disso, executa sincronamente dentro da requisição/transação de cancelamento.
9. **Health check (`/health`) acoplado à sessão web e sem checagem de banco/S3:** por estar registrado em `routes/web.php` (grupo de middleware `web`), `GET /health` aciona `StartSession` em toda sondagem (gerando tráfego/sessão descartável no Redis e falhando se o Redis cair), enquanto não verifica conectividade com PostgreSQL nem S3.
10. **Gestão de chaves criptográficas e unicidade de CPF em aplicação:** perda de `APP_KEY` torna irrecuperáveis todos os CPFs e notas clínicas criptografadas; rotação de `CPF_HASH_KEY` quebra imediatamente buscas por CPF até reprocessamento integral da base. Além disso, `pacientes.cpf_hash` não possui constraint `UNIQUE` por `(tenant_id, cpf_hash)` no banco (validado apenas em PHP), o comando `pacientes:criptografar` permanece exposto no código e `SESSION_SECURE_COOKIE` não vem explicitamente configurado no `.env.example`.
11. **Acoplamento a provedores externos e dados sensíveis no Sentry:** falhas simultâneas de Meta WhatsApp Cloud API e Twilio interrompem lembretes; o envio síncrono de exceções e breadcrumbs ao Sentry exige governança contínua para evitar exposição de PII ou dados clínicos sensíveis para fora do ambiente controlado.
