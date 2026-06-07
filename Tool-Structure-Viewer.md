# Tool: Structure Viewer

The **CDDA Structure Viewer** is a terminal CLI tool that renders faction base
modular expansion layouts in ASCII, using the game's own source data.

## Location

```
tools/cdda_structure_viewer/
```

## Source Snapshot

The tool reads data from:

```
references/source/Cataclysm-DDA/
```

It **never modifies** any files under this path.

## Usage

```bash
# List all expansions
python3 tools/cdda_structure_viewer/cli.py list

# Render with source-backed symbols and legend
python3 tools/cdda_structure_viewer/cli.py render modular_farm/version_2 --trim --no-color --legend

# Inspect metadata
python3 tools/cdda_structure_viewer/cli.py inspect modular_canteen/version_1

# Show source provenance
python3 tools/cdda_structure_viewer/cli.py sources modular_farm/version_2
```

## What It Does

- Discovers all 13 modular expansion variants from the CDDA mapgen JSON data.
- Composites all update_mapgen layers onto a 24×24 grid to produce the final
  building layout.
- Resolves terrain and furniture IDs to their **actual CDDA ASCII display
  symbols** (loaded at runtime from the source JSON definitions).
- Outputs with optional ANSI colors and a full legend with source citations.

## Current Limitations

- Walls render as `|` (no context-sensitive line-drawing junctions).
- Parameterised material palettes use the first variant from the distribution.
- Construction stages are not simulated; the fully-built final state is shown.
- No external dependencies required (Python 3.7+ standard library only).

See [tools/cdda_structure_viewer/README.md](../tools/cdda_structure_viewer/README.md)
for full documentation.
