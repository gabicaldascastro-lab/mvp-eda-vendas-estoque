# Análise Exploratória de Vendas e Estoque: Rupturas e Vendas Não Atendidas no Varejo

Projeto desenvolvido como MVP da pós-graduação em Ciência de Dados e Analytics da PUC-Rio.

## Sobre o projeto

A falta de produtos em estoque pode representar oportunidades de venda perdidas para uma empresa. Neste projeto, realizei uma análise exploratória de dados para investigar a relação entre demanda e rupturas de estoque, identificar os produtos com maior impacto financeiro potencial e avaliar a qualidade dos dados disponíveis.

A análise utilizou uma base de dados sintética, com 150 produtos distribuídos em cinco categorias, considerando 24 meses de registros, de setembro de 2024 a agosto de 2026.

## Perguntas investigadas

- Um pequeno grupo de produtos concentra a maior parte do faturamento potencial perdido por falta de estoque?
- Produtos com maior demanda apresentam maior frequência de rupturas de estoque?

## Principais resultados

- **21.122 unidades** de vendas não atendidas por rupturas de estoque.
- **US$ 323.600,06** em faturamento potencial perdido durante os 24 meses analisados.
- **1,36%** do faturamento potencial total correspondeu às oportunidades de venda não atendidas.
- **20% dos produtos** concentraram **93,06%** do faturamento potencial perdido.
- Foi identificada uma associação positiva fraca entre demanda estimada e frequência de rupturas (correlação de Spearman de **0,2083**).

Os resultados mostram a importância de considerar não apenas o volume de demanda, mas também o impacto financeiro das rupturas ao definir prioridades para a gestão de estoque.

## Ferramentas e metodologia

A análise foi desenvolvida em Python, utilizando Pandas, NumPy e Matplotlib, no ambiente Google Colab.

O trabalho incluiu inspeção e avaliação da qualidade dos dados, estatísticas descritivas, visualizações, criação de indicadores e comparação de alternativas de pré-processamento.

Não foram treinados modelos de machine learning, pois o objetivo do MVP foi realizar uma análise exploratória e descritiva.

## Base de dados

Os dados são sintéticos, gerados por meio da ferramenta [Inventory Data Studio](https://inventoryoptimization.pro/inventory-data-studio/), em 17 de novembro de 2026.

O arquivo utilizado está disponível na pasta `dados` deste repositório.

## Acesso ao projeto

- [Notebook completo no GitHub](MVP_Analise_Vendas_Estoque.ipynb)
- [Executar ou visualizar no Google Colab](https://colab.research.google.com/drive/1r_MAhlsNstyk8U5_dKM-j3Bv-tm8IRde?usp=sharing)
- [Base de dados utilizada](dados/items_and_stock.csv)

## Observação

Por utilizar dados sintéticos, os resultados não representam uma empresa real. O faturamento potencial perdido foi calculado a partir das unidades de vendas não atendidas por falta de estoque e dos respectivos preços de venda, não correspondendo ao lucro perdido.
