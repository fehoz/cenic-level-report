# cenic-level-report

This repository holds cenic-level-report, a dependency-free Python helper that makes level report on log files predictable.

cenic-level-report: compact log utility for level report (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about level report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/cenic-level-report/releases) and [wiki](https://github.com/fehoz/cenic-level-report/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: trace IDs may be hex, UUIDs or base64 depending on the tracer, and log rotation can split one event across two files.

## Usage

```sh
python -m cenic-level-report input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- Time zones are often implied rather than written.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/fehoz/cenic-level-report
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N lines |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools.

## Example report

```
cenic-level-report: line 1: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
cenic-level-report: line 2: fix - log rotation can split one event across two files
cenic-level-report: line 3: ok - timestamps come in several formats in the same file once ser
cenic-level-report: line 4: ok - time zones are often implied rather than written
cenic-level-report: line 5: fix - ANSI colour codes end up in files when a TTY is detected wro
cenic-level-report: line 6: fix - multi-line stack traces break line-oriented tools
cenic-level-report: line 7: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
