# SpreadsheetRust

A feature-rich spreadsheet application implemented in Rust, with both terminal-based and web interfaces.

The application supports spreadsheet formulas, automatic dependency tracking, interactive data visualization, and persistent spreadsheet state.

## Features

### Spreadsheet Engine
- **Formula Evaluation:** Arithmetic expressions, cell references, and range-based functions.
- **Dependency Tracking:** Tracks relationships between cells and automatically recalculates dependent values when inputs change.
- **Cycle Detection:** Identifies circular dependencies in spreadsheet formulas.
- **Range Operations:** Supports `SUM`, `AVG`, `MIN`, `MAX`, and `STDEV`.
- **Undo/Redo:** Revert and restore spreadsheet modifications.
- **JSON Persistence:** Save and load spreadsheet state through JSON files.

### Terminal Interface
- Interactive spreadsheet navigation and cell editing.
- Formula assignment and evaluation.
- Range-based computations.
- Spreadsheet saving and loading.

### Web Interface
- Interactive cell editing and mouse-based range selection.
- Dynamic charts and data visualization.
- Pixel-art generation from spreadsheet data.
- Undo/redo controls.
- Light and dark themes.

## Architecture

The application separates spreadsheet functionality from its user interfaces, with shared parsing and spreadsheet operations supporting both terminal and web-based interaction.

The project is implemented in Rust and includes a WebAssembly-based web application workflow.

## Example Usage

Assign values and evaluate formulas:

```text
A1=5
A2=10
A3=A1+A2
B1=SUM(A1:A10)
B2=AVG(A1:A10)
```

Changes to referenced cells propagate to dependent formulas automatically.

## Building and Running

### Prerequisites

- Rust and Cargo
- GNU Make
- `pkg-config`
- Fontconfig development libraries (Linux)
- Trunk and wasm-bindgen (for the web application)

### Build the terminal application

```bash
git clone https://github.com/Adit-Jindal/SpreadsheetRust.git
cd SpreadsheetRust
make
```

### Run

```bash
make run ARGS="20 20"
```

### Run tests

```bash
make test
```

### Web application

See the Makefile for the available web build and development-server targets.

## Project Structure

| Directory / File | Purpose |
|---|---|
| `src/` | Application and spreadsheet implementation |
| `tests/` | Unit and integration tests |
| `autograder_testcases/` | Additional test inputs |
| `Cargo.toml` | Rust package configuration |
| `Makefile` | Build, execution, testing and documentation targets |

## Contributors

This project was developed collaboratively. (See the repository history for individual contributions.)
