# Setup: Task Manager Nest API

## Pré-requisitos

| Ferramenta | Versão | Como verificar |
|---|---|---|
| Node.js | 16+ | `node --version` |
| PostgreSQL | rodando localmente | `psql --version` |

## Variáveis de ambiente

Copie `env-example` para `.env` (lido pelo `@nestjs/config`).

| Variável | Obrigatória | Descrição | Exemplo |
|---|---|---|---|
| `API_PORT` | sim | Porta da API | `3000` |
| `DB_HOST` | sim | Host do PostgreSQL | `localhost` |
| `DB_PORT` | sim | Porta do PostgreSQL | `5432` |
| `DB_USER` | sim | Usuário do banco | `postgres` |
| `DB_PASSWORD` | sim | Senha do banco (não está no `env-example`, mas o código lê) | `<senha>` |
| `DB_NAME` | sim | Nome do banco | `task_manager` |

## Banco de dados

Crie o banco com o nome definido em `DB_NAME`. O script `src/db/db.sql` tem um exemplo de criação. As tabelas são criadas automaticamente pelo TypeORM ao subir a API (`synchronize: true`).

## Rodando localmente

```bash
git clone https://github.com/Sena32/task-manager-nest-api.git
cd task-manager-nest-api
npm install
cp env-example .env
npm run start:dev
```

## Comandos

| Comando | Uso |
|---|---|
| `npm run start` | Inicia a API |
| `npm run start:dev` | Inicia em modo watch |
| `npm run start:prod` | Inicia a partir do build (`dist/`) |
| `npm run build` | Compila o projeto |
| `npm run lint` | ESLint com correção automática |
| `npm run format` | Prettier |
| `npm run test` | Testes unitários |
| `npm run test:e2e` | Testes e2e |
| `npm run test:cov` | Cobertura de testes |

## Problemas comuns

| Sintoma | Solução |
|---|---|
| Erro de autenticação no PostgreSQL | Defina `DB_PASSWORD` no `.env`; ela não vem no `env-example`. |
| `database ... does not exist` | Crie o banco com o nome de `DB_NAME` antes de subir a API. |
| Dados inválidos são aceitos | Bug conhecido: o `ValidationPipe` não está ativo. |
