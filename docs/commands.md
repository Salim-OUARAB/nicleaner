# Commands

Four commands. Each one has a help page: `nicleaner <command> --help`.

The study folder is always the first argument. It must contain
`nicleaner.json` (see [json-format.md](json-format.md)).

## `nicleaner scan <study>`

Reads `nicleaner.json`, lists the files of every subject, sorts them into
keep / intermediate / unexpected, and saves the result in
`<study>/.nicleaner/scan.json`. Reads only names, sizes and dates; never opens
or changes a file.

```
$ nicleaner scan /data/study
Pipelines: spm (24 subjects), freesurfer (24 subjects)
Files: 18,402 (512.3 GB)

  keep           6,210   180.4 GB
  intermediate  11,840   325.1 GB
  unexpected       352     6.8 GB

Next: nicleaner report /data/study
```

## `nicleaner report <study>`

One line per subject, from the last scan. Also writes
`<study>/.nicleaner/report.csv`.

```
$ nicleaner report /data/study
subject   keep               intermediate        unexpected
sub-01    250   7.5 GB       493   13.5 GB       12   280 MB
sub-02    250   7.5 GB       493   13.6 GB        0
...
total     6,210 180.4 GB     11,840 325.1 GB     352  6.8 GB

325.1 GB can be freed with: nicleaner clean /data/study
Spreadsheet: /data/study/.nicleaner/report.csv
```

Options:

| Option | Effect |
|---|---|
| `--by-pipeline` | One line per subject and pipeline. |

## `nicleaner review <study> [subject]`

Lists the files, from the last scan. Without a subject: every subject.

```
$ nicleaner review /data/study sub-01
sub-01 - intermediate (moved by clean): 493 files, 13.5 GB
  spm  func/asub-01_task-rest_bold.nii       920 MB
  spm  func/rasub-01_task-rest_bold.nii      920 MB
  ...
sub-01 - unexpected (only listed): 12 files, 280 MB
  spm  func/sub-01_bold_copy.nii             250 MB
  ...
```

Options:

| Option | Effect |
|---|---|
| `--intermediate` | Only the intermediate files. |
| `--unexpected` | Only the unexpected files. |
| `--keep` | Only the files kept. |

## `nicleaner clean <study>`

Moves the intermediate files of the last scan to
`<study>/.nicleaner/trash/<date>/`, keeping the folder structure.

```
$ nicleaner clean /data/study
11,840 intermediate files (325.1 GB) will be moved to
/data/study/.nicleaner/trash/2026-12-03_1500/
Unexpected files are not moved.
Continue? [y/N] y
Moved 11,840 files. Undo with: nicleaner clean /data/study --undo
```

Options:

| Option | Effect |
|---|---|
| `--subject sub-01` | Only this subject (can be repeated). |
| `--yes` | Do not ask for confirmation (scripts). |
| `--undo` | Put back the files of the last clean. |

Rules:

- A file changed since the scan is not moved (reported).
- `--undo` never overwrites a file that exists again at its original place.
- Freeing the space is done by hand, after checking:
  `rm -r /data/study/.nicleaner/trash/2026-12-03_1500`.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Error (message printed) |
| 2 | Wrong command or option |
