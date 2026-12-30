---
name: node-venv-execution
description: Enforces using the project's local virtual environment (.venv/bin/node) for Node execution and Prettier formatting, and forbids global node/npm/npx/prettier calls and environment mutations.
license: MIT
---

# Node Venv Execution

Ensure all Node execution and formatting strictly use the project's existing virtual environment. Global `node`, `npm`, `npx`, and `prettier` calls are blocked by policy.

## Rules

1. **Runtime Path:** Always use `.venv/bin/node`, `.venv/bin/npm`, or `.venv/bin/npx --no --`. Never use bare `node`, `npm`, or `npx`.
2. **Prettier From the Venv:** Always run Prettier via `.venv/bin/npx --no -- prettier` (the `--` prevents npm 11+ from intercepting flags like `--version`, `--check`, and `--write`). Never use a host-installed Prettier or bare `prettier` on `PATH`, even if one is available. Run the formatter after every code change.
3. **No Environment Mutations:** Never run package installations (`npm install`, `npm ci`, or `npx` without `--no`) or modify the environment. Assume dependencies, including Prettier, are already satisfied. If Prettier is missing from the venv, report it instead of installing it.

### Forbidden ❌
```bash
node main.js
npm test
npx prettier --write .
prettier --write .
prettier --check .
.venv/bin/npx --no prettier --write .
.venv/bin/npx --no prettier --check .
```

### Allowed ✅
```bash
.venv/bin/node main.js
.venv/bin/node path/to/script.js
.venv/bin/npm test
.venv/bin/npx --no -- prettier --write .
.venv/bin/npx --no -- prettier --check .
```
