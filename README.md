<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Scholarly Search across OpenAlex, arXiv & Crossref in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-scholar/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-scholar/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-scholar/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-scholar?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/scholar/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-scholar</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that searches
**scholarly literature** from DuckDB/SQL across multiple **free, ToS-clean**
providers behind one pluggable surface. Every provider is normalized into a
single unified schema, so a query never has to know which API produced a row.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/scholar/">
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

ATTACH 'scholar' AS scholar (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-scholar@v0.5.0 vgi-scholar-worker'
);

-- List each provider with its keyless and default flags, alphabetically.
SELECT provider, requires_key, "default"
FROM scholar.main.scholar_providers
ORDER BY provider;

-- Find the default provider used when scholar_search omits provider.
SELECT provider FROM scholar.main.scholar_providers WHERE "default";

-- Fetch the top 5 OpenAlex (default provider) results for a topic.
SELECT title, authors, year
FROM scholar.main.scholar_search(
  'retrieval augmented generation',
  count := 5
);
```

## Documentation

- **[Orchard: Scholarly Search across OpenAlex, arXiv & Crossref](https://query.farm/products/orchard/connectors/scholar/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/scholar/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
