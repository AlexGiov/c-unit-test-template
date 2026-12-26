---
name: ag-create-new-lib
description: Create a new C library on GitHub from the AlexGiov/c-unit-test-template template, then clone, rename, build, test and publish it.
argument-hint: "[library-name]"
disable-model-invocation: true
---

Create a new library named `$ARGUMENTS` from the template: GitHub repository, local clone,
rename, build with tests, commit and push. If a step fails, stop, report the error and say what
was already done. Never delete the repository or the clone to "start over".

## 1. Collect the data

1. Name: if blank, ask for it. It must match `^[a-z][a-z0-9]*(-[a-z0-9]+)*$`
   (e.g. `sensor-driver`). If invalid, suggest a corrected name and ask for confirmation.
2. Ask, in a single form:
   - a short description, on one line and without double quotes;
   - the visibility (public or private);
   - the parent folder for the clone. Default: the folder that contains the template
     repository, i.e. the parent of `git rev-parse --show-toplevel`.

From here on:
- `<name>` is the repository name (`sensor-driver`);
- `<lib_name>` is `<name>` with `-` replaced by `_` (`sensor_driver`);
- `<clone>` is the absolute path `<parent folder>/<name>`.

## 2. Check before creating anything

1. `gh auth status` must succeed.
2. `gh repo view AlexGiov/<name>` must fail because the repository could not be resolved.
   If the repository exists, or on any other error, stop.
3. The parent folder must exist and must not be inside the template repository or any other
   git repository. `<clone>` must not exist. Otherwise ask for another folder.

Show name, description, visibility and `<clone>`, and ask for confirmation.

## 3. Create the repository

    gh repo create AlexGiov/<name> --template AlexGiov/c-unit-test-template --description "<description>" --public

Use `--private` instead of `--public` if requested. Never use `--include-all-branches`: copied
branches have unrelated histories (see GIT_WORKFLOW.md).

Verify with `gh repo view AlexGiov/<name> --json url,description,visibility`. GitHub copies the
files asynchronously: before cloning, wait until
`gh api repos/AlexGiov/<name>/contents/rename-library.cmake` succeeds (retry for up to a minute).

## 4. Clone, rename, build and test

**The rename script destroys the template if it runs there.** Do not `cd` into the clone: always
pass absolute paths, so that a wrong path fails instead of hitting the template.

Run one command at a time and continue only if it succeeds:

    git clone https://github.com/AlexGiov/<name>.git "<clone>"
    git -C "<clone>" remote get-url origin
    cmake -DNEW_NAME=<lib_name> "-DDESCRIPTION=<description>" -P "<clone>/rename-library.cmake"
    cmake -DRUN_TESTS=ON -P "<clone>/build.cmake"

The second command must print the URL of the new repository, not of the template. In PowerShell
put descriptions containing `$` in single quotes: `'-DDESCRIPTION=<description>'`.

If the build or the tests fail, do not commit.

## 5. Commit and push

Show `git -C "<clone>" status --short` and the test result, and ask for confirmation before
committing and pushing. Then:

    git -C "<clone>" add -A
    git -C "<clone>" commit -m "Rename library to <lib_name>"
    git -C "<clone>" push

If the user declines, leave the changes in the clone and give them these commands.

## 6. Report

Verify that `git -C "<clone>" status -sb` shows a clean tree aligned with `origin/main`. Report
the repository URL, `<clone>`, the test result and what is left to do:
- complete the TODOs in `README.md` and `mylib/README.md`;
- replace the example functions in `mylib/` and their tests in `test/unit/`;
- first release, when ready: `cmake "-DVERSION=0.1.0" -P release.cmake`.
