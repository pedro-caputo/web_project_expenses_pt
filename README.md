# Rastreador de Despesas

Projeto final opcional de JavaScript (Sprint 4) desenvolvido no programa da TripleTen em parceria com o Instituto Reciclar. Trata-se de uma página web interativa para registrar gastos por categoria, definir um orçamento e acompanhar estatísticas financeiras diretamente no navegador.

## Funcionalidades

- **Definir orçamento:** permite informar um valor de orçamento e atualizar o saldo automaticamente.
- **Adicionar despesas por categoria:** inclui novas despesas por meio do popup **Nova Despesa** nas categorias fixas: Mercado (`groceries`), Comer fora (`restaurants`), Transporte (`transport`), Casa (`home`) e Assinaturas (`subscriptions`).
- **Estatísticas gerais:**
  - Total de despesas.
  - Despesa média (exibe `0.00` quando não há despesas).
  - Saldo restante com indicador visual de cor: vermelho quando negativo, laranja quando abaixo de 25% do orçamento e verde nos demais casos.
- **Estatísticas por categoria:** exibe o total acumulado em cada uma das 5 categorias e destaca a categoria com maior gasto.
- **Gerenciamento da lista:** permite remover despesas individuais e reiniciar os dados para o estado inicial com o botão **Limpar tudo**.

## Tecnologias

- HTML5
- CSS3
- JavaScript puro (variáveis, arrays aninhados, loops, condicionais e funções)

## Estrutura de arquivos

- `index.html` — estrutura da página, formulário do popup e vinculação dos estilos e scripts.
- `scripts/calculations.js` — lógica de cálculos das despesas, orçamento, saldo, cor do saldo, totais por categoria, maior categoria e adição de novas entradas.
- `scripts/handle-html.js` — manipulação do DOM, eventos dos botões/formulário e atualização da interface.
- `scripts/index.js` — carregamento e persistência dos dados no `localStorage` do navegador e inicialização da página.

## Como executar localmente

1. Clone o repositório:
   ```bash
   git clone https://github.com/pedro-caputo/web_project_expenses_pt.git
   ```
2. Acesse a pasta do projeto:
   ```bash
   cd web_project_expenses_pt
   ```
3. Abra o arquivo `index.html` diretamente no navegador.

## Observação

O HTML, o CSS e os arquivos `scripts/handle-html.js` e `scripts/index.js` foram fornecidos prontos como parte do template do curso. A lógica de cálculos e controle de despesas em `scripts/calculations.js` e a vinculação dos scripts em `index.html` foram implementadas por mim.
