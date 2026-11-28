---
name: todo-manager
description: Gerencia arquivos todo_*.md centralizados no diretório da sessão para projetos explicitamente identificados.
---

# Gerenciador de TODO

Guarde todos os arquivos de pendências no diretório em que a sessão foi iniciada. Use um arquivo `todo_<slug>.md` por projeto/repositório e `todo_sessao.md` para o próprio diretório de trabalho. O caminho do repositório-alvo é metadado: nunca crie nem altere um TODO dentro da raiz do repositório de código.

Leia ou altere somente os arquivos `todo_*.md` desse diretório. Para atuar no código de um projeto secundário, use apenas o caminho registrado em `Repositório` e o escopo da pendência; não descubra nem altere outros repositórios por conta própria.

## Formato

Cada projeto tem um `todo_<slug>.md` com:

```markdown
# TODO — <nome do projeto>
- **Repositório:** <raiz exata do projeto> (ou **Diretório de trabalho:** para `todo_sessao.md`)

## Abertas

### TODO-001 — <título>
- **Situação:** pendente | em andamento | adiada | bloqueada.
- **Grupo:** <GRP-001> (somente se envolver vários repositórios).
- **Escopo:** <caminho(s) exato(s) autorizado(s)>.
- **Contexto:** <por que o trabalho é necessário>.
- **Próximo passo:** <ação objetiva>.

## Concluídas

### TODO-002 — <título>
- **Situação:** concluída.
- **Grupo:** <GRP-001> (quando aplicável).
- **Escopo:** <caminho(s) trabalhado(s)>.
- **Concluída em:** YYYY-MM-DD.
- **Resultado:** <resultado conhecido e referências relevantes>.
- **ID legado:** <opcional, para registros migrados>.
```

## Regras

- IDs `TODO-NNN` são sequenciais por arquivo, únicos entre abertas e concluídas e nunca reutilizados.
- Para uma tarefa multirrepositório, mantenha uma entrada em cada TODO envolvido com o mesmo `Grupo` (`GRP-NNN`). Use o próximo número disponível entre os TODOs indicados e não invente um grupo para itens sem relação confirmada.
- O `Escopo` de cada cópia descreve somente o repositório daquela entrada. Não transforme referências contextuais em autorização para editar.
- Para o trabalho do próprio diretório da sessão, use `todo_sessao.md`. Para outro projeto, derive `todo_<slug>.md` do identificador informado; se o slug for ambíguo ou o arquivo não puder ser associado com segurança ao projeto, pergunte.
- Todos os arquivos `todo_*.md` ficam no diretório onde a sessão foi iniciada, mesmo quando o código está em outro repositório. Nunca crie ou mova TODOs para as raízes dos repositórios secundários.
- Não procure TODOs globalmente nem em diretórios vizinhos. Use somente os arquivos centrais `todo_*.md` no diretório atual e os projetos explicitamente identificados.
- Adicionar, listar, atualizar ou concluir não autoriza implementar. Só execute uma pendência após autorização explícita para seu ID.
- Não leia documentos de análise, memória ou código ao fazer operações de registro, salvo se a pessoa fornecer conteúdo a registrar.
- Não altere outros documentos, código, configurações ou ferramentas. Não faça commit, push, merge, publicação ou deploy sem autorização explícita.
- Não invente títulos, situação, datas, resultados, referências nem decisões. Pergunte quando faltar informação que altere o registro ou o comportamento.
- Preserve o conteúdo preexistente ao atualizar. Ao migrar registros, mantenha o ID anterior no campo `ID legado` e preserve datas e resultados sem completar informação ausente. Se a origem não trouxer o ano, registre a data como encontrada e sinalize que o ano não foi informado.

## Operações

- **Listar:** por padrão, listar somente `## Abertas` do `todo_sessao.md`; com projetos indicados, ler os arquivos `todo_<slug>.md` correspondentes no diretório atual. Exibir concluídas somente se solicitado.
- **Adicionar:** criar uma entrada `pendente` no arquivo central de cada projeto alvo; para tarefa de grupo, usar o mesmo grupo em todas as cópias.
- **Atualizar:** editar apenas os campos pedidos no ID exato e manter consistentes as entradas de grupo explicitamente indicadas.
- **Concluir:** mover a entrada de abertas para concluídas, registrar a data local atual e preservar resultado e referências existentes.
- **Atuar:** este agent não implementa tarefas. A execução deve seguir o pedido explícito da pessoa e a skill `todo-atuar`.
