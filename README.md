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
| `hspt22-artifacts/` | HSPT 2022, “Arcane Artifacts”: C or C++, graded on its judge data | Third-party: UCF |
| `hspt22-astronomy/` | HSPT 2022, “Astronomy Rules!”: C or C++, graded on its judge data | Third-party: UCF |
| `hspt22-dog/` | HSPT 2022, “Dog Drama”: C or C++, graded on its judge data | Third-party: UCF |
| `hspt22-groove/` | HSPT 2022, “Let’s Groove”: C or C++, graded on its judge data | Third-party: UCF |
| `hspt22-hard/` | HSPT 2022, “A Very Hard Problem”: C or C++, graded on its judge data | Third-party: UCF |
| `hspt22-monkey/` | HSPT 2022, “Monkey Madness”: C or C++, graded on its judge data | Third-party: UCF |
| `hspt22-naming/` | HSPT 2022, “Team Naming”: C or C++, graded on its judge data | Third-party: UCF |
| `hspt22-odds/` | HSPT 2022, “What are the Odds?”: C or C++, graded on its judge data | Third-party: UCF |
| `hspt22-ovoo/` | HSPT 2022, “Ovoo? What’s That?”: C or C++, graded on its judge data | Third-party: UCF |
| `hspt22-parade/` | HSPT 2022, “Campus Parade”: C or C++, graded on its judge data | Third-party: UCF |
| `hspt22-picasso/` | HSPT 2022, “Problematic Picasso”: C or C++, graded on its judge data | Third-party: UCF |
| `hspt22-queen/` | HSPT 2022, “The Queen’s Reign”: C or C++, graded on its judge data | Third-party: UCF |
| `hspt22-sleep/` | HSPT 2022, “Catching Those Zs!”: C or C++, graded on its judge data | Third-party: UCF |

## Licence

Original material is under the MIT licence (`LICENSE`).

### Third-party material

These are not covered by this repository's licence; each keeps its owner's terms, and its
README credits its source:

- `hspt22-*/`: problems from the 36th Annual University of Central Florida High School
  Programming Tournament (2022), from the tournament's archive
  (https://hspt.ucfprogrammingteam.org/index.php/past-contests/past-problem-sets-hspt): the
  statements (rewritten in Markdown), samples, judge data and solutions. Copyright University of
  Central Florida. All rights reserved.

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
cargo xtask validate examples/<name>         # build it and run its solution (docker or podman)
cargo xtask kind-as me upload examples/<name> -c demo --wait   # upload it to a local kind cluster
```

## Checks

- **Pull requests:** each one builds and validates the examples it changes (their reference
  solution must pass), on a standard x86-64 runner with docker, through pedagog's
  `cargo xtask validate`.
- **Weekly:** every example, on x86-64 and on arm64, since base images drift as their
  upstream packages change.
- **By hand:** any run can name a pedagog branch (`pedagog-ref`), for an example that needs
  unmerged pedagog work.
- **Not checked here:** Kaniko, network policies and pod limits. pedagog's own tests, its
  kind e2e and `cargo xtask review --assignment examples/<name>` are the full check.

## Merging

Pull requests merge with a merge commit, never squashed or rebased, since pedagog's pointer
names commits on `main`. Never force-push `main`, and never delete this repo: old pedagog
commits point at it. To retire it, archive it.
