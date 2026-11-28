# Changelog

Usa versionamento semântico: `MAJOR.MINOR.PATCH`.

- Correção de texto: sobe o `PATCH`.
- Skill ou recurso novo: sobe o `MINOR`.
- Mudança que quebra o uso: sobe o `MAJOR`.

Ao subir a versão, altere os dois arquivos:

1. `plugins/project-workflow/.claude-plugin/plugin.json`
2. `.claude-plugin/marketplace.json`

## 1.1.0 — 2026-11-28

### Adicionado
- Skill `salvar-memoria`: grava `memoria_sessao.md` no diretório em que a sessão foi iniciada.
- A skill `ler-contexto-projeto` lê `memoria_sessao.md` antes dos outros documentos.
- A skill `ler-contexto-projeto` acha a raiz do repositório git a partir de um subdiretório.
- Agente `todo-manager` e plugin compatíveis com Claude Code e GitHub Copilot CLI.
- Licença MIT e autor.

### Alterado
- O arquivo de pendências do diretório da sessão passou a se chamar `todo_sessao.md`.

## 1.0.0 — 2026-11-28

- Primeira versão: skills de TODO, resumo de trabalho e leitura de contexto.
