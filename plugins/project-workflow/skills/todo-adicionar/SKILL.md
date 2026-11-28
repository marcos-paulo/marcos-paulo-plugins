---
name: todo-adicionar
description: Adiciona uma pendência ao TODO central do diretório da sessão, usando um arquivo por projeto ou repositório.
argument-hint: "<descrição> [projeto(s) e caminho(s) exatos]"
---

# Adicionar pendência

1. Exija uma descrição. Sem `--repos`, use `todo_sessao.md` no diretório em que a sessão foi iniciada.
2. Para projetos secundários, exija os caminhos exatos dos repositórios. Crie/atualize `todo_<slug>.md` correspondente no diretório atual da sessão; nunca grave TODOs na raiz do código. Não escolha repositórios pela semelhança dos nomes.
3. Para vários repositórios, crie uma entrada em cada arquivo central envolvido e use o mesmo `Grupo` em todas.
4. Antes de escrever, leia somente os TODOs centrais alvo para determinar o próximo ID sequencial `TODO-NNN` em cada arquivo e o próximo grupo disponível entre os arquivos envolvidos.
5. Use o formato documentado pelo agent `todo-manager`: situação inicial `pendente`, caminho do repositório no cabeçalho, escopo por entrada, contexto e próximo passo.
6. Não inicie a implementação nem altere arquivos fora dos TODOs. Se o destino ou o escopo estiver ambíguo, pergunte antes de registrar.
7. Informe os caminhos centrais e IDs criados.
