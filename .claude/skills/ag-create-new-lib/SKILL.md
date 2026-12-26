---
name: ag-create-new-lib
description: Create a new C library repository on GitHub from the AlexGiov/c-unit-test-template template.
argument-hint: "[library-name]"
disable-model-invocation: true
---

Create a new GitHub library repository named `$ARGUMENTS` from the template.

1. If the name is blank, ask for it. It must match `^[a-z][a-z0-9]*(-[a-z0-9]+)*$`
   (e.g. `sensor-driver`). If invalid, suggest a corrected name and ask for confirmation.
2. Ask for a short description and the visibility (public or private).
3. Run `gh auth status`. If it fails, stop and report the error.
4. Run `gh repo view AlexGiov/<name>`. If the repository exists, stop. Continue only if the
   error says the repository could not be resolved; on any other error, stop and report it.
5. Show name, description and visibility, and ask for confirmation. Then run:
   `gh repo create AlexGiov/<name> --template AlexGiov/c-unit-test-template --description "<description>" --public`
   (or `--private`). Never use `--include-all-branches`: copied branches have
   unrelated histories (see GIT_WORKFLOW.md).
6. Verify with `gh repo view AlexGiov/<name> --json url,description,visibility` and report the URL.
7. Tell the user the next step: clone the new repository outside the template, then run
   `cmake -DNEW_NAME=<name_with_underscores> "-DDESCRIPTION=<description>" -P rename-library.cmake`
   in that clone. Never run it in the template. It generates the library's own `README.md`,
   `mylib/README.md` and `AGENTS.md`; their TODOs must then be completed.
