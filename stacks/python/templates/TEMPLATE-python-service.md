<!--
Use for: Recording a specific Python service's setup and gates in its own AGENTS.md or docs/.
Delete all HTML hint comments before committing.
-->

# <Service Name> (Python)

## Setup

```bash
uv venv --python 3.12
uv pip install -e ".[server,dev]"
```

## Dev server

```bash
uv run uvicorn <package>.app:app --host 127.0.0.1 --port <port>
```

## Gates

```bash
uv run pytest
git diff --check
```
