# marcos-paulo-plugins

Marketplace de plugins genéricos para agentes de código.
Funciona com Claude Code e GitHub Copilot CLI.
Não inclua conteúdo privado ou específico de projeto.

Projeto independente. Não é afiliado nem endossado por Anthropic, GitHub ou Microsoft.
Os nomes das ferramentas aparecem só para dizer com o que o projeto é compatível.

## Plugins

| Plugin | Descrição |
| ------ | --------- |
| [`project-workflow`](plugins/project-workflow) | Contexto de projeto, resumos de trabalho e TODOs centralizados. |

## Uso

Claude Code:

```bash
claude plugin marketplace add <caminho-ou-repositorio>
claude plugin install project-workflow@marcos-paulo-plugins
```

GitHub Copilot CLI:

```bash
copilot plugin marketplace add <caminho-ou-repositorio>
copilot plugin install project-workflow@marcos-paulo-plugins
```

Para testar sem instalar:

```bash
claude --plugin-dir <caminho>/plugins/project-workflow
copilot --plugin-dir <caminho>/plugins/project-workflow
```

## Novo plugin

1. Crie `plugins/<nome>/.claude-plugin/plugin.json`.
2. Crie `skills/` e `agents/` dentro do plugin, conforme precisar.
3. Registre o plugin em `.claude-plugin/marketplace.json`.
4. Não crie `plugin.json` na raiz do plugin. Veja o README do plugin.

## Licença

MIT. Veja o arquivo `LICENSE`.
