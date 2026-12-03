# Testing

## Automatic tests

```bash
python -m pip install ".[dev]"
pytest
```

Tests build small fake studies in a temporary folder and check every rule of
[json-format.md](json-format.md) and every command of
[commands.md](commands.md).

## Manual tests

Always on a copy or a fake study first.

| Step | Expected |
|---|---|
| `nicleaner --help`, `nicleaner scan --help` | the 4 commands, with examples |
| `nicleaner scan` on a study without `nicleaner.json` | clear message saying where the file must be |
| JSON with a syntax error | message with the line number |
| `subjects` pattern with a typo | warning: no subject found |
| `nicleaner scan` with only `subjects` filled | every file is "unexpected" |
| `nicleaner report` | one line per subject, totals, `report.csv` written |
| `nicleaner review <study> sub-01` | the files of sub-01, by category |
| File in both `keep` and `intermediate` | kept |
| `nicleaner clean`, answer `n` | nothing moved |
| `nicleaner clean`, answer `y` | intermediate files in `.nicleaner/trash/<date>/`, unexpected files untouched |
| Modify a file after the scan, then `clean` | that file is not moved |
| `nicleaner clean --undo` | files back in place |
| `--undo` when a file was recreated | that file is not overwritten |

## Real study

1. Write its `nicleaner.json`.
2. `scan`, `report`, `review`: check that every category is right.
3. Only then, `clean` on one subject (`--subject sub-01`), check, `--undo`.
4. Then the whole study.
