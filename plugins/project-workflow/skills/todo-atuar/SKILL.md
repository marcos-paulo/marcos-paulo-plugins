---
name: todo-atuar
description: Executa somente a pendência identificada no TODO central, respeitando o escopo do repositório registrado.
argument-hint: "<ID> [--projeto <slug>]"
---

# Atuar em pendência

1. Exija um ID de pendência. Se não for informado, liste itens abertos de `todo_sessao.md` ou do TODO central do projeto indicado e peça à pessoa que selecione um.
2. Leia o registro completo no arquivo `todo_<slug>.md` do diretório em que a sessão foi iniciada, incluindo `Grupo`, `Escopo`, contexto e próximo passo. Para uma tarefa de grupo, leia somente as cópias centrais vinculadas.
3. Antes de implementar, leia as instruções do projeto e os documentos necessários de cada repositório alvo. Se a regra de negócio, o caminho ou a relação entre as entradas do grupo for ambígua, pare e pergunte.
4. A autorização cobre somente o ID escolhido e o escopo documentado ou confirmado. Não amplie para itens relacionados.
5. Marque como `em andamento` e execute apenas o trabalho autorizado. Não faça commit, push, merge, publicação ou deploy sem pedido explícito.
6. Ao terminar, informe o que foi feito, os arquivos alterados, as validações executadas e o que restou. Pergunte se deve concluir, manter em andamento ou voltar para `pendente`; não conclua automaticamente.
7. Atualize os TODOs centrais vinculados somente após a escolha da pessoa, mantendo o mesmo `Grupo` nas cópias. Não grave TODO nos repositórios de código.
