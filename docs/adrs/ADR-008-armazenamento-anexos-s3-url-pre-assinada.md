# ADR-008: Armazenar anexos de agendamentos no Amazon S3 com URLs pré-assinadas

- **Status:** Accepted
- **Date:** 2021-08-10
- **Depends on:** [ADR-007](ADR-007-migracao-infraestrutura-vps-para-aws.md)
- **Relates to:** [ADR-009](ADR-009-sessoes-http-no-redis.md)

## Contexto

Desde junho de 2019 (`33e9bfb`), exames e documentos anexados aos agendamentos pela recepção eram gravados no disco local do servidor (diretório de anexos do storage local) e servidos diretamente pelo Laravel em `GET /anexos/{id}`.

Em 2021-08-09, após a migração para a AWS ([ADR-007](ADR-007-migracao-infraestrutura-vps-para-aws.md)), Thiago Fonseca subiu uma segunda instância da aplicação atrás do load balancer. No dia seguinte (`2021-08-10`), a Clínica Movimento reportou erros HTTP 404 intermitentes ao abrir anexos recém-enviados ("o anexo sumiu"): o upload caía em uma instância e o download era roteado para a outra, cujo disco local não possuía o arquivo. A segunda instância precisou ser removida temporariamente até a externalização do armazenamento.

## Opções Consideradas

- **Opção 1 — Armazenamento de objetos no Amazon S3 (bucket privado com bloqueio de acesso público e criptografia) e download por URL pré-assinada (`temporaryUrl`):** remove estado de arquivos do disco local das instâncias, mantém os exames privados e delega o tráfego de download diretamente ao S3 por meio de URLs temporárias geradas após autenticação no Laravel.
- **Needs Input:** Os rastros recuperados não registram outras alternativas avaliadas para compartilhamento de arquivos entre instâncias (por exemplo, volume de rede compartilhado via Amazon EFS/NFS, ou manter streaming de download proxied pelo Laravel em vez de redirecionamento para URL pré-assinada).

## Decisão

Migrar o armazenamento de anexos de exames e documentos do disco local para o **Amazon S3** (emulável localmente em desenvolvimento via contêiner S3 compatível no `docker-compose.yml`), com:
- bucket privado com bloqueio de acesso público, criptografia habilitada e role IAM restrita a operações `put`/`get`;
- serviço dedicado `App\Anexos\ArmazenamentoAnexos` gravando arquivos sob o prefixo `tenants/{tenant_id}/agendamentos/{id}/{uuid}.{ext}` e gerando URLs pré-assinadas (`temporaryUrl`) com validade de 10 minutos no endpoint autenticado `GET /anexos/{id}` (redirecionamento HTTP);
- comando único `anexos:migrar-para-s3` para migrar os cerca de 41 mil arquivos existentes do disco local para o S3.

## Consequências

### Positivas
- Removeu a dependência de disco local para arquivos de pacientes, viabilizando o retorno seguro da segunda instância atrás do load balancer em 2021-08-18 (em conjunto com [ADR-009](ADR-009-sessoes-http-no-redis.md)).
- Eliminou o tráfego de streaming de arquivos pelos workers PHP-FPM no download, redirecionando o navegador diretamente para o S3 via URL temporária.
- Manteve os anexos privados sem exposição pública permanente do bucket.

### Negativas
- Qualquer pessoa que obtiver a URL pré-assinada gerada consegue acessar o arquivo durante a janela de 10 minutos sem nova checagem de sessão no Laravel.
- Introduziu dependência adicional de armazenamento S3-compatível no ambiente de desenvolvimento local (inicialmente MinIO em `72295a3`, posteriormente trocado por `adobe/s3mock` em `23ac85a`) e exigiu tratamento de `endpoint_publico` distinto do endpoint interno Docker para geração de URLs válidas no navegador.

## Evidências

### Commits
- `33e9bfb` (`2019-06-07`): `upload de anexos no agendamento` — implementação original em disco local substituída por esta decisão.
- `72295a3` (`2021-08-10`): `feat: disco s3 e serviço s3 local no compose` — adiciona o driver Flysystem AWS S3 ao `composer.json`, configuração S3 e serviço S3 local no `docker-compose.yml`.
- `1eec607` (`2021-08-11`): `feat: anexos no s3 com url temporária` — cria `app/Anexos/ArmazenamentoAnexos.php` e altera `app/Http/Controllers/AnexoController.php` para redirecionar para `temporaryUrl`.
- `220dd2e` (`2021-08-12`): `chore: comando para migrar anexos locais para o s3` — cria `app/Console/Commands/MigrarAnexosParaS3.php` (posteriormente removido em `d7a7363` após a migração).
- `6ac7756` (`2021-08-24`): `fix: content-type dos anexos` — ajusta envio do `ContentType` no upload para o S3.

### Arquivos do repositório
- `app/Anexos/ArmazenamentoAnexos.php` — serviço responsável pelo upload ao disco `s3` e emissão de `temporaryUrl` (10 minutos).
- `app/Http/Controllers/AnexoController.php` — recebe upload e redireciona `GET /anexos/{id}` para a URL pré-assinada.
- `config/filesystems.php` — define o disco `s3` e `endpoint_publico`.
- `app/Console/Commands/MigrarAnexosParaS3.php` — comando de migração dos arquivos existentes (removido em `d7a7363`).
- `docker-compose.yml` — define o serviço `s3` para ambiente de desenvolvimento.

### Rastros
- `contexto/slack/arquitetura.md` (`2021-08-10` a `2021-08-19`, Thiago Fonseca, Marcos Teixeira, Juliana Prado, Rafael Lima) — relata os erros 404 ao subir a segunda instância, a decisão pelo S3 com `temporaryUrl`, bucket privado/role IAM e a migração de ~41 mil arquivos.
- `docs/ARQUITETURA.md` (`2019-07`, Rafael Lima) — documenta o estado anterior de anexos gravados no disco local do servidor.
