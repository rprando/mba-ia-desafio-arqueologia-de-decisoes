# ADR-010: Criptografar CPF e notas clínicas em nível de campo com busca via cpf_hash (HMAC-SHA256)

- **Status:** Accepted
- **Date:** 2022-05-04

## Contexto

Após o incidente de 2022-04-12 (deploy travado por 5h30 em 380 schemas), a equipe passou a avaliar a unificação do banco de dados das clínicas em um único schema. Antes de tomar a decisão sobre multi-tenancy, Rafael Lima e Helena Duarte consultaram a Encarregada de Dados (DPO) externa, Paula Mendes (Privacidade Consultoria), sobre os impactos frente à LGPD.

Em 2022-05-03, a DPO respondeu por escrito (`contexto/emails/2022-05-03-dpo-criptografia.md`) esclarecendo que unificar os dados não é proibido pela LGPD, mas elimina a proteção física que existia por tabela/schema. Por isso, condicionou a eventual unificação à implementação prévia de criptografia em nível de campo para **CPF** e **notas clínicas** (dados sensíveis de saúde) e de um mecanismo de busca por CPF compatível com dados criptografados, com os registros legados já convertidos em produção antes de qualquer mudança estrutural no banco. Em 2022-05-04, Rafael Lima confirmou formalmente por e-mail que a equipe implementaria essa recomendação antes de mexer no modelo do banco.

## Opções Consideradas

- **Opção 1 — Criptografia em nível de campo pela aplicação (`encrypted` do Laravel, AES-256-CBC via `APP_KEY`) + coluna `cpf_hash` (HMAC-SHA256 com chave secreta separada `CPF_HASH_KEY`):** protege o conteúdo de `cpf` e `notas_clinicas` mesmo para quem acessa diretamente o banco ou em consultas mal escritas, mantendo busca exata por CPF sem expor o valor em texto claro.
- **Opção 2 — Confiar apenas na criptografia em repouso (disco) do Amazon RDS:** explicitamente avaliada e **descartada** pela DPO no e-mail de 2022-05-03, porque a criptografia de disco protege apenas contra roubo de disco ou backup, mas não contra acesso lógico ao banco nem contra consultas mal filtradas que retornem registros em texto claro.
- **Opção 3 — Unificar o banco primeiro e criptografar depois (ou simultaneamente):** expressamente desaconselhada pela DPO em 2022-05-03 para evitar janela de exposição de dados sensíveis unificados em texto claro.
- **Needs Input:** Os rastros não registram se alternativas técnicas de implementação da criptografia em campo (por exemplo, `pgcrypto` no PostgreSQL ou gerenciamento de envelope via AWS KMS) foram avaliadas frente ao cast `encrypted` nativo do Laravel.

## Decisão

Implementar **criptografia em nível de campo na camada de aplicação** para `pacientes.cpf` e `agendamentos.notas_clinicas` utilizando o cast `encrypted` do Laravel (`AES-256-CBC` com `APP_KEY`), combinada com a coluna indexada `pacientes.cpf_hash` calculada via **HMAC-SHA256** com chave secreta dedicada (`CPF_HASH_KEY` em `config('app.cpf_hash_key')`) pela classe `App\Criptografia\HashCpf`, mantendo a busca e a verificação de duplicidade de CPF por meio desse hash.

Como pré-requisito para a unificação do banco, executar o comando `php artisan pacientes:criptografar` para converter todos os registros legados antes de iniciar a migração de multi-tenancy.

## Consequências

### Positivas
- Protege `cpf` e `notas_clinicas` em nível de aplicação contra leitura direta de tabelas, dumps lógicos ou consultas indevidas.
- Preserva a busca rápida e a verificação de unicidade de pacientes por CPF na recepção por meio de `cpf_hash` sem armazenar o CPF em texto claro nem permitir reversão do hash.
- Cumpriu integralmente o pré-requisito jurídico/LGPD definido pela DPO, destravando a decisão de unificação do multi-tenancy ([ADR-011](ADR-011-unificacao-multi-tenancy-schema-unico-tenant-id.md)).

### Negativas
- Exigiu alterar o tipo da coluna `pacientes.cpf` de `varchar(14)` para `text` para acomodar o payload criptografado.
- Impede consultas parciais (`LIKE`) ou ordenação no banco sobre `cpf` e `notas_clinicas`; buscas por CPF funcionam apenas por correspondência exata normalizada via `cpf_hash`.
- Introduz dependência operacional estrita de guarda e eventual rotação coordenada de duas chaves fora do banco (`APP_KEY` e `CPF_HASH_KEY`); a perda de `APP_KEY` inviabiliza a leitura dos dados e a troca de `CPF_HASH_KEY` exige recálculo de todos os hashes.

## Evidências

### Commits
- `1be1d22` (`2022-05-10`): `feat: criptografia de cpf e notas clínicas` — altera `pacientes.cpf` para `text` e aplica o cast `encrypted` em `app/Models/Paciente.php` e `app/Models/Agendamento.php`.
- `98ff77d` (`2022-05-12`): `feat: busca de paciente por cpf com hash` — adiciona `cpf_hash`, `app/Criptografia/HashCpf.php` (HMAC-SHA256) e atualiza a busca/cadastro em `app/Http/Controllers/PacienteController.php`.
- `1896d92` (`2022-05-17`): `chore: comando para criptografar dados existentes` — cria `app/Console/Commands/CriptografarDadosPacientes.php`.
- `0b019de` (`2022-05-24`): `test: criptografia de campos e busca por cpf` — adiciona testes unitários e de feature para criptografia e busca por hash.

### Arquivos do repositório
- `app/Criptografia/HashCpf.php` — calcula `hash_hmac('sha256', $digitos, config('app.cpf_hash_key'))`.
- `app/Models/Paciente.php` — cast `'cpf' => 'encrypted'` e hook `saving` que recalcula `cpf_hash`.
- `app/Models/Agendamento.php` — cast `'notas_clinicas' => 'encrypted'`.
- `app/Http/Controllers/PacienteController.php` — busca e validação de unicidade usando `cpf_hash`.
- `app/Console/Commands/CriptografarDadosPacientes.php` — comando `pacientes:criptografar` para conversão de dados legados.
- `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php` e `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php` — alterações de schema.

### Rastros
- `contexto/emails/2022-05-03-dpo-criptografia.md` (`2022-05-03` e `2022-05-04`, Paula Mendes e Rafael Lima) — parecer formal da DPO descartando criptografia apenas em disco, exigindo criptografia por campo + hash com chave separada antes da unificação, e confirmação de Rafael Lima em `2022-05-04`.
- `contexto/atas/2022-05-20-reuniao-tenancy.md` (`2022-05-20`) — registra a criptografia e conversão de dados existentes como condição obrigatória antes da unificação de schemas.
