# The `nicleaner.json` file

One file per study, at its root: `<study>/nicleaner.json`. Written by the user.
It is the only thing niCleaner knows about the study.

## Structure

```json
{
  "pipelines": [
    {
      "name": "spm",
      "subjects": "derivatives/spm/sub-*",
      "keep": ["anat/sub-*_T1w.nii", "func/swra*.nii", "func/rp_*.txt"],
      "intermediate": ["func/a*.nii", "func/ra*.nii", "func/wra*.nii"]
    }
  ]
}
```

| Field | Required | Meaning |
|---|---|---|
| `pipelines` | yes | List of blocks, one per software or processing folder. |
| `name` | yes | Label shown in the report (`spm`, `freesurfer`, `cat12`...). Unique. |
| `subjects` | yes | Pattern of the subject folders, relative to the study. Each matching folder is one subject; its name is the subject name. |
| `keep` | no | Patterns of the files to keep, relative to the subject folder. |
| `intermediate` | no | Patterns of the files that can be removed, relative to the subject folder. |

## Patterns

| Pattern | Matches |
|---|---|
| `*` | any text, inside one folder level |
| `**` | any number of folder levels (`**/*.nii`: every `.nii`, at any depth) |
| `?` | exactly one character |
| `[1-5]` | one character among 1, 2, 3, 4, 5 |
| `[abc]` | one character among a, b, c |

Patterns are case-sensitive. Paths use `/`, even on Windows.

Examples, for a subject folder `derivatives/spm/sub-01`:

| Pattern | Matches | Does not match |
|---|---|---|
| `func/ra*.nii` | `func/rasub-01_bold.nii` | `func/sub-01_bold.nii`, `anat/ra.nii` |
| `anat/c[1-3]*.nii` | `anat/c1sub-01_T1w.nii` | `anat/c4sub-01_T1w.nii` |
| `**/*.mat` | `anat/x_seg8.mat`, `func/stats/SPM.mat` | `func/a.nii` |
| `tmp/*` | `tmp/junk.mgz` | `tmp/sub/junk.mgz` (use `tmp/**`) |

## How a file is sorted

For each file inside a subject folder:

1. matches a `keep` pattern → **keep**, even if it also matches `intermediate`;
2. matches an `intermediate` pattern only → **intermediate**;
3. matches nothing → **unexpected** ("nothing to do in the study").

Files outside subject folders are not looked at.

## Several pipelines

A study usually has several processing folders. Give one block each. The same
subject name (`sub-01`) in several blocks is the same subject in the report.

```json
{
  "pipelines": [
    { "name": "spm", "subjects": "derivatives/spm/sub-*", "keep": ["..."], "intermediate": ["..."] },
    { "name": "freesurfer", "subjects": "derivatives/freesurfer/sub-*", "keep": ["..."], "intermediate": ["..."] }
  ]
}
```

## Checks done by `nicleaner scan`

- The file exists and is valid JSON (the error gives the line).
- Every block has a `name` and a `subjects` pattern; names are unique.
- Every `subjects` pattern matches at least one folder (otherwise: a warning,
  often a typo).
- A file sorted in two pipelines (two `subjects` patterns overlapping) is
  reported as an error.

## Writing it step by step

1. Start from `examples/nicleaner.json`.
2. Set `subjects` and run `nicleaner scan`: every file is "unexpected", which
   shows the whole content of the subjects.
3. `nicleaner review <study> sub-01` lists them: add `keep` patterns for what
   you need, `intermediate` patterns for what can go.
4. Scan again until "unexpected" only holds files that really have nothing to
   do there.

## Ready-made blocks

To complete with real outputs. Check every pattern on your own data before
running `clean`.

### SPM12 (fMRI preprocessing)

```json
{
  "name": "spm",
  "subjects": "derivatives/spm/sub-*",
  "keep": ["anat/sub-*_T1w.nii", "anat/*_seg8.mat", "func/sub-*_bold.nii",
           "func/swra*.nii", "func/rp_*.txt", "**/*.mat"],
  "intermediate": ["func/a*.nii", "func/ra*.nii", "func/wra*.nii", "func/mean*.nii",
                   "anat/c[1-5]*.nii", "anat/m*.nii"]
}
```

### FreeSurfer

```json
{
  "name": "freesurfer",
  "subjects": "derivatives/freesurfer/sub-*",
  "keep": ["mri/orig/*", "mri/*.mgz", "mri/transforms/*", "surf/*", "label/*",
           "stats/*", "scripts/*", "tmp/control.dat"],
  "intermediate": ["tmp/*", "trash/*", "surf/*.nofix", "mri/transforms/talairach.m3z"]
}
```

`tmp/control.dat` holds the control points placed by hand: it must stay in
`keep`.

### CAT12

```json
{
  "name": "cat12",
  "subjects": "derivatives/cat12/sub-*",
  "keep": ["*.nii", "mri/mwp*.nii", "mri/wj_*.nii", "report/*", "label/*", "surf/*"],
  "intermediate": ["mri/p[0-3]*.nii", "mri/wp*.nii", "mri/m*.nii", "mri/y_*.nii",
                   "mri/iy_*.nii", "mri_atlas/*"]
}
```

`report/cat_*.xml` holds the TIV: it must stay in `keep`.
