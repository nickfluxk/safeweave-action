# SafeWeave GitHub Action

Scan your code for hardcoded secrets, vulnerable dependencies, and code
vulnerabilities on every push and pull request — powered by
[SafeWeave](https://safeweave.dev) (`safeweave-mcp`).

Free scanners (SAST, secrets, dependencies) run with no license key, up to a
10‑scan trial per runner. Set a free key in secrets for unlimited scans with
7 scanners (DAST is on Cloud).

## Usage

```yaml
name: SafeWeave
on: [push, pull_request]
jobs:
  scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - uses: nickfluxk/safeweave-action@v1
        with:
          fail-on: high
          license-key: ${{ secrets.SAFEWEAVE_LICENSE_KEY }}
```

The action writes `safeweave.sarif`, uploads it to GitHub code scanning, adds a
findings table to the job summary, and fails the check when findings at
`fail-on` severity or worse are present.

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `fail-on` | `high` | Fail the check on findings at this severity or worse (`critical`, `high`, `medium`), or `none` to report without failing. |
| `format` | `sarif` | Scan output written to disk (`sarif` recommended for code scanning). |
| `directory` | `${{ github.workspace }}` | Directory to scan. |
| `license-key` | — | SafeWeave license key. Passed as an env var, never echoed. Set it in repo/org secrets. |

## Notes

- **Unregistered / no key:** the 3 free scanners run until the 10‑scan trial is
  exhausted on that runner. For unlimited CI scans, set `SAFEWEAVE_LICENSE_KEY`
  in secrets (a free key works and unlocks 7 scanners).
- **`security-events: write`** is required for the SARIF upload step. Without it,
  the upload is skipped (`continue-on-error`) but the severity gate still runs.
- Under the hood this runs `npx -y safeweave-mcp@0.7.5 scan …` — the same
  scanners as the SafeWeave MCP server and the `safeweave-mcp scan` CLI.

## License

MIT
