---
name: todo-concluir
description: Marca como concluída uma pendência em um TODO central, preservando seu histórico e vínculos de grupo.
argument-hint: "<ID> [--projeto <slug>]"
---

# Concluir pendência

1. Exija o ID. Se estiver ausente, liste as pendências abertas em `todo_sessao.md` ou no arquivo do projeto indicado e peça à pessoa que selecione uma.
2. Localize o registro pelo ID exato no TODO central do diretório em que a sessão foi iniciada. Para uma tarefa de grupo, confirme as cópias centrais vinculadas e atualize somente os TODOs desse grupo.
3. Mova o item de `## Abertas` para `## Concluídas`, preservando ID, escopo, grupo, contexto e resultado conhecido. Use a data local atual no formato `YYYY-MM-DD`; não invente commit ou resultado.
4. Não altere o código nem conclua tarefas relacionadas. Se o item estiver ausente ou ambíguo, pergunte antes de editar.
5. Informe os arquivos centrais e IDs concluídos.
