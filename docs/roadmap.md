# Roadmap

Small steps. Each step is usable on its own and tested before the next one.

## 0.1 - The four commands

- [ ] `config.py`: read and check `nicleaner.json`
- [ ] `scanner.py`: find subjects, sort their files, save `scan.json`
- [ ] `nicleaner scan`
- [ ] `report.py`: `nicleaner report`, `report.csv`
- [ ] `nicleaner review`
- [ ] `cleaner.py`: `nicleaner clean`, `clean.log`, `--undo`
- [ ] Tests on fake studies (SPM, FreeSurfer, CAT12 layouts)
- [ ] First test on a real study (read-only commands first)

## Ideas for later

Only if the need is real. Write it in [decisions.md](decisions.md) first.

- A command that writes a first `nicleaner.json` by looking at one subject.
- Files outside subject folders (group analyses, copies of subjects).
- Moving unexpected files too.
- A graphical interface.
- Running large scans as cluster jobs.
