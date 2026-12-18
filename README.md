# My First MCP Server

A simple Python MCP server built with FastMCP. It provides tools to roll six-sided dice and add numbers.

## Tools

- `roll_dice`: Rolls one or more six-sided dice and returns the results.
- `add_numbers`: Adds two numbers and returns their sum.

## Requirements

- Python 3.11 or later
- [uv](https://docs.astral.sh/uv/)

## Run locally

Install the project dependencies and start the server:

```bash
uv sync
uv run python main.py
```

The server runs using FastMCP's default transport. Configure your MCP client to launch `main.py` from this project directory.
