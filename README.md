<div align="center">

# Task Manager Nest API

**API REST em NestJS para cadastro de usuários e de tarefas, com PostgreSQL e TypeORM.**

![Linguagem](https://img.shields.io/github/languages/top/Sena32/task-manager-nest-api)
![Status](https://img.shields.io/badge/status-estudo-yellow)

[Documentação](docs/) · [Reportar problema](https://github.com/Sena32/task-manager-nest-api/issues)

</div>

## Sobre

API feita em maio de 2023 como desafio e estudo de NestJS. Ela gerencia usuários (com endereço) e as tarefas de cada usuário.

## Funcionalidades

- CRUD de usuários com endereço (`/v1/user`)
- CRUD de tarefas ligadas a um usuário (`/v1/task`)
- Tabelas criadas automaticamente pelo TypeORM

## Stack

Node.js · TypeScript · NestJS 9 · TypeORM · PostgreSQL · Jest

## Como rodar

Pré-requisitos: Node.js e um PostgreSQL com o banco criado.

```bash
npm install
cp env-example .env   # preencha as variáveis, incluindo DB_PASSWORD
npm run start:dev
```

Variáveis e criação do banco em [docs/SETUP.md](docs/SETUP.md).

## Testes

Ainda não há testes do domínio: só os testes do scaffold do NestJS (`npm run test` e `npm run test:e2e`). Próximo passo: testes unitários dos services e e2e dos endpoints.

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md): rotas, camadas, modelo de dados e pontos de atenção
- [Setup](docs/SETUP.md): variáveis de ambiente, banco e comandos

## O que estudei aqui

- Estrutura de módulos, controllers e services do NestJS
- Entidades e relacionamentos com TypeORM
- DTOs com class-validator
- Configuração por variáveis de ambiente com `@nestjs/config`

## Roadmap

- [x] CRUD de usuários e tarefas
- [ ] Ativar o `ValidationPipe` global (hoje a validação dos DTOs não roda)
- [ ] Guardar senhas com hash e não devolvê-las nas respostas
- [ ] Trocar os `try/catch` que só fazem `console.log` por exceções HTTP
- [ ] Testes dos services e dos endpoints
- [ ] Docker Compose com PostgreSQL e CI no GitHub Actions

---
<div align="center">

Feito por <a href="https://github.com/Sena32">Ailton Sena</a>

[![GitHub Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sena32/)
[![Linkedin Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ailtonsenap/)

</div>
