# Meu Painel — controle financeiro pessoal

Painel pessoal para acompanhar cartões, faturas, gastos fixos e avulsos, receitas e investimentos. Roda inteiramente no navegador — sem servidor, sem backend, sem coleta de dados.

## Como usar

Acesse a URL publicada pelo GitHub Pages (veja em **Settings → Pages** deste repositório) e, no celular, use "Adicionar à Tela de Início" (Safari/Chrome) para instalar como app.

## Onde ficam os meus dados?

Tudo é salvo **localmente no seu navegador** (localStorage), vinculado a este endereço. Nada é enviado para nenhum servidor — inclusive este repositório no GitHub não armazena nenhum dado financeiro, só o código do app.

## Backup

Dentro do app: **Resumo → Dados & backup**
- **Exportar** — copia ou baixa um arquivo `.json` com todos os seus dados.
- **Importar** — cola o texto ou escolhe o arquivo `.json` para restaurar.

Faça backup sempre antes de limpar o cache do navegador, trocar de celular, ou reinstalar o app.

## Estrutura

Um único arquivo `index.html` (HTML + CSS + JavaScript), sem dependências externas além de fontes do Google Fonts.

## Abas

- **Resumo** — saldo em caixa, fluxo do mês, próximos vencimentos, por cartão e por categoria.
- **Cartões** — cadastro de cartões, com dia de fechamento (para a fatura seguir o ciclo real) e vencimento.
- **Cobranças** — recorrentes no cartão (assinaturas) e compras avulsas datadas.
- **Gastos** — gastos fixos (aluguel, contas) e gastos avulsos, fora do cartão.
- **Ganhos** — receitas e investimentos.
