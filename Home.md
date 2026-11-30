# BrideHub

Aplicação web gratuita para planejamento e organização de casamentos — centraliza em um único lugar o controle de convidados, mesas, tarefas, despesas, categorias e fornecedores, eliminando a dependência de planilhas complexas e de cerimonialistas.

Projeto de TCC — Engenharia de Software, Católica SC. Autora: Laíza Carolina da Silva.

## Links rápidos

- 🌐 [Ambiente em produção](https://d3a3woaasytnmd.cloudfront.net)
- 💻 [Repositório no GitHub](https://github.com/thelaiza/brideHub)
- 📄 [RFC completo](https://github.com/thelaiza/brideHub/blob/main/documentation/RFC/RFC-BrideHub.pdf) — visão do produto, problema, escopo e objetivos

## Páginas desta Wiki

| Página | Conteúdo |
|---|---|
| [Requisitos Funcionais](Requisitos-Funcionais) | RFs, requisitos não funcionais (RNF) e regras de negócio (RN) |
| [Casos de Uso](Casos-de-Uso) | UCs organizados por módulo e perfis de usuário |
| [Arquitetura](Arquitetura) | Diagramas C4 (Contexto, Containers, Componentes), stack tecnológica e modelo de dados |
| [Deploy e Instalação](Deploy-e-Instalação) | Variáveis de ambiente, como rodar local (com e sem Docker) e como funciona o deploy automatizado |

## Visão geral do sistema

O BrideHub é voltado para a noiva (ou casal) que organiza o próprio casamento, em torno de cinco módulos principais:

- **Convidados** — cadastro e controle da lista de convidados.
- **Mesas** — organização dos convidados nas mesas da festa.
- **Tarefas** — checklist de planejamento do casamento.
- **Despesas** — controle do orçamento e dos gastos.
- **Fornecedores** — cadastro e acompanhamento dos fornecedores contratados.

Mais contexto sobre o problema, o público-alvo e a justificativa de escopo está no [RFC](https://github.com/thelaiza/brideHub/blob/main/documentation/RFC/RFC-BrideHub.pdf).