# ADR-007: Migrar infraestrutura de VPS única para AWS com serviços gerenciados e scheduler dedicado

- **Status:** Accepted
- **Date:** 2021-06-07
- **Relates to:** [ADR-003](ADR-003-fila-redis-e-worker-para-lembretes.md)

## Contexto

No MVP de 2019 (`docs/ARQUITETURA.md`), a produção da Horalis rodava em uma única VPS contendo Nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, com deploy manual via `scripts/deploy.sh`; em fevereiro de 2020 ([ADR-003](ADR-003-fila-redis-e-worker-para-lembretes.md)), Redis e um worker gerenciado por Supervisor passaram a dividir a mesma VPS. Entre maio e junho de 2021, a infraestrutura de produção foi migrada para a **AWS**, separando banco de dados em **RDS (PostgreSQL)**, filas em **ElastiCache (Redis)**, instâncias da aplicação atrás de **load balancer**, contêiner de worker e um **contêiner dedicado para o scheduler** (`php artisan schedule:work`).

- **Needs Input:** Embora mensagens anteriores no Slack mencionem aperto de recursos na VPS em 2020 (PostgreSQL apertado à tarde em 2020-02-12 e disco a 85% em 2020-05-06), os rastros recuperados apenas registram o fato consumado da migração para a AWS em `2021-06-07` ("a migração da VPS pra AWS terminou na sexta"). As fontes não documentam os critérios formais que motivaram a escolha da AWS nesse momento, a orquestração de contêineres usada em produção (ECS, EC2 com Docker, EKS etc.) nem o porquê de executar o agendador como contêiner `schedule:work` (`d93c79b`) em vez de agendador gerenciado da nuvem.

## Opções Consideradas

- **Opção 1 — Migração para AWS com serviços gerenciados (RDS, ElastiCache), load balancer e contêineres separados (app, worker, scheduler):** desacopla banco, filas e agendamento em componentes gerenciados/isolados e prepara a aplicação para escalonamento horizontal.
- **Needs Input:** As fontes não registram quais alternativas foram avaliadas antes da decisão (por exemplo, escalar verticalmente a VPS, separar em múltiplas VPSs, adotar outros provedores como GCP, Azure ou DigitalOcean, ou usar EventBridge/cron gerenciado em vez de contêiner `scheduler`).

## Decisão

Migrar a infraestrutura de produção da VPS única para a **AWS**, utilizando **Amazon RDS** para PostgreSQL, **Amazon ElastiCache** para Redis, **load balancer** à frente das instâncias da aplicação Laravel (`app/Http/Middleware/TrustProxies.php`), remoção dos scripts operacionais de VPS (`scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`), exposição da rota `/health` e execução do agendador em um **contêiner dedicado (`scheduler`)** rodando `php artisan schedule:work`.

## Consequências

### Positivas
- Eliminou o ponto único de contenção de CPU, memória e disco da VPS compartilhada entre aplicação, banco, Redis e backups.
- Habilitou a topologia com múltiplas instâncias da aplicação atrás de load balancer (colocada no ar em agosto de 2021) e viabilizou serviços nativos da nuvem como Amazon S3 ([ADR-008](ADR-008-armazenamento-anexos-s3-url-pre-assinada.md)).
- Removeu dependência de cron do sistema operacional hospedeiro ao isolar o agendador no contêiner `scheduler`.

### Negativas
- Expôs rapidamente acoplamentos remanescentes ao disco local (anexos e sessões em arquivo), causando incidentes quando a segunda instância foi ligada atrás do load balancer e exigindo as decisões [ADR-008](ADR-008-armazenamento-anexos-s3-url-pre-assinada.md) e [ADR-009](ADR-009-sessoes-http-no-redis.md).
- Adicionou complexidade operacional de rede/proxies (evidenciada pela necessidade de `TrustProxies` e `GET /health`) e gestão de serviços gerenciados (como limites de conexão no RDS citados na ata de 2022-05-20).
- **Needs Input:** As fontes não registram o comparativo financeiro entre a VPS anterior e o custo inicial na AWS.

## Evidências

### Commits
- `69b2887` (`2021-05-11`): `chore: configuração para rodar atrás do load balancer` — configura `app/Http/Middleware/TrustProxies.php` (`$proxies = '*'`) e ajustes para operar atrás de balanceador.
- `cad4e26` (`2021-06-08`): `chore: remove script de deploy da vps` — remove `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`.
- `d93c79b` (`2021-06-15`): `feat(infra): scheduler em contêiner próprio` — adiciona o serviço `scheduler` (`php artisan schedule:work`) ao `docker-compose.yml`.
- `3f8c39d` (`2021-06-22`): `feat: rota de health check` — adiciona `GET /health` em `routes/web.php`.

### Arquivos do repositório
- `docker-compose.yml` — define os serviços separados `app`, `worker` e `scheduler`.
- `app/Http/Middleware/TrustProxies.php` — configuração de cabeçalhos `HEADER_X_FORWARDED_AWS_ELB` e proxies confiáveis (editado em `69b2887`).
- `scripts/deploy.sh` — script de deploy na VPS removido em `cad4e26`.
- `scripts/crontab` — cron da VPS removido em `cad4e26`.
- `scripts/supervisor/horalis-worker.conf` — configuração de Supervisor na VPS removida em `cad4e26`.
- `routes/web.php` — define o endpoint `GET /health`.

### Rastros
- `contexto/slack/arquitetura.md` (`2021-06-07`, Rafael Lima) — registra o término da migração da VPS para AWS (RDS, ElastiCache, aplicação e worker) e o desligamento planejado da VPS.
- `docs/ARQUITETURA.md` (`2019-07`, Rafael Lima) — descreve a infraestrutura original em VPS única.
- `docs/postmortems/2022-04-12-deploy-travado.md` (`2022-04-14`, Thiago Fonseca) — confirma a topologia em produção na AWS (RDS, ElastiCache, duas instâncias Laravel atrás de balanceador e contêiner de worker).
