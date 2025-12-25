# claude-code-try-lsp

LSP is the Language Server Protocol, which makes code search smarter. Currently it only works with version 2.0.67. I hope it will be fixed soon. I run it on Ubuntu Linux.

```bash
npm install -g typescript-language-server typescript intelephense
echo 'export ENABLE_LSP_TOOL=1' >> ~/.bashrc
npx @anthropic-ai/claude-code@2.0.67
/plugin install typescript-lsp@claude-plugins-official
/plugin install php-lsp@claude-plugins-official
/exit
npx @anthropic-ai/claude-code@2.0.67
```

Result is like on:

```bash
> lsp search in hello.js 

● LSP(operation: "documentSymbol", file: "hello.js")
  ⎿  Found 2 symbols (ctrl+o to expand)

● Found 2 symbols in hello.js:

  | Symbol  | Type     | Line |
  |---------|----------|------|
  | greet   | Function | 1    |
  | message | Constant | 5    |
```
