# ADR-009: Armazenar sessões HTTP do painel no Redis

- **Status:** Accepted
- **Date:** 2021-08-10
- **Depends on:** [ADR-007](ADR-007-migracao-infraestrutura-vps-para-aws.md), [ADR-003](ADR-003-fila-redis-e-worker-para-lembretes.md)
- **Relates to:** [ADR-008](ADR-008-armazenamento-anexos-s3-url-pre-assinada.md)

## Contexto

Desde o MVP de 2019 (`docs/ARQUITETURA.md`), o painel web em Blade utilizava o driver padrão de sessões do Laravel em arquivo local.

Quando a segunda instância da aplicação foi colocada atrás do load balancer na AWS em 2021-08-09 ([ADR-007](ADR-007-migracao-infraestrutura-vps-para-aws.md)), usuários do painel passaram a ser deslogados aleatoriamente no dia seguinte (`2021-08-10`) sempre que requisições subsequentes eram roteadas pelo balanceador para a instância diferente daquela onde o login havia ocorrido. Como o sistema já contava com Redis gerenciado (ElastiCache) introduzido anteriormente para filas ([ADR-003](ADR-003-fila-redis-e-worker-para-lembretes.md)), era necessário externalizar o armazenamento de sessões para viabilizar múltiplas instâncias stateless.

## Opções Consideradas

- **Opção 1 — Armazenar sessões HTTP no Redis (`SESSION_DRIVER=redis`):** reaproveita a instância ElastiCache/Redis já existente em produção, compartilha o estado de sessão entre todas as instâncias da aplicação com baixa latência e não exige acoplamento no load balancer.
- **Needs Input:** Os rastros recuperados não registram se alternativas como *sticky sessions* (afinidade de sessão no load balancer), sessões em cookie criptografado ou driver `database` no PostgreSQL foram avaliadas antes da escolha do Redis.

## Decisão

Alterar o armazenamento de sessões HTTP de arquivo local para **Redis** (`SESSION_DRIVER=redis` em `config/session.php` e `.env.example`), reutilizando a conexão Redis já configurada na aplicação, no mesmo movimento da migração de anexos para S3 ([ADR-008](ADR-008-armazenamento-anexos-s3-url-pre-assinada.md)). No mesmo commit (`4e96d46`), o driver padrão de cache (`CACHE_DRIVER`) também foi alterado para `redis` (sem discussão separada registrada no Slack).

## Consequências

### Positivas
- Tornou a camada web PHP-FPM stateless em relação à autenticação de usuários, permitindo operar múltiplas instâncias atrás do load balancer sem perda de sessão (validado em produção em 2021-08-18).
- Não exigiu provisionamento de nova infraestrutura, pois reaproveitou o Redis/ElastiCache já em operação.

### Negativas
- Aumentou a criticidade do Redis na arquitetura: indisponibilidade ou reinício sem persistência do Redis passa a impactar não apenas filas e cache, mas também o login ativo de todas as clínicas no painel web.
- Compartilha o mesmo serviço Redis entre filas/locks distribuídos (`database 0`), cache e sessões (`database 1`), exigindo cuidado com política de despejo de memória (*eviction policy*).

## Evidências

### Commits
- `4e96d46` (`2021-08-17`): `feat: sessões no redis` — altera `config/session.php`, `config/cache.php` e `.env.example` para usar `redis` como driver padrão de sessão e cache.

### Arquivos do repositório
- `config/session.php` — define `'driver' => env('SESSION_DRIVER', 'redis')`.
- `config/cache.php` — define `'default' => env('CACHE_DRIVER', 'redis')`.
- `.env.example` — configura `SESSION_DRIVER=redis` e `CACHE_DRIVER=redis`.

### Rastros
- `contexto/slack/arquitetura.md` (`2021-08-10` e `2021-08-18`, Thiago Fonseca, Juliana Prado, Rafael Lima) — relata usuários sendo deslogados ao alternar entre instâncias, a decisão de mover sessões para o ElastiCache/Redis no mesmo movimento dos anexos e a volta das duas instâncias atrás do balanceador.
- `docs/ARQUITETURA.md` (`2019-07`, Rafael Lima) — registra o estado anterior de sessões em arquivo local.
- `docs/postmortems/2022-04-12-deploy-travado.md` (`2022-04-14`, Thiago Fonseca) — confirma ElastiCache (Redis) operando em produção para filas e sessões.
