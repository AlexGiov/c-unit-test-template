---
name: ag-align-template
description: Align a C library created from AlexGiov/c-unit-test-template with the template, in both directions. Use it when asked to bring template updates into the library, or to bring improvements made in the library back to the template.
---

# Align a library with its template

Run it from a library created from the template, never from the template itself. The shared part is
the infrastructure: scripts, CMake, presets, editor settings, workflow documents, generic skills.
The code of the library is never aligned.

Names used below:
- `<library>`: root of this repository;
- `<lib_name>`: name in `project()` of `<library>/CMakeLists.txt`;
- `<template>`: local clone of the template, by default `c-unit-test-template` next to `<library>`;
- `<work>`: a new temporary folder outside any repository.

## Rules

- Never commit, push, pull, fetch or switch branch in either repository: the user does it.
- Never run `rename-library.cmake` in `<library>` or `<template>`, only on copies in `<work>`.
- Change files only after the user approves the plan (step 4).
- If a check fails, stop and report it. Do not work around it.

## 1. Check the starting point

1. Read `AGENTS.md` in both repositories. `git remote get-url origin` must be the template in
   `<template>` and must not be the template in `<library>`. If the clone is missing, ask for its path.
2. `<template>` must be on `main`, with no uncommitted changes, and its `HEAD` must be the commit
   printed by `git ls-remote origin refs/heads/main`. Otherwise ask the user to update it.
3. List the uncommitted changes in `<library>`. They are part of the comparison, but ask before
   modifying a file that has some.

## 2. Find the base

The base is the template commit the library was last aligned with. It is recorded in
`<library>/.template-base`:

```text
source=https://github.com/AlexGiov/c-unit-test-template.git
commit=<full hash>
keep=<path>: <reason>
```

There is one `keep` line for each difference the user decided to leave as it is; there may be none.

If the file does not exist, the library has never been aligned. Its first commit is a copy of the
template, so the base is the template commit with the same tree:

    git -C "<library>" rev-list --first-parent HEAD                  # the last line is the first commit
    git -C "<library>" rev-parse "<first commit>^{tree}"
    git -C "<template>" log --format="%H %T"                         # find the same tree

If there is no match, propose the template version written at the end of `<library>/README.md` and
ask for confirmation.

## 3. Compare

Export the template at the base and at `HEAD`, and give both copies the name of the library, so that
the names do not appear as differences. For `<side>` = `base`, then `head`:

    cmake -E make_directory "<work>/<side>"
    git -C "<template>" archive -o "<work>/<side>.tar" <commit>
    cmake -E chdir "<work>/<side>" cmake -E tar xf "<work>/<side>.tar"
    cmake -DNEW_NAME=<lib_name> -P "<work>/<side>/rename-library.cmake"

Use `cmake -E tar`: the `tar` found in `PATH` on Windows may not accept `C:\` paths.

Compare with `git diff --no-index --ignore-cr-at-eol` (exit code 1 means "different", not an error):
`base` with `head` for what changed in the template, then each file of the library
(`git ls-files -co --exclude-standard`) and of `head` with its counterpart.

| Library compared with `head` | Changed in the template since `base` | Changed in the library since `base` | Meaning |
| --- | --- | --- | --- |
| same | - | - | aligned |
| different | yes | no | update for the library |
| different | no | yes | candidate for the template |
| different | yes | yes | merge, see step 5 |

A file added or deleted on one side counts as changed on that side.

Ignore:
- version and description in `project()`, and the text generated from them;
- the content of the library: `mylib/include/`, `mylib/src/`, `mylib/docs/`, `mylib/config/`, `cfg/`,
  `test/unit/`, `test/tools/` and the dependencies in `external/` other than CMocka;
- `.template-base` and the differences it lists as `keep`.

A candidate goes to the template only if it is useful to any library. Sources, dependencies, tests and
skills that concern only this library stay here. The same file can contain both kinds of change:
evaluate each change, not the whole file.

## 4. Propose the plan

Show one table for each direction, with file, change and reason, followed by the conflicts and by the
library-only changes that stay where they are. If the user asked for one direction only, leave out the
other. If there is nothing to align, say so and go to step 7.

Ask for approval. The user can exclude single items: record as `keep` those that must not be proposed
again.

## 5. Apply

**To the library.** Copy from `<work>/head` the files that only the template changed. For a file changed
on both sides, merge on a copy:

    git merge-file "<work>/<copy of the library file>" "<work>/base/<path>" "<work>/head/<path>"

The exit code is the number of conflicts. Resolve each one with the user, except version and
description, where the library wins. Then copy the result into the library.

**To the template.** Apply only the approved changes, with the names of the template: `<lib_name>`
becomes `mylib` and its upper-case prefix becomes `MYLIB_`. Some files have a different destination:

| Library | Template |
| --- | --- |
| `README.md`, `mylib/README.md`, `AGENTS.md` | `library-template/<same path>.in`, with the `@...@` placeholders |
| a new file with the library name in its name or content | also `rename-library.cmake`, which must rename it |

If the change affects what the template's own `README.md` or `AGENTS.md` describe, update them too.

**CMocka.** If `external/cmocka/VERSION` differs, do not copy the files: run `update-cmocka.cmake` with
the newer tag in the repository that is behind.

## 6. Verify

- Library, if changed: `cmake -DRUN_TESTS=ON -P build.cmake`.
- Template, if changed: make a throwaway copy in `<work>` as described in its `AGENTS.md`. In the copy
  build and test, rename to `<lib_name>`, then build and test again.
- Compare again the library with the renamed copy of the template (`<work>/head` if the template did not
  change): only the differences accepted in step 4 may remain.

If something fails, fix it or report it. Do not declare the alignment complete.

## 7. Close

1. Write `.template-base` in the library, with the template `HEAD` used in step 3 and the `keep` lines.
   If the updates for the library were not evaluated, because only the other direction was requested,
   write the base found in step 2 instead of `HEAD`. The file must never exist in the template.
2. Delete `<work>`.
3. Report, for each repository, the changed files, the result of the tests and what was left out. Remind
   the user to review and commit both repositories and, if `mylib/` changed and `lib-export` exists, to
   align that branch (see `GIT_WORKFLOW.md`).
