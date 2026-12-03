# Decisions

Every decision about niCleaner, newest last. Add a line when something is
decided; never delete a line: mark it **Replaced** and add the new one.

## Decided

| Date | Decision |
|---|---|
| 2026-12-03 | Restart from scratch. The tool must stay very simple. |
| 2026-12-03 | Four commands only: `scan`, `report`, `review`, `clean`. |
| 2026-12-03 | The study is described by the user in one file, `nicleaner.json`. No automatic subject detection, no built-in rules. |
| 2026-12-03 | Files are sorted subject by subject into keep / intermediate / unexpected. |
| 2026-12-03 | Simple patterns (`*`, `**`, `?`, `[ ]`), no regular expressions. |
| 2026-12-03 | `keep` wins over `intermediate`. |
| 2026-12-03 | Everything niCleaner writes goes in `<study>/.nicleaner/`. |
| 2026-12-03 | `clean` moves files to a trash, never deletes; `--undo` puts them back; emptying the trash is done by hand. |
| 2026-12-03 | Code, comments and documentation in English. Terminal messages in English. |
| 2026-12-03 | Python 3.11+, standard library only, no dependencies. |
| 2026-12-03 | Install: clone, create an environment, `python -m pip install .`. |
| 2026-12-03 | MIT license, public repository. |
| 2026-12-03 | Commits are made by the repository owner only. |

## To confirm

| Question | Current answer |
|---|---|
| Can `clean` also move unexpected files? | No: they are only listed. |
| Does niCleaner write a first `nicleaner.json` for the user? | No: the user starts from `examples/nicleaner.json`. |
| Are files outside subject folders looked at? | No. |
| Report in French? | No: English, like the rest. |
