# venv-execution

Zed agent skills that pin Python and Node execution and formatting to a
project's own `.venv`, keeping the host environment out of the loop.

## Enforced

### `python-venv-execution`

- Run Python as `.venv/bin/python`, never bare `python` or `python3`.
- Run Ruff via the venv interpreter: `.venv/bin/python -m ruff format .`,
  never a host-installed `ruff` on `PATH`.
- No installs or environment mutations; if Ruff is missing, report it.

### `node-venv-execution`

- Run Node via `.venv/bin/{node,npm,npx}`, never bare `node`, `npm`, or `npx`.
- Run Prettier via the venv `npx`: `.venv/bin/npx --no prettier --write .`,
  never a host-installed `prettier` on `PATH`.
- No installs or environment mutations; if Prettier is missing, report it.

## Install

Open the command palette (**Ctrl+Shift+P**, or **Cmd+Shift+P** on macOS), run
`agent: create skill from url`, and paste the URL for the skill you need:

- Python:
  ```
  https://raw.githubusercontent.com/scr255/venv-execution/main/skills/python-venv-execution/SKILL.md
  ```
- Node:
  ```
  https://raw.githubusercontent.com/scr255/venv-execution/main/skills/node-venv-execution/SKILL.md
  ```
