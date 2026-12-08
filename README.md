# Análise de Dados de Crédito: Estratégias para Impulsionar a Receita de Cartões

## Introdução 

Recentemente, mergulhei em uma análise aprofundada dos dados de clientes de cartão de crédito de um banco, com o objetivo de entender a queda de 23% na receita YoY do produto. O dataset utilizado é uma amostra do arquivo original "credito.csv" ( disponível em: https://github.com/andre-marcos-perez/ebac-course-utils/tree/main/dataset).

## Metodologia

A análise exploratória de dados foi conduzida seguindo as etapas:

1. **Coleta e Preparação de Dados:** Criado uma pasta utilizando o S3 Bucket para carregar o arquivo e foi criada uma tabela no AWS Athena.
2.  **Análise Descritiva:** Utilizando SQL para exploração e análise, pude desvendar insights sobre o comportamento dos clientes e identificar oportunidades estratégicas.

## Principais Descobertas

- 27% dos clientes ganham menos de $40K por ano, e essa faixa concentra 31% do valor transacionado entre quem informou a renda.
- 96% da base usa o cartão Blue.
- O cartão Silver tem limite 3 vezes maior que o Blue, mas o gasto médio é só 2% maior.

## Recomendação

Não fazer um upgrade em massa. Testar a oferta do Silver em parte dos 320 clientes Blue com limite e número de transações acima da média, comparando com um grupo de controle.

## Limitações

- A base não tem histórico no tempo, então não explica a causa da queda de 23% na receita.
- A análise mostra associação, não causa, e não houve teste estatístico.

## Estrutura do Projeto

O repositório está organizado da seguinte forma:

*   `analise_exploratoria_de_dados_credito.ipynb`: Notebook Jupyter contendo as consultas SQL da análise exploratória de dados no AWS Athena.
*   `credito.csv`: Arquivo utilizado nas consultas
*   `Imagens`: Print das consultas realizadas
*   `README.md`: Este arquivo, com a descrição detalhada do projeto.
