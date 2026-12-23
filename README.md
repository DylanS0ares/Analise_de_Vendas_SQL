# Análise de Vendas com SQL

Análise de vendas com SQL: consultas, agregações e insights para decisão.

## Objetivo

Demonstrar, em um notebook Jupyter, como usar SQL sobre um banco SQLite para responder perguntas sobre vendas: quais categorias faturam mais, quais clientes mais compram, como as vendas se distribuem e como classificar vendas por valor.

## Dados

O próprio notebook (`notebooks/analise_vendas.ipynb`) cria o banco `dados/vendas.db` e insere dados de exemplo em duas tabelas:

- `vendas`: `id`, `data`, `produto`, `categoria`, `quantidade`, `preco_unitario` e `cliente_id`.
- `clientes`: `id`, `nome`, `email` e `cidade`.

Os registros de exemplo incluem produtos como Notebook, Mouse, Teclado, Monitor, Cadeira Gamer, Impressora, Headset, Webcam, HD Externo e Placa de Vídeo, nas categorias Eletrônicos, Periféricos, Móveis e Armazenamento.

## Método e ferramentas

- Python com `sqlite3` para conectar ao banco e `pandas` (`read_sql_query`) para exibir os resultados.
- Consultas SQL com filtros (`WHERE`), agregações (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`), agrupamentos (`GROUP BY`), ordenação (`ORDER BY`), `JOIN` entre `vendas` e `clientes`, `CASE` para classificar vendas em Alta, Média ou Baixa e subqueries.
- Análises incluídas: vendas acima de um valor, faturamento por categoria, clientes que mais compram, vendas por cidade, estatísticas de preço e vendas acima da média.

## Estrutura

```text
Analise_de_Vendas_SQL/
├── dados/
│   └── vendas.db
├── notebooks/
│   └── analise_vendas.ipynb
└── README.md
```

## Como executar

1. Clone o repositório.
2. Instale as dependências usadas no notebook: `pip install pandas jupyter`.
3. Abra `notebooks/analise_vendas.ipynb` no Jupyter e execute as células em ordem. A primeira célula cria/atualiza `dados/vendas.db` e insere os dados de exemplo.
