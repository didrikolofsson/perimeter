# Perimeter

A CLI tool for scanning JavaScript and TypeScript projects to extract code signatures — currently focused on detecting Express.js HTTP routes.

## Overview

Perimeter walks a Node.js project tree, filters source files, skips Jest test files, and scans for route definitions. For each match it extracts the full multi-line function span using parenthesis-depth matching and logs the result with file path and line range.

Planned signature types beyond Express routes: `HttpFetch`, `DatabaseAccess`.

## Installation

```bash
go build -o perimeter ./cmd/perimeter
```

## Usage

```bash
perimeter --path /path/to/project
```

### Options

| Flag | Default | Description |
|------|---------|-------------|
| `--path` | `.` | Path to the project root directory |

The target directory must contain a `package.json` file.

## How It Works

1. Validate that the path is a directory containing `package.json`
2. Recursively scan all files under the project root
3. Filter to source files: `.js`, `.jsx`, `.ts`, `.tsx`
4. Skip Jest test files (files containing `it(` or `describe(`)
5. Scan each source file for Express route patterns (`.get(`, `.post(`, `.put(`, `.delete(`)
6. Expand each match to its full span using parenthesis-depth matching
7. Log results with file path, start line, end line, and full code content

## Requirements

- Go 1.21 or later
- Target project must contain a `package.json` in the root directory

## Project Structure

```
perimeter/
├── cmd/perimeter/    # Entry point
├── internal/
│   ├── agents/       # Planned: agentic analysis
│   ├── cli/          # Flag parsing
│   ├── helpers/      # Utility functions
│   ├── index/        # File scanning and signature extraction
│   ├── llm/          # Planned: LLM integration
│   ├── logx/         # Structured logging setup
│   ├── reporter/     # Planned: report generation
│   └── types/        # Type definitions and signature constants
└── go.mod
```

## Development

```bash
# Run tests
go test ./...

# Build
go build ./cmd/perimeter
```

## License

[Add your license here]
