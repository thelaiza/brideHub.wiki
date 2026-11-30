# Casos de Uso

Consolida os casos de uso previstos no [RFC](https://github.com/thelaiza/bridehub/blob/main/documentation/RFC/RFC-BrideHub.pdf) e os dos módulos implementados no produto final. Veja também [Requisitos Funcionais](Requisitos-Funcionais) para o detalhamento de cada regra.

## Personas

| Persona | Perfil no sistema | Resumo |
|---|---|---|
| Usuária (Noiva) | Usuária autenticada | Organiza o próprio casamento: acessa o dashboard, controla fornecedores, orçamento e despesas, acompanha tarefas no Kanban e gerencia convidados e mesas. Só enxerga e altera os próprios dados. |
| Serviços externos | — | Perfil não humano — Google (OAuth 2.0) para autenticação federada e serviço de e-mail para envio do token de redefinição de senha. |

## Módulo de Autenticação

- **UC01 — Realizar login**: a usuária entra com a conta Google (OAuth 2.0) ou com e-mail e senha. O sistema valida as credenciais e emite o token JWT. Em caso de falha, exibe mensagem informativa e permite nova tentativa. Token ausente ou expirado em rota protegida retorna `401` e redireciona para o login.
- **UC02 — Cadastrar conta e redefinir senha**: a usuária cria a conta com nome, e-mail e senha. Se esquecer a senha, solicita a redefinição pelo e-mail, recebe um token temporário e define a nova senha, que invalida o token usado.
- **UC03 — Encerrar sessão**: a usuária faz logout e a sessão autenticada é encerrada.

## Módulo de Casamento e Dashboard

- **UC04 — Visualizar dashboard e editar dados do casamento**: a usuária acompanha a contagem regressiva e o resumo de orçamento, tarefas e fornecedores. Pode editar nomes do casal, data, local e orçamento total, e o painel é atualizado.

## Módulo de Fornecedores

- **UC05 — Cadastrar fornecedor**: a usuária registra nome, categoria, telefone, e-mail, valor contratado, status (`orçamento`, `contratado`, `pago`) e observações.
- **UC06 — Consultar e filtrar fornecedores**: a usuária lista, busca por nome e filtra por categoria e status.
- **UC07 — Editar e excluir fornecedor**: a usuária altera os dados de um fornecedor ou o exclui, após confirmação explícita. As despesas vinculadas são preservadas no histórico, com o vínculo removido.

## Módulo Financeiro

- **UC08 — Definir orçamento total**: a usuária define ou atualiza o orçamento total do casamento (valor maior que zero).
- **UC09 — Registrar despesa**: a usuária cadastra uma despesa com descrição, valor e categoria, vinculada ou não a um fornecedor.
- **UC10 — Registrar pagamento**: a usuária registra pagamentos parciais ou integrais de uma despesa, respeitando o valor total. O status muda entre `pendente`, `parcial` e `pago`.
- **UC11 — Visualizar resumo financeiro**: a usuária consulta total orçado, total pago, total pendente e percentual de execução.

## Módulo de Tarefas (Kanban)

- **UC12 — Criar tarefa**: a usuária cria uma tarefa com título, descrição opcional, categoria, prioridade e prazo. Ela entra na coluna A fazer.
- **UC13 — Mover, editar e excluir tarefa**: a usuária move a tarefa entre as colunas A fazer, Em andamento e Concluído (drag and drop ou alteração de status), edita seus campos ou a exclui, após confirmação.

## Módulo de Convidados e Mesas

- **UC14 — Gerenciar e importar convidados**: a usuária cadastra, edita, exclui e filtra convidados (nome, contato/e-mail, grupo/lado e status de confirmação). Também pode importar a lista em lote a partir de planilhas, respeitando as regras de unicidade de e-mail.
- **UC15 — Gerenciar mesas e alocar convidados**: a usuária cria, edita e exclui mesas (nome único no casamento) e vincula ou remove convidados em cada uma.