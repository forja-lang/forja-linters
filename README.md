# Forja — extensiones para editores

Repositorio paraguas con las extensiones oficiales del lenguaje **Forja (fa)** para cada editor, cada una en su propio submódulo:

| Editor | Submódulo | Repo |
|---|---|---|
| VS Code | `vscode/` | [forja-lang/forja-vscode](https://github.com/forja-lang/forja-vscode) |
| Neovim | `neovim/` | [forja-lang/forja-neovim](https://github.com/forja-lang/forja-neovim) |
| JetBrains | `jetbrains/` | [forja-lang/forja-jetbrains](https://github.com/forja-lang/forja-jetbrains) |
| Zed | `zed/` | [forja-lang/forja-zed](https://github.com/forja-lang/forja-zed) |
| Sublime Text | `sublime/` | [forja-lang/forja-sublime](https://github.com/forja-lang/forja-sublime) |
| Helix | `helix/` | [forja-lang/forja-helix](https://github.com/forja-lang/forja-helix) |

Todas comparten la paleta de código de la app Forja (fondo `#080607`):

- keyword `#ff8c69`
- type `#82b1ff`
- function `#ffd666`
- string `#a3e68f`
- number `#ffb74d`
- comment `#8e807a`
- operator/punctuation `#b0a09a`
- variable `#f5ede8`

Clonar con submódulos:

```bash
git clone --recurse-submodules https://github.com/forja-lang/forja-linters.git
```

Cada extensión expone ejecutar, compilar, aot y transmitir (según el editor), además de sintaxis/colores y LSP/DAP cuando el editor lo permite.

## Gramática compartida

Zed y Helix usan la gramática [tree-sitter-forja](https://github.com/forja-lang/tree-sitter-forja). VS Code usa TextMate y el resto tiene su propio lexer/sintaxis.
