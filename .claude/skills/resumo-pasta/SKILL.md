---
name: resumo-pasta
description: Lista os arquivos da pasta do projeto e resume cada um em uma linha. Use quando o usuário pedir um resumo, panorama ou visão geral dos arquivos da pasta, ou digitar /resumo-pasta.
---

# Resumo da pasta

1. Liste os arquivos da pasta do projeto, incluindo subpastas, com a ferramenta Glob (padrão `**/*`).
   - Ignore a pasta `.claude/` e pastas como `node_modules/` e `.git/`, se existirem.
2. Leia cada arquivo. Em arquivos grandes, basta o começo.
3. Responda em português, com uma linha por arquivo, neste formato:

   - `caminho/do/arquivo` — o que ele é ou contém, em uma frase curta.

4. Não altere nenhum arquivo. A skill só lê a pasta.
5. Se a pasta estiver vazia, diga isso em uma linha.
