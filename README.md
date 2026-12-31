# agent-state-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check agent-state-check`. This repository is archived.

Audit agent state schemas for persistence, reset, and user isolation risks.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `persistent-state` | high | Persistent state detected | Review retention and deletion |
| `missing-reset` | medium | Reset behavior missing | Add state reset path |
| `missing-isolation` | low | User isolation unclear | Scope state by user or tenant |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/agent-state-check.git
cd agent-state-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
state persistent reset none user_isolation missing
```

```bash
agent-state-check examples/sample.txt
```

```text
# agent-state-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `persistent-state` in `line:1`: persistent state detected
  - recommendation: review retention and deletion
- **medium** `missing-reset` in `line:1`: reset behavior missing
  - recommendation: add state reset path
- **low** `missing-isolation` in `line:1`: user isolation unclear
  - recommendation: scope state by user or tenant
```

A record that passes every check looks like this:

```text
state session reset supported user_isolation tenant
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/agent_state_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
