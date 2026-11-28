---
name: salvar-memoria
description: >-
  Salva uma memória curta e útil em memoria_sessao.md, no diretório em que a sessão foi iniciada.
  A skill ler-contexto-projeto lê esse arquivo no começo do trabalho.
  Use quando o usuário pedir para lembrar, registrar ou guardar algo do trabalho atual.
argument-hint: "[o que lembrar]"
---

# Salvar memória

A memória fica em `memoria_sessao.md`, no diretório em que a sessão foi iniciada.
É um arquivo só por diretório. Qualquer ferramenta consegue ler: Claude Code, Copilot e outras.

## O que salvar

- Decisão tomada e o motivo.
- Estado atual do trabalho e o próximo passo.
- Preferência do usuário que vale para as próximas sessões.
- Armadilha: algo que deu errado ou confunde, e como evitar.
- Onde fica uma coisa importante que não é óbvia.

## O que não salvar

- Senha, token, chave, e-mail ou qualquer dado pessoal.
- Algo que o código ou o git já mostram.
- Histórico bruto da conversa.
- Conteúdo temporário que só vale para esta sessão.

## Passos

1. Defina o que salvar.
   - O usuário disse o que salvar? Use o que ele disse.
   - Não disse? Proponha 1 a 5 itens a partir desta sessão.
   - Não invente nada. Se faltar informação, pergunte.
2. Leia o `memoria_sessao.md` atual, se existir.
3. Atualize o arquivo em vez de só acrescentar.
   - Junte itens repetidos.
   - Remova o que ficou desatualizado.
   - Mantenha o arquivo com no máximo 40 linhas.
4. Se você mesmo propôs os itens, mostre o texto e pergunte antes de gravar.
   - Se o usuário já disse o que salvar, grave direto e mostre o resultado.
5. Grave só o `memoria_sessao.md`. Não altere outros arquivos.
6. Avise o usuário se o diretório é um repositório git.
   - O arquivo pode ir para o commit sem querer.
   - Sugira colocá-lo no `.gitignore`.
   - Só altere o `.gitignore` se o usuário pedir.
7. Informe o caminho do arquivo e o que mudou.

## Formato do arquivo

```markdown
# Memória — <nome do diretório>

- **Diretório:** <caminho do diretório de abertura>
- **Atualizada em:** YYYY-MM-DD

## Estado atual
- <uma frase curta por item>

## Decisões
- <decisão> — <motivo> (YYYY-MM-DD)

## Preferências
- <preferência>

## Armadilhas
- <problema> — <como evitar>
```

- Uma ideia por linha.
- Frase curta e na voz ativa.
- Seção sem itens: apague a seção.
- Use a data local atual. Não invente data.
