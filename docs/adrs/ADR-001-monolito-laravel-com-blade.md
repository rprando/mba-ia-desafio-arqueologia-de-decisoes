# ADR-001: Adotar monólito PHP com Laravel e renderização server-side em Blade

- **Status:** Accepted
- **Date:** 2019-04-02

## Contexto

No início do projeto em abril de 2019, a Horalis firmou compromisso com três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar) para entregar o MVP em produção em **três meses** (início de julho de 2019), prazo tratado como inegociável pela CEO Helena Duarte por condicionar o início do faturamento.

A equipe técnica inicial era composta por apenas duas pessoas (Rafael Lima e Juliana Prado), ambas com domínio prévio de PHP e Laravel. O escopo do MVP consistia essencialmente em telas de formulários e listagens para a recepção (agenda, pacientes, marcação, remarcação, cancelamento e relatório mensal), sem exigência de interface altamente dinâmica.

Nota cronológica: os dois primeiros commits de inicialização do projeto Laravel e remoção do scaffolding de front-end (`c5c258b` e `92b00f0`) datam de `2019-04-01`, um dia antes da formalização registrada na ata do kickoff técnico (`2019-04-02`), que ainda listava a criação do repositório nos próximos passos até `05/04`.

## Opções Consideradas

- **Opção 1 — Monólito PHP com Laravel e telas renderizadas no servidor em Blade (sem front-end separado):** aproveita a experiência prévia do time, elimina o custo de manter dois projetos (API + SPA) e dispensa pipeline de build de JavaScript no MVP.
- **Opção 2 — Back-end em Node.js com SPA em React:** considerada na reunião de kickoff técnico, porém descartada porque ninguém da equipe tinha experiência real com a combinação e o prazo de três meses não comportava a curva de aprendizado nem a manutenção paralela de dois projetos.

## Decisão

Construir a Horalis como um monólito em **PHP com Laravel**, renderizando todas as telas do painel no servidor com **Blade** e CSS simples (`public/css/painel.css`), removendo o scaffolding de front-end/Vue (`webpack.mix.js` e `package.json`) já na inicialização do repositório.

## Consequências

### Positivas
- Permitiu cumprir o prazo de três meses e colocar o MVP em produção para as três clínicas parceiras em 2019-07-01.
- Manteve a base de código concentrada em um único repositório e fluxo de deploy, reduzindo sobrecarga operacional para uma equipe pequena.
- Serviu de base estável para a evolução do sistema por mais de seis anos (de Laravel 5.8 até Laravel 10 com PHP 8.2), abrigando posteriormente a API REST `/api/v1` no mesmo monólito ([ADR-005](ADR-005-api-rest-versionada-url-no-monolito.md)).

### Negativas
- Sem camada de front-end desacoplada, interações mais ricas no painel dependem de recarregamento de páginas Blade.
- Quando surgiu a demanda pelo app mobile do paciente em 2021, foi necessário criar uma superfície de API dedicada (`routes/api.php`) separada das rotas Blade.

## Evidências

### Commits
- `c5c258b` (`2019-04-01`): `projeto inicial (laravel 5.8)` — inicializa o projeto Laravel.
- `92b00f0` (`2019-04-01`): `remove frontend do skeleton, vamos de blade puro` — remove `package.json`, `webpack.mix.js` e ativos Vue/Sass do skeleton padrão.
- `5a498bb` (`2019-04-04`): `layout base do painel` — cria `resources/views/layouts/painel.blade.php` e `public/css/painel.css`.

### Arquivos do repositório
- `composer.json` — declara o framework Laravel como núcleo da aplicação.
- `webpack.mix.js` — removido no commit `92b00f0` para eliminar build de front-end.
- `resources/views/layouts/painel.blade.php` — layout base em Blade do painel web.
- `public/css/painel.css` — folha de estilos única servida diretamente sem pipeline de bundling.
- `routes/web.php` — rotas do painel renderizadas via Blade.

### Rastros
- `contexto/atas/2019-04-02-kickoff-tecnico.md` (`2019-04-02`, Helena Duarte, Rafael Lima, Juliana Prado) — registra o prazo de três meses, a escolha do monólito PHP/Laravel + Blade e o descarte de Node + React.
- `docs/ARQUITETURA.md` (`2019-07`, Rafael Lima) — descreve a arquitetura inicial em Laravel 5.8 + Blade sem front-end separado.
- `contexto/slack/arquitetura.md` (`2019-07-01`, Rafael Lima) — confirma a entrega do MVP em produção na data planejada.
