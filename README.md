# FTR - Pós-graduação Tech Developer 360º - Desafio Prático da Fase 3 - Financy

Projeto desenvolvido para o desafio prático da fase 3 do curso de Pós-graduação Tech Developer 360º da Faculdade de Tecnologia Rocketseat.

O objetivo é criar uma aplicação que permita a organização de finanças, com gestão de transações e categorias.

## Tecnologias

### Backend

- Node.js
- Express 5
- Apollo Server (GraphQL)
- Prisma ORM
- SQLite
- TypeScript
- JWT para autenticação

### Frontend

- React 19
- Vite
- Apollo Client
- TailwindCSS
- Zustand
- TypeScript

## Pré-requisitos

- Node.js 20+
- pnpm

## Como Rodar o Projeto

### 1. Clonar o repositório

```bash
git clone <url-do-repositorio>
cd financy
```

### 2. Configurar o Backend

```bash
cd backend
```

#### Instalar dependências

```bash
pnpm install
```

#### Criar arquivo .env

Crie um arquivo `.env` na pasta `backend` com o seguinte conteúdo:

```env
# JWT Secret for token signing
JWT_SECRET=sua-chave-secreta-aqui

# Database URL (SQLite)
DATABASE_URL="file:./dev.db"

# Server Port
PORT=4000
```

#### Gerar Prisma Client e rodar migrations

```bash
pnpm prisma generate
pnpm prisma migrate dev
```

#### Iniciar o servidor

```bash
pnpm dev
```

O backend estará disponível em: <http://localhost:4000/graphql>

### 3. Configurar o Frontend

Em outro terminal:

```bash
cd frontend
```

#### Instalar dependências

```bash
pnpm install
```

#### Criar arquivo .env (opcional)

Crie um arquivo `.env` na pasta `frontend`:

```env
VITE_API_URL=http://localhost:4000/graphql
```

#### Iniciar o servidor de desenvolvimento

```bash
pnpm dev
```

O frontend estará disponível em: <http://localhost:5173>

## Scripts Disponíveis

### Backend

| Comando                   | Descrição                                    |
|---------------------------|----------------------------------------------|
| `pnpm dev`                | Inicia o servidor em modo de desenvolvimento |
| `pnpm prisma generate`    | Gera o Prisma Client                         |
| `pnpm prisma migrate dev` | Executa as migrations do banco de dados      |

### Frontend

| Comando        | Descrição                            |
|----------------|--------------------------------------|
| `pnpm dev`     | Inicia o servidor de desenvolvimento |
| `pnpm build`   | Gera a build de produção             |
| `pnpm preview` | Visualiza a build de produção        |
| `pnpm lint`    | Executa o linter                     |

## Estrutura do Projeto

```
financy/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma    # Schema do banco de dados
│   │   └── migrations/      # Migrations do Prisma
│   └── src/
│       ├── resolvers/       # Resolvers GraphQL
│       ├── services/        # Lógica de negócio
│       ├── models/          # Modelos TypeGraphQL
│       ├── dtos/            # Data Transfer Objects
│       ├── middlewares/     # Middlewares de autenticação
│       └── utils/           # Utilitários (JWT, hash)
├── frontend/
│   └── src/
│       ├── components/      # Componentes React
│       ├── pages/           # Páginas da aplicação
│       ├── lib/graphql/     # Queries e Mutations GraphQL
│       ├── stores/          # Estado global (Zustand)
│       └── utils/           # Funções utilitárias
└── README.md
```

## Licença

ISC
