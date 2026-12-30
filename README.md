# pedagog examples

Example assignments for [pedagog](https://github.com/pedagog-org/pedagog), a platform for
programming assignments. Each one builds on the recipes in
[pedagog-org/recipes](https://github.com/pedagog-org/recipes) and is graded by pedagog's
test frameworks.

## Which pedagog it works with

pedagog pins this repo as an opt-in submodule at `examples/`. The commit a pedagog commit
pins is the one that works with it, and with the recipes it pins. `main` here can be ahead
of pedagog's `main`: an example that needs a newer recipe or schema merges first, and
pedagog catches up in its next bump.

The history before this repo started is in recipes, under `examples/`, up to
[recipes@7870d5b](https://github.com/pedagog-org/recipes/tree/7870d5ba7cb4e56ef849561041c5447b71a8c38d/examples).

## Layout

Each example is a directory with `assignment.yml` (and `starter/`, `tests/` and `solution/`
beside it), or a single `*.yaml` that sets up an environment only.

| Example | What it shows | Source |
| --- | --- | --- |
| `linked-list-python/` | A workspace assignment with hidden pytest tests | Original |
| `linked-list-python-upload/` | The same, submitted by upload | Original |
| `subspaces-python/` | Nested rubric parts (pedagog-pytest 3) | Original |
| `isa-interpreter-python/` | Minnow, a small instruction set, built part by part | Original |
| `compiler-comparison.yaml` | gcc 12 and 13 side by side | Original |
| `man-pages.yaml` | Manual pages in a workspace | Original |
| `pointers.yaml` | A C workspace with clangd | Original |
| `python-versions.yaml` | Python 3.11 and 3.12 side by side | Original |

## Licence

Original material is under the MIT licence (`LICENSE`).

### Third-party material

These are not covered by this repository's licence; each keeps its owner's terms, and its
README credits its source:

- _None yet._

## What may be published here

This repo is public: **a pushed branch or a draft pull request is already published.**

- **Never:** student names, emails, university IDs, usernames, grades, submissions, rosters,
  LMS exports or feedback on student work; TA material; anything from a course that is
  running now.
- **Every example's source** is stated, in the table above and in its README: original,
  third-party (with its licence or permission), or adapted from the author's own past
  course (with no student data).
- **A port from a course archive gets two reviews before anything is pushed** (no branch, no
  draft pull request):
  1. Claude checks the whole port for the above, and lists what it checked and what it
     found;
  2. the author looks over the whole diff;
  3. nothing is pushed until the author says to.
- GitHub's push protection blocks secrets, though not names.

## Trying an example

From a pedagog checkout:

```sh
cargo xtask examples                         # fetch examples/ at the pinned commit
cargo xtask kind-as me upload examples/<name> -c demo --wait   # upload it to a local kind cluster
```

## Merging

Pull requests merge with a merge commit, never squashed or rebased, since pedagog's pointer
names commits on `main`. Never force-push `main`, and never delete this repo: old pedagog
commits point at it. To retire it, archive it.
