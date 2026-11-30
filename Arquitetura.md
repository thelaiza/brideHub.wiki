# Arquitetura

Extraído da seção 5 do [RFC v1.0](https://github.com/thelaiza/bridehub/blob/main/documentation/RFC/RFC-BrideHub.pdf), que também traz o Diagrama Entidade-Relacionamento (Figura 32) completo, complementado pela implementação atual do BrideHub.

## Diagrama C4 — Nível 1: Contexto

Quem usa a plataforma (a noiva) e com quais serviços externos ela se integra: Google OAuth 2.0 para autenticação federada e serviço de envio de e-mails para recuperação de senha.

![Diagrama C4 — Contexto](https://raw.githubusercontent.com/thelaiza/bridehub/main/documentation/assets/c4_nivel1_contexto.png)

## Diagrama C4 — Nível 2: Containers

![Diagrama C4 — Containers](https://raw.githubusercontent.com/thelaiza/bridehub/main/documentation/assets/c4_nivel2_containers.png)

## Diagrama C4 — Nível 3: Componentes

![Diagrama C4 — Componentes](https://raw.githubusercontent.com/thelaiza/bridehub/main/documentation/assets/c4_nivel3_componentes.png)

## Stack Tecnológica

| Tecnologia | Função | Justificativa |
|---|---|---|
| React + Vite + TypeScript | Frontend (SPA) | Arquitetura de componentes reutilizáveis, tipagem estática e build rápido com HMR; servida via Nginx em produção. |
| Tailwind CSS | Estilização | Agilidade na construção de interface responsiva (desktop e mobile) com consistência visual. |
| Node.js + Express + TypeScript | API REST (backend) | Unifica JavaScript/TypeScript em toda a stack; organização modular por rotas, controllers, services e middlewares. |
| PostgreSQL | Banco de dados relacional | Persistência transacional para usuárias, casamentos, fornecedores, despesas, pagamentos, tarefas, convidados e mesas; isolado na rede interna do Docker. |
| Prisma ORM | Acesso a dados | Modelagem declarativa, tipagem forte e migrações versionadas (`prisma/migrations`), com proteção contra SQL injection. |
| JWT + bcrypt + Google OAuth 2.0 | Autenticação e segurança | Login com Google OAuth 2.0 ou credenciais com hash `bcrypt`, proteção de rotas por JWT e redefinição de senha por token. |
| Docker + Docker Compose | Containerização e orquestração | Empacota API, frontend/Nginx, PostgreSQL e os serviços opcionais de observabilidade em containers reproduzíveis. |
| GitHub Actions + AWS EC2 / CloudFront | CI/CD e hospedagem | Pipeline automatizado de lint, testes, cobertura e deploy na AWS EC2 (`sa-east-1`), com Nginx reverso e distribuição HTTPS via CloudFront. |
| Prometheus + Grafana + CloudWatch Logs | Observabilidade | Métricas da API em `/metrics`, dashboards no Grafana (acesso via túnel SSM) e logs HTTP persistidos no CloudWatch Logs (`awslogs`, retenção de 30 dias). |

## Principais Componentes

O sistema é estruturado em cinco camadas funcionais:

- **Frontend (React + Vite + Nginx)** — interface web responsiva organizada em páginas (`LoginPage`, `ResetPasswordPage`, `DashboardPage`, `FornecedoresPage`, `FinanceiroPage`, `TarefasPage`, `ConvidadosPage`, `MesasPage`) e diálogos de criação, edição e importação. O Nginx atua como proxy reverso, aplicando cabeçalhos de segurança HTTP e encaminhando `/api/` para o backend.
- **API REST e Middlewares (Node.js + Express)** — ponto único de entrada do backend. Cada requisição passa por CORS, parsing JSON, autenticação JWT (`authMiddleware`), coleta de métricas (`/metrics`) e logging estruturado (`httpLogger`) antes de chegar aos controllers.
- **Serviços de Domínio (Services)** — concentram as regras de negócio: autenticação (local e Google), envio de e-mails de recuperação (`emailService`), importação em lote de convidados (`importGuestService`), consolidação dos indicadores do dashboard (`dashboardService`) e cálculos financeiros (orçamento, pagamentos e alertas de estouro).
- **Camada de Persistência (Prisma + PostgreSQL)** — abstrai o acesso ao banco relacional, com migrações aplicadas via `prisma migrate deploy` e isolamento dos dados por usuária autenticada.
- **Observabilidade e Infraestrutura** — stack Docker Compose em produção na AWS EC2 (`sa-east-1`) atrás do CloudFront, com Prometheus e Grafana no perfil `observability` e envio contínuo dos logs da API para o CloudWatch Logs.

## Modelo de Dados (resumo)

- **User** — usuárias autenticadas: credenciais, dados de recuperação de senha e vínculo com todos os recursos do planejamento.
- **Wedding** — dados do casamento da usuária: nomes do casal, data, local e orçamento total.
- **Vendor** / **Category** — fornecedores (nome, categoria, contato, valor contratado, status e observações) e categorias do evento. Ao excluir um fornecedor, as despesas vinculadas perdem o vínculo (`vendorId`) sem serem apagadas.
- **Expense** / **Payment** — despesas do casamento (vinculadas ou não a fornecedor e categoria) e lançamentos de pagamento, parciais ou integrais, que determinam o status financeiro e o saldo pendente.
- **Task** — tarefas do quadro Kanban: título, descrição, categoria, prioridade, prazo e status/posição nas colunas (`A fazer`, `Em andamento`, `Concluído`).
- **Guest** / **Table** — convidados do evento (com importação em lote e controle de confirmação) e mesas com a alocação dos convidados.

Veja o Diagrama Entidade-Relacionamento completo (Figura 32) na seção 5.2 do [RFC v1.0](https://github.com/thelaiza/bridehub/blob/main/documentation/RFC/RFC-BrideHub.pdf).

![Diagrama Entidade-Relacionamento (ERD)](https://raw.githubusercontent.com/thelaiza/bridehub/main/documentation/assets/erd_bd.png)