# niCleaner

**Tidy a neuroimaging study subject by subject: what to keep, what is
intermediate, what has nothing to do there.**

> **Status: design.** Not usable yet. See the [roadmap](docs/roadmap.md).

## How it works

1. Describe your study in `nicleaner.json` (start from
   [examples/nicleaner.json](examples/nicleaner.json)).
2. Use four commands:

```bash
nicleaner scan   /data/study          # sort the files of every subject
nicleaner report /data/study          # one line per subject
nicleaner review /data/study sub-01   # the files of one subject
nicleaner clean  /data/study          # move intermediate files to a trash
```

Nothing is deleted: files go to `/data/study/.nicleaner/trash/`, and
`nicleaner clean /data/study --undo` puts them back.

## Installation

```bash
git clone https://github.com/Salim-OUARAB/nicleaner.git
conda create -n nicleaner python=3.12
conda activate nicleaner
cd nicleaner
python -m pip install .
```

## Documentation

| Document | Content |
|---|---|
| [docs/architecture.md](docs/architecture.md) | How the tool is built |
| [docs/json-format.md](docs/json-format.md) | The `nicleaner.json` file, patterns, ready-made blocks |
| [docs/commands.md](docs/commands.md) | The four commands, options, examples of output |
| [docs/decisions.md](docs/decisions.md) | What has been decided, and what is still open |
| [docs/roadmap.md](docs/roadmap.md) | Next steps |
| [docs/testing.md](docs/testing.md) | How to test |
| [CHANGELOG.md](CHANGELOG.md) | Changes by version |

## License

MIT
