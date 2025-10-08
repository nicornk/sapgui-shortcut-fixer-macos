# SAP GUI Shortcut Fixer for macOS

Python CLI tool for macOS that monitors Downloads folder and automatically fixes malformed SAP GUI shortcut files (.sap) by removing incorrect `/M/` parameters from `GuiParm` connection strings.

## Setup

```bash
pip install -e ".[dev]"
pytest
```

## Architecture

- Uses macOS `launchd` with `WatchPaths` (event-driven, no daemon)
- Pure Python 3.10+ (no external dependencies)
- Service auto-installs with correct Python interpreter path
