<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Parse Source Code with Tree-sitter — Symbols, Imports & Comments in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-code/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-code/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-code/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-code?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/code/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-code</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker (Rust, a compiled binary) that brings
**source-code structure** — symbols, imports, comments, string literals, line
counts, and arbitrary [tree-sitter](https://tree-sitter.github.io/tree-sitter/)
queries — to DuckDB / SQL over Apache Arrow. DuckDB launches the worker and talks
to it over Arrow IPC; the functions appear under the catalog `code`, schema
`main`.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/code/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'code' AS code (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-code'
);

-- Detect a file's language from its extension.
SELECT code.main.language_of('src/main.rs');

-- Count the lines of code (excluding blank and comment lines) in a Rust
-- source string.
SELECT code.main.loc('fn a() {}
// note
fn b() {}
', 'rust');

-- Count the function definitions in a Python source string.
SELECT code.main.count_functions('def a(): pass
def b(): pass
', 'python');
```

## Documentation

- **[Orchard: Parse Source Code with Tree-sitter — Symbols, Imports & Comments](https://query.farm/products/orchard/connectors/code/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/code/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
