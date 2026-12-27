# Lab 03 — Análise de Campanhas de Marketing

Quem são os clientes, quanto gastam e quem responde às campanhas? Dashboard em 4 visões, construído no Power BI.

📊 [**Baixar arquivo do Power BI (.pbix)**](./Lab03.pbix) · 🗃️ [Base de dados](./dados/dados_marketing.csv)

| 👥 Clientes | 💰 Salário anual médio | 🛒 Gasto total | 🎯 Compraram na campanha |
| :---: | :---: | :---: | :---: |
| **1.999** | **51,98 mil** | **1,2 milhão** | **16%** |

---

## 1. Visão Cliente
**Quem é o cliente?** Metade tem Curso Superior (999) e a maioria é solteira (1.197).

![Visão Cliente](./visao-cliente.png)

## 2. Visão Comportamental de Compra
**Onde está o gasto?** Clientes sem filhos em casa somam cerca de 86% do total gasto.

![Visão Comportamental](./visao-comportamental.png)

## 3. Performance das Campanhas
**Quem compra?** Quem comprou tem salário médio maior (59 mil contra 51 mil). A taxa de compra cai com mais filhos em casa: 18% (nenhum), 13% (um) e 5% (dois, grupo pequeno, de 39 clientes).

![Visão Campanhas](./visao-campanhas.png)

## 4. Padrões de Compra por Ponto de Venda
**O que e onde se compra?** Eletrônicos (50%) e Móveis (27%) concentram os gastos. Os Estados Unidos respondem por 49% do total e também têm o maior número de clientes (977).

![Visão Pontos de Venda](./visao-pontos-de-venda.png)

---

## 🗃️ Sobre os dados
* Uma tabela com 2.000 registros: perfil do cliente, gastos em 6 categorias, canais de compra, campanhas e país.
* O dashboard considera 1.999 clientes: fica de fora um registro com salário de 666.666, valor muito distante dos demais.
* A evolução anual agrupa os gastos pelo **ano de cadastro do cliente** (2018–2023), pois a base não traz a data de cada compra.

## Fonte
Data Science Academy
