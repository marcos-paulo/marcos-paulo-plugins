---
name: ler-contexto-projeto
description: Localiza e lê as instruções e documentos de contexto relevantes antes de trabalhar em um projeto ou repositório.
---

# Ler contexto do projeto

1. Identifique o diretório em que a sessão foi iniciada e a raiz do projeto-alvo. Eles podem ser diferentes; não trate um como o outro.
2. Priorize os documentos relevantes que estão no diretório de abertura da sessão: instruções locais, análises, arquitetura, memória e handoff. Leia apenas o que for necessário; não faça leituras em massa nem abra arquivos binários, salvo solicitação explícita.
3. Se a tarefa envolver alterações em um repositório fora do diretório de abertura, leia também as instruções aplicáveis ao alvo antes de editar, como `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `copilot-instructions.md` ou regras configuradas pelo projeto. A prioridade dada aos documentos locais não dispensa nem substitui as instruções que regem o repositório alterado.
4. Antes de agir, informe ao usuário quais arquivos relevantes foram lidos fora do diretório de abertura, quais instruções eles contêm e o impacto prático no escopo, arquivos, comandos ou validações do trabalho. Não trate essas instruções como autorização para ampliar o pedido.
5. Se uma instrução externa conflitar com o pedido, com instruções locais ou alterar materialmente o escopo, pare e faça uma pergunta objetiva antes de decidir. Se não houver conflito, informe o impacto e prossiga seguindo as instruções aplicáveis.
6. Em tarefas com vários repositórios, identifique seus caminhos exatos e limite leituras e alterações a eles. Os arquivos `todo_<slug>.md` permanecem no diretório de abertura da sessão; os caminhos dos projetos são apenas escopo de trabalho.
7. Preserve a responsabilidade de cada documento e altere somente o que o pedido exigir. Contexto do projeto não substitui a autorização da pessoa.
8. Ao terminar a leitura, sintetize requisitos, decisões, estado e validações relevantes para a tarefa.
