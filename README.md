# NestJS gRPC Microservices

Aplicação de microserviços usando NestJS e gRPC com monorepo.

## Descrição

Este projeto implementa uma arquitetura de microserviços usando NestJS com comunicação gRPC. O projeto está organizado em um monorepo contendo:

- **API Gateway**: Serviço REST que atua como ponto de entrada para as requisições HTTP
- **Auth Service**: Microserviço gRPC para gerenciamento de usuários
- **Common Library**: Biblioteca compartilhada contendo tipos e definições TypeScript gerados a partir do Protocol Buffers

## Estrutura do Projeto

```
nestjs-grpc/
├── apps/
│   ├── apigateway/         # API Gateway REST
│   │   └── src/
│   │       ├── main.ts
│   │       └── users/      # Módulo de usuários
│   └── auth/               # Microserviço de autenticação
│       └── src/
│           ├── main.ts
│           └── users/      # Controlador gRPC de usuários
├── libs/
│   └── common/             # Biblioteca compartilhada
│       └── src/
│           └── types/      # Tipos TypeScript gerados do proto
└── proto/
    └── auth.proto          # Definições Protocol Buffers
```

## Tecnologias

- NestJS 11
- gRPC
- Protocol Buffers
- TypeScript
- RxJS
- pnpm

## Pré-requisitos

- Node.js 18+
- pnpm
- Protocol Buffers Compiler (protoc) - opcional, apenas se for modificar os arquivos .proto

## Instalação

```bash
pnpm install
```

## Executando a Aplicação

### Desenvolvimento

Execute os serviços em terminais separados:

```bash
# Terminal 1 - Auth Service (gRPC)
pnpm run start:dev auth

# Terminal 2 - API Gateway (REST)
pnpm run start:dev apigateway
```

O Auth Service estará disponível na porta padrão gRPC e o API Gateway em `http://localhost:3000`.

### Produção

```bash
pnpm run build
pnpm run start:prod
```

## Endpoints da API

### Usuários

- `POST /users` - Criar novo usuário
  - Body: `{ "username": "string", "password": "string", "age": number }`
  
- `GET /users` - Listar todos os usuários

- `GET /users/:id` - Buscar usuário por ID

- `PATCH /users/:id` - Atualizar usuário
  - Body: `{ "socialMedia": { "twitterUri": "string", "fbUri": "string" } }`

- `DELETE /users/:id` - Remover usuário

- `POST /users/email` - Stream de usuários com paginação

## Testes

```bash
# Testes unitários
pnpm run test

# Testes e2e
pnpm run test:e2e

# Cobertura de testes
pnpm run test:cov

# Testes em modo watch
pnpm run test:watch
```

## Arquitetura

### Comunicação gRPC

A comunicação entre o API Gateway e o Auth Service é feita através de gRPC:

1. O arquivo `auth.proto` define os serviços e mensagens
2. Os tipos TypeScript são gerados automaticamente e armazenados em `@app/common`
3. O API Gateway atua como cliente gRPC
4. O Auth Service implementa o servidor gRPC

### Fluxo de Requisição

```
Cliente HTTP → API Gateway (REST) → Auth Service (gRPC) → Resposta
```

## Protocol Buffers

O arquivo `proto/auth.proto` define:

- Mensagens (DTOs): `User`, `CreateUserDto`, `UpdateUserDto`, etc.
- Serviço: `UsersService` com métodos RPC
- Streaming bidirecional para queries paginadas

## Desenvolvimento

### Adicionando Novos Métodos

1. Defina o método no arquivo `.proto`
2. Regenere os tipos TypeScript (se necessário)
3. Implemente o método no controller do Auth Service
4. Adicione o endpoint correspondente no API Gateway

### Estrutura de Monorepo

O projeto usa o sistema de workspaces do NestJS:

- `apps/`: Aplicações executáveis
- `libs/`: Bibliotecas compartilhadas
- Configuração centralizada em `nest-cli.json`

## Scripts Disponíveis

```bash
pnpm run start:dev [app]  # Inicia app em modo desenvolvimento
pnpm run build            # Compila todos os apps
pnpm run format           # Formata código com Prettier
pnpm run lint             # Executa ESLint
```

## Recursos

- [Documentação NestJS](https://docs.nestjs.com)
- [Documentação gRPC](https://grpc.io/docs/)
- [Protocol Buffers Guide](https://protobuf.dev/)

## Licença

UNLICENSED
# nestjs-grpc
