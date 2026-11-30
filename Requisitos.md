# Requisitos Funcionais

Consolida a especificação inicial do [RFC](https://github.com/thelaiza/bridehub/blob/main/documentation/RFC/RFC-BrideHub.pdf) e as funcionalidades implementadas no produto final. Veja também [Casos de Uso](Casos-de-Uso) para os fluxos operacionais correspondentes.

## Autenticação e Conta

| ID | Requisito |
|---|---|
| RF01 | O sistema deve permitir que a usuária realize login utilizando sua conta Google (OAuth 2.0) ou e-mail e senha cadastrados. |
| RF02 | O sistema deve permitir o cadastro de nova conta com nome, e-mail e senha, além de solicitar e redefinir senha esquecida via token enviado por e-mail. |
| RF03 | O sistema deve manter a sessão da usuária autenticada de forma segura via token JWT e permitir o encerramento da sessão (logout). |

## Dados do Casamento e Dashboard

| ID | Requisito |
|---|---|
| RF04 | O sistema deve permitir que a usuária visualize e edite os dados principais do casamento (nomes do casal, data do evento, local e orçamento total). |
| RF05 | O sistema deve exibir um painel inicial (Dashboard) com contagem regressiva para o casamento e resumo consolidado de orçamento, tarefas e fornecedores. |

## Fornecedores e Categorias

| ID | Requisito |
|---|---|
| RF06 | O sistema deve permitir que a usuária cadastre fornecedores com nome, categoria, telefone, e-mail, valor contratado, status (`orçamento`, `contratado`, `pago`) e observações. |
| RF07 | O sistema deve permitir que a usuária liste, busque e filtre fornecedores por categoria e por status. |
| RF08 | O sistema deve permitir que a usuária edite e exclua fornecedores cadastrados. |

## Controle Financeiro

| ID | Requisito |
|---|---|
| RF09 | O sistema deve permitir que a usuária defina e atualize o orçamento total previsto para o casamento. |
| RF10 | O sistema deve permitir que a usuária registre despesas vinculadas ou não a um fornecedor e a uma categoria. |
| RF11 | O sistema deve permitir o registro de pagamentos parciais ou integrais vinculados a cada despesa, atualizando automaticamente o saldo pago e pendente. |
| RF12 | O sistema deve exibir um resumo financeiro com total orçado, total pago, total pendente e percentual de execução. |

## Tarefas (Kanban)

| ID | Requisito |
|---|---|
| RF13 | O sistema deve permitir que a usuária crie tarefas com título, descrição opcional, categoria, prioridade e data de prazo. |
| RF14 | O sistema deve exibir as tarefas em um quadro Kanban organizado em três colunas: A fazer, Em andamento e Concluído. |
| RF15 | O sistema deve permitir que a usuária mova tarefas entre as colunas (drag and drop ou alteração de status), edite e exclua. |

## Convidados e Mesas

| ID | Requisito |
|---|---|
| RF16 | O sistema deve permitir que a usuária cadastre, edite, exclua e filtre convidados (nome, contato/e-mail, grupo/lado e status de confirmação/RSVP). |
| RF17 | O sistema deve permitir a importação em lote de convidados a partir de planilhas. |
| RF18 | O sistema deve permitir que a usuária crie, edite e exclua mesas do evento, vinculando e removendo convidados em cada mesa. |

## Requisitos Não Funcionais (RNF)

### Desempenho

| ID | Requisito |
|---|---|
| RNF01 | O sistema deve responder nas rotas principais da API em menos de 300 ms em condições normais de operação. |

### Segurança

| ID | Requisito |
|---|---|
| RNF02 | O sistema deve armazenar senhas exclusivamente com hash criptográfico forte (`bcrypt`), oferecer autenticação federada via Google OAuth 2.0 e proteger as rotas via JWT com expiração. |
| RNF03 | O sistema deve servir a comunicação em produção via HTTPS (CloudFront), com cabeçalhos de segurança HTTP (`CSP`, `HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`), CORS restrito e sanitização/validação de entradas. |

### Usabilidade

| ID | Requisito |
|---|---|
| RNF04 | O sistema deve oferecer interface web responsiva (React + Tailwind CSS), adaptada para desktop e dispositivos móveis, com confirmação explícita em ações destrutivas. |

### Disponibilidade

| ID | Requisito |
|---|---|
| RNF05 | O sistema deve ter uptime mínimo de 99% em produção durante o período de avaliação, com reinício automático de containers (`restart: unless-stopped`). |

### Qualidade e Testes

| ID | Requisito |
|---|---|
| RNF06 | O sistema deve manter cobertura de testes automatizados de no mínimo 75% de linhas no backend (Jest + Supertest) e 25% de linhas no frontend (Vitest + Testing Library), validada automaticamente no pipeline CI/CD e monitorada via SonarCloud. |

### Portabilidade e Infraestrutura

| ID | Requisito |
|---|---|
| RNF07 | O sistema deve ser totalmente containerizado com Docker e Docker Compose (API, Frontend/Nginx e PostgreSQL isolado), com deploy automatizado via GitHub Actions em instância AWS EC2 (`sa-east-1`). |

### Observabilidade

| ID | Requisito |
|---|---|
| RNF08 | O sistema deve expor métricas da API no formato Prometheus (`/metrics`), com visualização em dashboards no Grafana (acesso restrito via túnel AWS SSM) e persistência estruturada de logs HTTP no AWS CloudWatch Logs com retenção de 30 dias. |

## Regras de Negócio (RN)

| ID | Regra |
|---|---|
| RN01 | Apenas usuárias autenticadas podem acessar os recursos da aplicação. Todas as rotas de negócio da API exigem um token JWT válido, retornando `401 Unauthorized` caso ele esteja ausente ou expirado. |
| RN02 | Todos os registros (casamento, fornecedores, categorias, despesas, pagamentos, tarefas, convidados e mesas) pertencem exclusivamente à usuária autenticada, sendo impossível visualizar ou alterar dados de outras contas. |
| RN04 | Cada casamento possui um único valor de orçamento total, que pode ser atualizado a qualquer momento, desde que seja maior que zero. |
| RN05 | Ao excluir um fornecedor, as despesas vinculadas a ele são preservadas no histórico financeiro da usuária, tendo apenas o vínculo (`vendorId`) removido. |
| RN06 | Não é permitido cadastrar duas mesas com o mesmo nome para o mesmo casamento, nem duplicar e-mails de convidados dentro da mesma lista. |
| RN07 | Tokens de redefinição de senha possuem validade temporária limitada e são invalidados imediatamente após o uso. |