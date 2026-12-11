# Alura — Databricks

Notebooks feitos durante o curso de Databricks da Alura: primeiros passos com notebooks, tabelas, `dbutils` e manipulação de arquivos no DBFS, e um projeto final com o dataset público Bike Sharing.

**Status:** projeto de estudo concluído, mantido como arquivo.

## Conteúdo

- `projeto-aula.ipynb` — exercícios das aulas: criação de tabela a partir de CSV, comandos `dbutils` (ajuda, sistema de arquivos) e manipulação de arquivos.
- `projeto_final.ipynb` — projeto final: explora `/databricks-datasets/bikeSharing/` com `dbutils`, Spark e células `%sql`.
- `data.csv` — pequeno CSV de exemplo (nomes, idade, peso, altura, IMC) usado em `projeto-aula.ipynb`.

## Como executar

Os notebooks usam `dbutils`, `display()` e o DBFS, então rodam apenas num workspace Databricks (por exemplo, a Community Edition):

1. Importe os `.ipynb` no workspace (Workspace → Import).
2. Para `projeto-aula.ipynb`, envie `data.csv` ao DBFS no caminho indicado na variável `file_location` do notebook.
3. Anexe um cluster e execute as células em ordem.

O projeto final usa apenas datasets que já vêm em `/databricks-datasets/`.
