---
name: ag-align-external
description: Update the dependencies vendored in external/ of a C library created from AlexGiov/c-unit-test-template, that is other AlexGiov libraries imported with git subtree and CMocka. Use it when asked to check, update or align one or more dependencies in external/.
---

# Update the vendored dependencies

`external/` contains two kinds of dependency, updated in different ways:

| Folder | Content | Updated by |
| --- | --- | --- |
| `external/<dep>/` | another AlexGiov library: the root of its `lib-export` branch, i.e. its `mylib/` folder | `git subtree pull`, run by the user |
| `external/cmocka/` | the CMocka files needed by the tests, see its `VERSION` | `update-cmocka.cmake` |

Names used below:
- `<library>`: root of this repository;
- `<dep>`: name of the dependency folder, which is also the name of its repository;
- `<url>`: URL of the git remote called `<dep>`, if there is one, otherwise
  `https://github.com/AlexGiov/<dep>.git`;
- `<work>`: a new temporary folder outside any repository.

## Rules

- Never commit, merge, push or run `git subtree` in `<library>`: give the command to the user.
- Never edit or copy files into `external/` by hand. A manual copy does not update the synchronization
  point recorded by `git subtree`, so the next pull would start from an old version.
- Never modify the repository of a dependency. Changes to its code are made there, not here.
- If a check fails, stop working on that dependency and report it. Do not work around it.

## 1. Choose the dependencies

Read `AGENTS.md` and list the folders in `external/`. Work on the requested dependencies; if the user
did not name any, check them all. Update the libraries before CMocka: `git subtree pull` needs a
repository without uncommitted changes, and the CMocka script leaves some.

## 2. Check a library

Get the last synchronization point and the current state of the source:

    git -C "<library>" log -1 --format="%H%n%b" --grep="^git-subtree-dir: external/<dep>/*$"
    git clone --quiet --no-checkout <url> "<work>/<dep>"

The first command prints the import commit `<import>` and, in `git-subtree-split`, the imported commit
`<old>`. If it prints nothing, the folder was not imported with `git subtree`: stop and report it.

Compare the trees with `git rev-parse`:

| Trees that must be equal | If they differ |
| --- | --- |
| `<import>^{tree}` and `HEAD:external/<dep>` in `<library>` | the copy was modified here: show the diff, the change must first go to the source repository |
| `origin/main:mylib` and `origin/lib-export^{tree}` in `<work>/<dep>` | the source branches are not aligned: the user must run `sync-lib-export.cmake` there |

In PowerShell put the arguments containing `^{tree}` in quotes. If `lib-export` does not exist, stop:
the other ways to share a library are in `GIT_WORKFLOW.md`.

If `HEAD:external/<dep>` is equal to `origin/lib-export^{tree}`, the library is up to date. Otherwise
`<old>` must be an ancestor of the new version:

    git -C "<work>/<dep>" merge-base --is-ancestor <old> origin/lib-export

## 3. Evaluate the new version

Identify a version by its commit: the number in `project()` changes only with a release. Read
`git log` and `git diff` from `<old>` to `origin/lib-export` and look for:

- changes to the public API in `include/` that affect the code or the tests of `<library>`;
- options added to or removed from `config/<dep>_config.h.template`, to be reported in
  `cfg/<dep>_config.h`;
- new dependencies required by its `CMakeLists.txt`;
- versions of `<dep>` mentioned in `mylib/README.md` that are no longer correct.

## 4. Test it on a copy

Build `<library>` with the new version, without touching the repository:

    cmake -E make_directory "<work>/copy"
    git -C "<library>" archive -o "<work>/copy.tar" HEAD
    cmake -E chdir "<work>/copy" cmake -E tar xf "<work>/copy.tar"
    cmake -E rm -rf "<work>/copy/external/<dep>"
    cmake -E make_directory "<work>/copy/external/<dep>"
    git -C "<work>/<dep>" archive -o "<work>/<dep>.tar" origin/lib-export
    cmake -E chdir "<work>/copy/external/<dep>" cmake -E tar xf "<work>/<dep>.tar"
    cmake -DRUN_TESTS=ON -P "<work>/copy/build.cmake"

If `<library>` must be adapted, prepare the changes in the copy and repeat the build. If several
libraries are updated, test them together in the same copy.

## 5. Update a library

Show the old and new commit, the relevant changes, the test result and the changes needed in
`<library>`. If the tests pass, give the user the command, to be run from `<library>` with no
uncommitted changes to tracked files:

    git subtree pull --prefix=external/<dep> <url> lib-export --squash

Wait for the user to run it. Then check that `HEAD:external/<dep>` is equal to
`origin/lib-export^{tree}`, and apply to `<library>` the changes of step 4 that the user approved.

## 6. Update CMocka

Compare `tag=` in `external/cmocka/VERSION` with the latest tag printed by the first command. If there
is a newer one, show it to the user and, once approved, import it. Never downgrade.

    cmake -DLIST=ON -P update-cmocka.cmake
    cmake "-DVERSION=cmocka-<x.y.z>" -P update-cmocka.cmake

Keep the quotes: in PowerShell the dots would split the argument.

## 7. Verify and report

1. If something changed in `<library>`, run `cmake -DRUN_TESTS=ON -P build.cmake`. Do not declare the
   update complete if it fails.
2. Check with `git status --short` that only the expected files changed.
3. Delete `<work>`.
4. Report, for each dependency, the old and new version, the test result, and what was blocked and why.
   Remind the user to review, commit and push.
