# Publishing readonly-sql-mcp

Run these yourself, in this order. PyPI comes first: the MCP registry checks
that the package exists and that its README contains the line
`mcp-name: io.github.DynasR/readonly-sql-mcp`.

```bash
# 1. Build and check (in a clean venv)
python -m pip install build twine
python -m build
python -m twine check dist/*

# 2. PyPI (API token from https://pypi.org/manage/account/token/)
python -m twine upload dist/*
# or set up Trusted Publishing on pypi.org and publish from GitHub Actions instead

# 3. MCP registry (the GitHub login must be the DynasR account)
mcp-publisher login github
mcp-publisher publish          # reads server.json at the repository root
```

Before a new release, bump `version` in `pyproject.toml` and in both places in
`server.json` (`version` and `packages[0].version`). A PyPI version can never
be re-uploaded.
