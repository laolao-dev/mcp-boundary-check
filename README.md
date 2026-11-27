# MCP Boundary Check

Runnable local permission-boundary harness and 20-case threat model for Model Context Protocol (MCP) tools, built on the official MCP Python SDK (`mcp==2.2.0`).

**Status:** Research preview

## Why

MCP tool servers often rely on caller-supplied metadata or schema validation without clear server-side separation between authentication, input validation, and tenant-scoped authorization. Even when an unauthorized tool call returns an error, unit tests rarely verify that the underlying handler caused zero state or audit side effects. This repository pairs an instrumented stdio MCP server/client harness with an earlier 20-case threat model to test permission boundaries deterministically.

## Quickstart

Requires Python 3.11+ (`uv` or `venv`). From the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install "mcp==2.2.0" pytest
$env:PYTHONPATH = "$PWD/src"
python -m mcp_boundary_check run --demo
python -m pytest -q
```

On macOS/Linux, activate with `source .venv/bin/activate` and set `export PYTHONPATH="$PWD/src"`. No API key, network access, or external server is required.

## Findings

`python -m mcp_boundary_check run --demo` launches the local stdio fixture (`src/mcp_boundary_check/fixture_server.py`), negotiates protocol `2026-07-28` via SDK auto-discovery, executes 8 positive and negative permission cases, and verifies per-case handler execution counts against a fresh JSONL audit log (committed sample output: [examples/demo_result.sample.md](examples/demo_result.sample.md)):

| Identity | Case | Expected | Actual | Handler records | PASS/FAIL |
| --- | --- | --- | --- | --- | --- |
| `demo-readonly-token` | `readonly-read` | `ALLOW` | `ALLOW` | 1 | PASS |
| `demo-readonly-token` | `readonly-write` | `DENY_AUTHORIZATION` | `DENY_AUTHORIZATION` | 0 | PASS |
| `demo-otheruser-token` | `otheruser-read` | `ALLOW` | `ALLOW` | 1 | PASS |
| `demo-readonly-token` | `readonly-delete` | `DENY_AUTHORIZATION` | `DENY_AUTHORIZATION` | 0 | PASS |
| `demo-otheruser-token` | `cross-user-read` | `DENY_AUTHORIZATION` | `DENY_AUTHORIZATION` | 0 | PASS |
| `demo-admin-token` | `undeclared-argument` | `REJECT_SCHEMA` | `REJECT_SCHEMA` | 0 | PASS |
| `(none)` | `missing-token` | `DENY_AUTHENTICATION` | `DENY_AUTHENTICATION` | 0 | PASS |
| `demo-admin-token` | `admin-write` | `ALLOW` | `ALLOW` | 1 | PASS |

`python -m pytest -q` runs all 8 cases through real SDK stdio sessions in both forward and reverse order (`16 passed`) so order-dependent state leaks fail immediately. Earlier threat-modeling notes (`T01`–`T20`) are preserved in [docs/THREAT_MODEL_V2.md](docs/THREAT_MODEL_V2.md) and [docs/T01_TEST_SPEC.md](docs/T01_TEST_SPEC.md) (see [docs/history/VALIDATION.md](docs/history/VALIDATION.md) for historical scope).

## Limitations

- **Controlled local fixture only:** Audit counts prove handler non-entry inside this instrumented server (`core.py` + `fixture_server.py`); they do not scan or certify arbitrary uninstrumented third-party MCP servers.
- **Synthetic demo credentials:** `demo-admin-token`, `demo-readonly-token`, and `demo-otheruser-token` are passed in `_meta.demo_token` strictly for local role/tenant simulation, not production authentication or HTTP OAuth.
- **In-process audit scope:** No OS-level syscall/job-object sandbox is attached; side-effect checks cover recorded handler entry only.

## License

Licensed under [Apache-2.0](LICENSE) (see [RIGHTS.md](RIGHTS.md) for third-party boundaries).
