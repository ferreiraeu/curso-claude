# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Regras

- Sempre responda em português.
- Antes de editar qualquer arquivo, explique em uma frase o que vai fazer.
- Páginas HTML usam a fonte Arial, fundo branco e títulos em vermelho.
## Projeto

Pasta de prática de um curso de Claude Code. Não é um repositório git e não tem build, lint, testes nem dependências.

- `frutas.txt`: lista de frutas, uma por linha, em UTF-8.
- `index.html`: página estática, com CSS no próprio arquivo, que mostra essa lista.

A lista está copiada dentro do `index.html` e a página não lê o `frutas.txt`, porque o navegador bloqueia ler um arquivo local quando a página é aberta por `file://`. Sempre que mudar o `frutas.txt`, atualize também os itens `<li>` do `index.html`.

Para abrir a página no navegador padrão:

```powershell
Start-Process "C:\Dev\curso-claude\index.html"
```
