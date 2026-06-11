# Source Map

The locked reference source is stored at `references/source/Cataclysm-DDA/`.

Files under `references/source/**` are read-only evidence for wiki work. Future pages should cite source files by path, function, type, or data identifier, and should link to relevant reference files where practical.

Generated wiki pages should summarize behavior and cite the source location. Do not duplicate large source code blocks in wiki pages.

Use citation formats from `AGENTS.md`:

- `[source: references/source/Cataclysm-DDA/path/to/file.cpp]`
- `[source: references/source/Cataclysm-DDA/path/to/file.cpp::SymbolName]`
- `[source: references/source/Cataclysm-DDA/path/to/file.cpp#L10-L45]`

## Classification

| Category | Source Path | Role | Related Wiki Page |
|---|---|---|---|
| Application Logic (C++) | `references/source/Cataclysm-DDA/src/` | Core application logic, systems, and entry point. | [Architecture Overview](Herbert-Architecture-Overview) |
| JSON Data & Configuration | `references/source/Cataclysm-DDA/data/` | Defines in-game entities, items, monsters, and configs. | [Reference Data Models](Herbert-Reference-Data-Models) |
| Unit Tests | `references/source/Cataclysm-DDA/tests/` | Test suites for validating core behavior. | [Architecture Data Flow](Herbert-Architecture-Data-Flow) |
| Development Tools | `references/source/Cataclysm-DDA/tools/` | Scripts for repository maintenance and formatting. | [Guides Troubleshooting](Herbert-Troubleshooting) |
| Translations | `references/source/Cataclysm-DDA/lang/` | Translation files and related tools. | [Components](Herbert-Components) |
| Assets / Graphics | `references/source/Cataclysm-DDA/gfx/` | Tilesets and related graphic assets. | [Components](Herbert-Components) |
