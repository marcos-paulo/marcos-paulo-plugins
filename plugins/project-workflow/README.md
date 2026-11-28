# Project Workflow plugin

Plugin para resumir trabalho, ler contexto e gerenciar pendências de projetos.

## TODO centralizado

Todos os arquivos de pendências ficam no diretório em que a sessão foi iniciada. Use um arquivo `todo_<slug>.md` para cada repositório/projeto e `todo_sessao.md` para o próprio diretório de trabalho. O cabeçalho de cada arquivo identifica o caminho do projeto; tarefas com vários repositórios são espelhadas nos arquivos centrais correspondentes com o mesmo ID de grupo.

O caminho de um projeto secundário define onde o trabalho de código pode ocorrer, não onde o TODO é gravado.

## Instalação

```bash
copilot plugin install <caminho>/plugins/project-workflow
```

Após instalar, as skills aparecem com o namespace do plugin, por exemplo `/project-workflow:todo-listar`. Para desativar ou reativar:

```bash
copilot plugin disable project-workflow
copilot plugin enable project-workflow
```

## Memória da sessão

- A skill `salvar-memoria` grava `memoria_sessao.md` no diretório em que a sessão foi iniciada.
- A skill `ler-contexto-projeto` lê esse arquivo antes dos outros documentos.
- O arquivo é texto simples. Qualquer ferramenta lê.
- Ele guarda decisões, estado, preferências e armadilhas. Não guarda senha nem dado pessoal.
- Se o diretório for um repositório git, considere pôr `memoria_sessao.md` no `.gitignore`.

## Compatibilidade

Uma estrutura só serve às duas ferramentas:

```
.claude-plugin/plugin.json   manifesto (Claude Code e Copilot CLI leem)
skills/<nome>/SKILL.md       skills
agents/todo-manager.md       agente
```

| Ferramenta | Testado | Como instalar |
| ---------- | ------- | ------------- |
| GitHub Copilot CLI | sim | `copilot plugin marketplace add <caminho>` e `copilot plugin install project-workflow@marcos-paulo-plugins` |
| Claude Code | sim | `claude plugin marketplace add <caminho>` e `claude plugin install project-workflow@marcos-paulo-plugins` |
| Outras (Codex, Gemini CLI, Cursor) | não | copie as pastas de `skills/` para o diretório de skills da ferramenta |

- O agente não tem o campo `tools`. Assim ele funciona nas duas ferramentas.
- Não crie `plugin.json` na raiz do plugin. O Copilot passaria a ler o formato novo (Agent Plugins) e deixaria de achar `agents/`.

## Licença

MIT. Veja o arquivo `LICENSE`.
