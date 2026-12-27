# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.7.0] - 2026-12-27

Supports features for Koja 0.22.

### Added

- Syntax highlighting, auto-indent, and folding for the `def` keyword, which declares a function in Koja 0.22.
- Auto-indent after a line that ends with `->`. This covers a block closure, a `rescue` handler that is a block, and a `match` arm.

### Changed

- A name after `fn` no longer highlights as a function name. In Koja 0.22 `fn` makes a closure, so the name in `fn issue ->` is a parameter.

### Fixed

- A keyword before `(` highlights as a keyword and not as a function call, as in `fn (a: Int, b: Int) ->`, `not (a and b)`, and `return (a, b)`.
- A block that opens and closes on one line, such as `fn x -> x + 1 end`, no longer indents the next line.

## [0.6.2] - 2026-12-16

### Fixed

- Names that end in `?` (`enabled?`, `pretty?: true`) highlight as one identifier.
- The ternary `:` highlights as an operator, the same as the `?`. Both use the scope `keyword.operator.ternary.koja`.

## [0.6.1] - 2026-11-29

### Fixed

- Enum variants and type names with underscores (`HTTP1_1Required`, `ErrorCode.HTTP1_1Required`) highlight as types.
- ALL_CAPS package and owner qualifiers (`HTTP.Version`, `IO.Error`, `HPACK.Encoder`) highlight as namespaces.
- ALL_CAPS type declarations (`struct URI`, `enum ISO8601`), struct literals (`URI{}`), enum variants (`HTTP1_0`, `HTTP1_1`, `HTTP2`), and qualified variants (`Version.HTTP1_1`) highlight as types. Declared and bare constants (`const Duration.ZERO`, `MAX_SIZE`) stay constants.

## [0.6.0] - 2026-10-10

Supports features for Koja 0.20.

### Added

- A `Run test` code lens above each `test` block, from `koja-lsp` 0.20. The lens runs the `koja.runTest` command, which saves the file and runs that one test through the Testing view.
- Running one or more tests from the Testing view passes `--only <file>:<line>` for each one instead of running the whole project and filtering the results.
- Quick fixes. A diagnostic that carries a compiler fix offers it in the lightbulb menu.

## [0.5.0] - 2026-09-21

Supports features for Koja 0.19.

### Added

- Syntax highlighting, auto-indent, and folding for `test "description"` blocks, and highlighting for the `assert` statement.
- Syntax highlighting for function and constant aliases (`alias JSON.decode`). The package head is a namespace, not a type.
- A Testing view. `test` blocks under a project's `src/` and `test/` appear in the tree, a run executes `koja test --reporter json` for the project, and each result shows inline. A failed `assert` shows a diff of both sides at the assertion line.
- `Koja: Test Project` command, which runs `koja test` for the current project in the shared terminal.
- The extension activates when the workspace contains a `koja.toml`, so tests appear before a `.koja` file is opened.

### Changed

- README lists the language-server features that `koja-lsp` 0.19 answers, which now include signature help, find references, rename, document highlight, inlay hints, workspace symbols, and folding.

### Removed

- Syntax highlighting and auto-indent for `unless`, removed from the language in Koja 0.19. Write `if not cond` instead.

## [0.4.0] - 2026-08-25

### Added

- Syntax highlighting for named function references (`&name/arity`).

### Changed

- Run and build commands select the nearest Koja project without changing the shared terminal working directory.

## [0.3.0] - 2026-08-09

### Added

- Syntax highlighting, indentation, and folding for `builtin` declarations.

## [0.2.0] - 2026-08-03

### Added

- Syntax highlighting for the error channel: the `try`, `fail`, and `rescue` keywords and the `!` separator in `-> T ! E` signatures.

### Fixed

- Nested `priv` declarations now fold correctly.

## [0.1.1] - 2026-07-10

### Fixed

- Format on save works reliably now that formatting goes through the language server only, instead of two competing formatters.
- The extension declares itself the default formatter for Koja files, so a globally configured `editor.defaultFormatter` no longer disables formatting.

## [0.1.0] - 2026-06-27

Initial release.

[0.7.0]: https://github.com/koja-lang/vscode-koja/compare/v0.6.2...v0.7.0
[0.6.2]: https://github.com/koja-lang/vscode-koja/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/koja-lang/vscode-koja/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/koja-lang/vscode-koja/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/koja-lang/vscode-koja/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/koja-lang/vscode-koja/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/koja-lang/vscode-koja/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/koja-lang/vscode-koja/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/koja-lang/vscode-koja/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/koja-lang/vscode-koja/releases/tag/v0.1.0
