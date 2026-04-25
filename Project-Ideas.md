# Project Ideas

## Project Idea 1: Rich VS Code Syntax Highlighting for Arx

### Abstract

The `vscode-arx` extension currently provides only basic support for the Arx
language and is not yet very useful for day-to-day development. This project
aims to turn it into a reliable and rich syntax-highlighting extension for Arx
source files using the `.x` file extension.

The extension should use the canonical Arx syntax manifest from the main Arx
repository, located at `src/arx/lexer/syntax.json`, as the source of truth for
generating the VS Code TextMate grammar. The generated highlighting should cover
keywords, contextual keywords, literals, comments, strings, docstrings, numeric
formats, identifiers, operators, annotations, imports, brackets, and other
structural language forms.

The syntax highlighting should be as expressive as possible while using
standard VS Code TextMate scopes. Where reasonable, the visual behavior should
feel similar to Python syntax highlighting, relying on the colors already
provided by common VS Code themes instead of defining custom colors directly.

The project should also add automation so that whenever
`src/arx/lexer/syntax.json` changes in the `arxlang/arx` repository, CI opens a
new pull request in `arxlang/vscode-arx` with the updated vendored syntax file
and regenerated TextMate grammar. This should follow a workflow similar to the
Makim LSP synchronization workflow.

### License

MIT License: https://github.com/arxlang/vscode-arx/blob/main/LICENSE

### Code of Conduct

https://github.com/arxlang/vscode-arx/blob/main/CODE_OF_CONDUCT.md

### Current State

- `vscode-arx` is currently a very basic VS Code extension.
- It provides limited syntax highlighting for Arx source files.
- Arx source files use the `.x` extension.
- The extension is not yet useful enough for regular Arx development.
- The main Arx repository now contains a richer canonical syntax manifest at:
  `src/arx/lexer/syntax.json`.
- The VS Code extension should consume that manifest instead of duplicating or
  manually maintaining syntax definitions.
- There is no automated synchronization from `arxlang/arx` to
  `arxlang/vscode-arx` when the syntax manifest changes.

### Tasks

- Create or update a GitHub issue to improve TextMate grammar generation from
  `src/arx/lexer/syntax.json`.
- Create or update a GitHub issue to support `.x` as the Arx source file
  extension in VS Code.
- Create or update a GitHub issue to improve highlighting coverage for:
  - reserved keywords,
  - contextual keywords,
  - literals,
  - comments,
  - strings,
  - docstrings,
  - integers,
  - floats,
  - identifiers,
  - function declarations,
  - class declarations,
  - variable declarations,
  - constant declarations,
  - imports,
  - annotations,
  - operators,
  - brackets,
  - punctuation,
  - template-related syntax.
- Create or update a GitHub issue to map Arx syntax categories to standard VS
  Code/TextMate scopes that work well with existing themes.
- Create or update a GitHub issue to make Arx highlighting visually similar to
  Python highlighting where appropriate.
- Create or update a GitHub issue to add fixture-based grammar tests using
  sample `.x` files.
- Create or update a GitHub issue to ensure generated grammar files are
  deterministic and checked in CI.
- Create or update a GitHub issue to add a CI check that fails when the vendored
  syntax manifest and generated grammar are out of sync.
- Create or update a GitHub issue in `arxlang/arx` to watch changes to
  `src/arx/lexer/syntax.json`.
- Create or update a GitHub issue in `arxlang/arx` to automatically open a pull
  request in `arxlang/vscode-arx` when the syntax manifest changes.
- Create or update a GitHub issue to document:
  - the `.x` file extension,
  - the syntax manifest synchronization workflow,
  - local grammar generation,
  - grammar validation,
  - the scope-mapping strategy.

### Expected Outcomes

- Arx `.x` files have rich and useful syntax highlighting in VS Code.
- The VS Code extension uses the Arx syntax manifest as its source of truth.
- The generated TextMate grammar covers the current Arx lexical syntax as
  completely as possible.
- Highlighting works well with common VS Code themes without requiring custom
  color definitions.
- Arx syntax colors feel familiar to users of Python syntax highlighting where
  the language constructs are similar.
- The grammar generator is deterministic and easy to run locally.
- CI detects stale generated grammar files.
- Changes to `src/arx/lexer/syntax.json` in `arxlang/arx` automatically produce
  a pull request in `arxlang/vscode-arx`.
- The extension becomes useful for contributors working on Arx, IRx, ASTx, and
  related projects.

### Details

- Prerequisites:
  - Basic knowledge of VS Code extensions.
  - Basic knowledge of TextMate grammars.
  - Familiarity with JSON and JSON-based language manifests.
  - Familiarity with JavaScript or Node.js scripting.
  - Familiarity with GitHub Actions.
  - Basic understanding of lexical analysis and syntax highlighting.
  - Ability to read and understand Arx syntax examples.
  - Attention to detail when mapping language constructs to editor scopes.
  - Interest in developer tooling and editor integration.
- Duration: 350 hours
- Size: Large
- Complexity: Medium
- Potential Mentor(s): Yuvi Mittal, Ivan Ogasawara

### References

- https://github.com/arxlang/vscode-arx
- https://github.com/arxlang/arx
- https://github.com/arxlang/arx/blob/main/src/arx/lexer/syntax.json
- https://github.com/makim-org/makim/blob/main/.github/workflows/lsp.yaml
- https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide
- https://macromates.com/manual/en/language_grammars
- https://code.visualstudio.com/api/language-extensions/language-configuration-guide