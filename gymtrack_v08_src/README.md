# Gym Track

React + Vite + Cloudflare Workers + D1.

## Deploy
- Build: `npm run build`
- Deploy: `npx wrangler deploy`
- D1 database binding: `DB` (configured in wrangler.jsonc)

## Recreate the remote D1 schema
The new schema is in `migrations/0001_init.sql`. Apply it to the remote database:

```bash
npx wrangler d1 execute gym-track-db --remote --file=./migrations/0001_init.sql
```

You can also paste the SQL file contents into the D1 dashboard's SQL console. This migration creates the tables `users`, `workouts`, `exercises`, and `exercise_logs`.

## Atualização: alongamentos por treino
Esta versão adiciona a tabela `stretches`. **Não execute novamente `0001_init.sql`**: o banco já existente deve receber somente a nova migração.

Aplique no banco D1 remoto antes de publicar o Worker:

```bash
npx wrangler d1 execute gym-track-db --remote --file=./migrations/0002_stretches.sql
```

Ou cole o conteúdo de `migrations/0002_stretches.sql` no SQL Console do D1. A migração cria a tabela de alongamentos vinculada ao treino.

Os checkboxes são apenas controles visuais da sessão atual: marcar um alongamento não cria registro de execução nem aparece no histórico. Ao recarregar a página, os checks voltam a ficar desmarcados; a lista de alongamentos cadastrados permanece salva no D1.

## v1.1 — Arquivamento, importação CSV e exercícios reutilizáveis

Antes de publicar esta versão, execute uma vez no Cloudflare D1 Console, no banco `gym-track-db`:

```sql
ALTER TABLE workouts ADD COLUMN archived INTEGER NOT NULL DEFAULT 0 CHECK (archived IN (0, 1));
```

A migration equivalente está em `migrations/0003_workout_archive.sql`. Não execute a mesma alteração duas vezes; se a coluna `archived` já existir, pule esta etapa.

### Importação CSV

No painel inicial, use **Importar CSV**. O cabeçalho deve conter `treino` e `exercicio`; são opcionais `repeticoes`, `carga` e `observacoes`. Separadores aceitos: vírgula ou ponto e vírgula. Cada nome de treino diferente cria um novo treino. A importação não altera treinos existentes nem cria registros de histórico.

Exemplo:

```csv
treino;exercicio;repeticoes;carga;observacoes
Treino A;Abdominal máquina;3 x 12;20;Banco posição 4
Treino A;Supino reto;3 x 10;30;
Treino B;Remada baixa;3 x 12;25;
```

### Histórico compartilhado por nome

O autocomplete sugere nomes existentes. O histórico é exibido por correspondência de nome normalizado (sem diferença entre maiúsculas/minúsculas e acentos), inclusive quando o exercício foi criado em outro treino. Os registros antigos permanecem ligados aos exercícios originais no banco; não são copiados nem apagados.
