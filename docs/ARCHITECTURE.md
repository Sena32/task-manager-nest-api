# Arquitetura: Task Manager Nest API

## Visão geral

API em **NestJS 9** com um único módulo de domínio (`ApiModule`), que reúne os controllers, services e entidades de usuários e tarefas. A persistência usa TypeORM com PostgreSQL e `synchronize: true`, que cria e altera as tabelas a partir das entidades.

```mermaid
flowchart LR
    Client[Cliente HTTP] --> Ctrl["controllers<br/>/v1/user, /v1/task"]
    Ctrl --> Svc[services<br/>UserService, TaskService]
    Svc --> Repo[Repositórios TypeORM]
    Repo --> DB[(PostgreSQL)]
```

## Rotas

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/v1/user` | Lista os usuários |
| `GET` | `/v1/user/:id` | Busca um usuário |
| `POST` | `/v1/user` | Cria um usuário com endereço |
| `PUT` | `/v1/user/:id` | Atualiza um usuário |
| `DELETE` | `/v1/user/:id` | Exclui um usuário |
| `GET` | `/v1/task` | Lista as tarefas |
| `GET` | `/v1/task/:id` | Busca uma tarefa |
| `POST` | `/v1/task` | Cria uma tarefa |
| `PUT` | `/v1/task/:id` | Atualiza uma tarefa |
| `DELETE` | `/v1/task/:id` | Exclui uma tarefa |

Exemplos de payload em `model-api.json`.

## Módulos

| Módulo | Responsabilidade | Pasta |
|---|---|---|
| ApiModule | Registro de controllers, services e entidades | `src/api/api.module.ts` |
| Controllers | Rotas REST de usuários e tarefas | `src/api/controllers` |
| Services | Regras de CRUD | `src/api/services` |
| DTOs | Validação de entrada com class-validator | `src/api/dtos` |
| Entidades | `User`, `Address` e `Task` | `src/api/entities` |
| Banco | Configuração do TypeORM e script de criação do banco | `src/db` |
| Helpers | Leitura das variáveis de ambiente | `src/helpers` |

## Modelo de dados

```mermaid
erDiagram
    USER ||--|| ADDRESS : "address"
    USER ||--o{ TASK : "tasks"
    USER {
        int id
        string name
        string lastName
        string cpf
        string email
        string password
    }
    ADDRESS {
        int id
        string street
        int number
        string city
        string state
        string country
        string cep
    }
    TASK {
        int id
        string title
        string description
        int status
        Date createdAt
    }
```

## Pontos de atenção

- O `ValidationPipe` não está ativo, então as regras dos DTOs nunca rodam.
- As senhas são gravadas em texto puro e devolvidas no `GET`.
- Não há autenticação.
- Os `try/catch` dos services só fazem `console.log` e engolem os erros.
- `synchronize: true` não é seguro em produção; o ideal são migrations.
- O `env-example` não lista `DB_PASSWORD`, que o código lê.
