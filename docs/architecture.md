# niCleaner architecture

## Goal

Tidy a neuroimaging study **subject by subject**. For every subject, niCleaner
tells which files to **keep**, which are **intermediate** (can be removed), and
which have **nothing to do in the study** (no pattern describes them).

The user describes the study in **one JSON file**. niCleaner guesses nothing.

## Four commands

| Command | What it does | Writes to the data? |
|---|---|---|
| `nicleaner scan <study>` | Reads `nicleaner.json`, lists the files of every subject and sorts them into keep / intermediate / unexpected. | No |
| `nicleaner report <study>` | One line per subject: counts and sizes of each category, and the total that can be freed. | No |
| `nicleaner review <study> [subject]` | Lists the files that `clean` would move, and the unexpected files, for every subject or one subject. | No |
| `nicleaner clean <study>` | Shows what will move, asks for confirmation, then moves the intermediate files to a trash folder. `--undo` puts them back. | Yes (moves only) |

Details and examples of output: [commands.md](commands.md).

Typical use:

```bash
nicleaner scan   /data/study
nicleaner report /data/study
nicleaner review /data/study sub-01
nicleaner clean  /data/study
```

## The JSON file: `<study>/nicleaner.json`

Written by the user. Simple patterns (`*` any text, `**` any number of
folders, `?` one character, `[1-5]` one of these characters), no regular
expressions. Full reference: [json-format.md](json-format.md).

```json
{
  "pipelines": [
    {
      "name": "spm",
      "subjects": "derivatives/spm/sub-*",
      "keep": ["anat/sub-*_T1w.nii", "func/swra*.nii", "func/rp_*.txt"],
      "intermediate": ["func/a*.nii", "func/ra*.nii", "func/wra*.nii", "anat/c[1-5]*.nii"]
    },
    {
      "name": "freesurfer",
      "subjects": "derivatives/freesurfer/sub-*",
      "keep": ["mri/*.mgz", "surf/*", "label/*", "stats/*", "scripts/*"],
      "intermediate": ["tmp/*", "surf/*.nofix"]
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `pipelines` | One block per software or processing folder. |
| `name` | Label shown in the report. |
| `subjects` | Pattern of the subject folders, relative to the study. The folder name is the subject name (`sub-01`). |
| `keep` | Files to keep, relative to the subject folder. |
| `intermediate` | Files that can be removed, relative to the subject folder. |

Rules:

1. A file matching `keep` is kept, even if it also matches `intermediate`.
2. A file matching only `intermediate` is intermediate.
3. A file matching nothing is **unexpected** ("nothing to do in the study").
4. Only files inside subject folders are looked at.
5. The same subject (`sub-01`) can appear in several pipelines; the report
   adds them up.

## Flow

```
nicleaner.json ─┐
                ▼
 study folder ──► scan ──► .nicleaner/scan.json ──► report  (table + report.csv)
                                         │
                                         ├────────► review  (file lists)
                                         │
                                         └────────► clean   (moves intermediate files)
                                                       │
                                                       ▼
                                         .nicleaner/trash/<date>/...  +  clean.log
```

## Files written by niCleaner

Everything goes in `<study>/.nicleaner/`:

| File | Content |
|---|---|
| `scan.json` | Result of the last scan: every file, its subject, pipeline, category, size. |
| `report.csv` | The report table, to open in a spreadsheet. |
| `trash/<date>/` | Moved files, with the same folder structure as in the study. |
| `clean.log` | One line per moved file: original path, trash path, size, date. Used by `clean --undo`. |

Emptying the trash is done by hand (`rm -r <study>/.nicleaner/trash/<date>`),
after checking. niCleaner never deletes anything.

## Safety

- `scan`, `report` and `review` never write to the data.
- `clean` moves only **intermediate** files, never unexpected ones (they are
  only listed: the user decides).
- `clean` shows the list and the total size, and asks for confirmation.
- Before moving a file, `clean` checks it has not changed since the scan.
- `clean --undo` puts the files of the last clean back; it never overwrites.
- Symbolic links are never followed.

## Code

No dependencies: Python 3.11+ standard library only.

```
nicleaner/
├── README.md
├── CHANGELOG.md
├── LICENSE
├── pyproject.toml
├── docs/
│   ├── architecture.md       this file
│   ├── json-format.md        the nicleaner.json file
│   ├── commands.md           the 4 commands
│   ├── decisions.md          decisions taken and open questions
│   ├── roadmap.md            next steps
│   └── testing.md            how to test
├── examples/
│   └── nicleaner.json        example for SPM and FreeSurfer
├── src/nicleaner/
│   ├── cli.py                the 4 commands and their help
│   ├── config.py             read and check nicleaner.json
│   ├── scanner.py            find subjects, sort their files
│   ├── report.py             report and review tables, report.csv
│   └── cleaner.py            move to the trash, clean.log, undo
└── tests/
```

| Module | Main functions |
|---|---|
| `config.py` | `load(study) -> Config`, with clear errors for a missing or invalid file |
| `scanner.py` | `scan(study, config) -> Scan`, `save(scan)`, `load(study) -> Scan` |
| `report.py` | `by_subject(scan)`, `write_csv(scan)`, `files(scan, subject, category)` |
| `cleaner.py` | `plan(scan)`, `move(plan)`, `undo(study)` |

## Out of scope for now

Automatic subject detection, built-in rules for each software, graphical
interface, cluster jobs, duplicate detection. They can come later, one at a
time, if needed.

## Keeping these documents up to date

The documentation is written before the code and changes with it:

- a new decision goes in [decisions.md](decisions.md);
- a change of behaviour updates this file, [commands.md](commands.md) or
  [json-format.md](json-format.md) in the same commit as the code;
- every version adds a line to `CHANGELOG.md`.
