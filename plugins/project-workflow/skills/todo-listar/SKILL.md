---
name: todo-listar
description: Lista pendências nos arquivos TODO centrais do diretório em que a sessão foi iniciada.
argument-hint: "[projeto(s)] [concluídas]"
---

# Listar pendências

1. Sem `--projetos`, leia apenas `todo_sessao.md` no diretório em que a sessão foi iniciada. Não percorra diretórios vizinhos, a home ou repositórios para descobrir TODOs.
2. Para consultar projetos secundários, exija seus slugs ou caminhos exatos e leia os correspondentes `todo_<slug>.md` no diretório atual da sessão. Liste os resultados separadamente por arquivo, com IDs, títulos, situações, grupos e escopos.
3. Por padrão, liste apenas itens de `## Abertas`. Inclua `## Concluídas` somente quando for pedido.
4. Não altere arquivos nem inicie trabalho. Se o TODO central solicitado não existir, informe isso sem criar um arquivo.
