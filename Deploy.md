# Deploy e Instalação

## Pré-requisitos

| Cenário | Requisitos |
|---|---|
| Rodar com Docker (recomendado) | [Docker](https://docs.docker.com/get-docker/) e Docker Compose |
| Rodar sem Docker (desenvolvimento) | Node.js e um PostgreSQL acessível |

## Variáveis de ambiente

Copie `.env.example` para `.env` na raiz do repositório e ajuste os valores:

| Variável | Descrição | Exemplo / Padrão |
|---|---|---|
| `DATABASE_URL` | String de conexão do PostgreSQL usada pelo Prisma | `postgresql://bridehub:bridehub@localhost:5432/bridehub?schema=public` |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | Credenciais do container do PostgreSQL (Docker Compose) | `bridehub` / `bridehub` / `bridehub` |
| `API_PORT` | Porta interna em que a API escuta | `3333` |
| `NODE_ENV` | Ambiente da API (`development`, `test` ou `production`) | `production` |
| `JWT_SECRET` | Segredo de assinatura dos tokens JWT — **obrigatório em produção** | — |
| `CORS_ORIGINS` | Lista separada por vírgula com as origens permitidas pela API | `https://d3a3woaasytnmd.cloudfront.net` |
| `FRONTEND_URL` | URL base do frontend (usada nos links de redefinição de senha enviados por e-mail) | `https://d3a3woaasytnmd.cloudfront.net` |
| `VITE_GOOGLE_CLIENT_ID` | Client ID do Google OAuth 2.0 para login federado | — |
| `VITE_API_URL` | Base URL da API no build do frontend (em produção, `/api` via proxy Nginx) | `/api` |
| `RESEND_API_KEY` / `RESEND_FROM` | Credenciais da API Resend para envio transacional de e-mails de recuperação de senha | — |
| `WEB_PORT` | Porta exposta pelo container Nginx do frontend no host | `80` |
| `GRAFANA_PASSWORD` | Senha do usuário `admin` do Grafana (perfil `observability`) | — |

O `.env` nunca é versionado (está no `.gitignore`) — segredos reais (`JWT_SECRET`, `RESEND_API_KEY`, `POSTGRES_PASSWORD`, `GRAFANA_PASSWORD`) não devem ser commitados.

## Rodando com Docker Compose

```bash
git clone https://github.com/thelaiza/bridehub.git
cd bridehub
cp .env.example .env   # ajuste as variáveis de ambiente
docker compose up -d --build
```

Isso sobe três containers, conforme o Diagrama C4 de Containers (ver [Arquitetura](Arquitetura)):

- `api` — API REST (Node.js + Express), porta `3333`
- `web` — frontend React servido como estático via Nginx, que também faz proxy de `/api/*` para o container `api` — porta `WEB_PORT` (padrão `80`)
- `db` — PostgreSQL, isolado na rede interna do Docker

Acessos locais:

- Frontend: http://localhost (porta configurável via `WEB_PORT`)
- API: http://localhost:3333
- Healthcheck: `GET /api/status` (http://localhost:3333/api/status)

Para aplicar as migrações do Prisma manualmente, caso necessário:

```bash
docker compose exec api npx prisma migrate deploy
```

### Observabilidade (opcional)

A API expõe métricas no formato Prometheus em `GET /metrics`. Os containers de Prometheus e Grafana ficam atrás do profile `observability` do `docker-compose.yml` e **não sobem por padrão**:

```bash
docker compose --profile observability up -d --build
```

O Grafana fica disponível em http://localhost:3000 (usuário `admin` e a senha definida em `GRAFANA_PASSWORD`). Em produção, o acesso ao Grafana e ao Prometheus é feito apenas via túnel AWS SSM Port Forwarding.

Os logs HTTP da API são enviados ao AWS CloudWatch Logs (driver `awslogs`, grupo `/bridehub/api`, retenção de 30 dias).

## Rodando sem Docker (desenvolvimento local)

Útil para ter hot-reload no backend e no frontend. O serviço `db` do `docker-compose.yml` fica isolado na rede interna do Docker, de propósito, então para desenvolvimento local suba um PostgreSQL avulso:

```bash
docker run -d --name bridehub-db -e POSTGRES_USER=bridehub -e POSTGRES_PASSWORD=bridehub -e POSTGRES_DB=bridehub -p 5432:5432 postgres:16-alpine
```

Backend:

```bash
cd backend
npm install
npx prisma generate
npx prisma migrate deploy   # aplica as migrações existentes
npm run dev                 # http://localhost:3333
```

Frontend (em outro terminal):

```bash
cd frontend
npm install
npm run dev   # servidor de desenvolvimento Vite, com proxy de /api para o backend
```

## Testes

```bash
# Backend — Jest + Supertest, meta de cobertura: 75% linhas
cd backend
npm run test:coverage

# Frontend — Vitest + Testing Library, meta de cobertura: 25% linhas
cd frontend
npm run test:coverage
```

Esses testes são executados automaticamente pelo CI a cada push.

## Deploy automatizado (CI/CD)

Pipeline: [`.github/workflows/ci.yml`](https://github.com/thelaiza/bridehub/blob/main/.github/workflows/ci.yml) — GitHub Actions. Não há deploy manual via SSH/FTP.

A cada push ou merge na branch `main`:

1. **Qualidade e Testes** — instala as dependências, roda o lint e os testes com cobertura de backend e frontend, e valida as metas mínimas (75% e 25% de linhas). A qualidade do código também é monitorada via SonarCloud.
2. Se o passo anterior passar, o **deploy** atualiza o ambiente de produção na AWS EC2 (`sa-east-1`): os containers são reconstruídos com Docker Compose e a aplicação é validada pelo healthcheck em `/api/status`.

**Infraestrutura de produção:**

- Docker Compose na instância EC2, com Nginx como proxy reverso e cabeçalhos de segurança HTTP.
- Distribuição HTTPS via CloudFront ([d3a3woaasytnmd.cloudfront.net](https://d3a3woaasytnmd.cloudfront.net)).
- Métricas via Prometheus/Grafana, acessadas por túnel AWS SSM Port Forwarding.
- Logs persistidos no AWS CloudWatch Logs (`/bridehub/api`, retenção de 30 dias).

Para reproduzir o deploy manualmente em um servidor novo, os passos são os mesmos da seção "Rodando com Docker Compose" acima.