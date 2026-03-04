---
name: code-test
description: Run tests for a project
args: "[project-name]"
---

Run the tests for a project.

Project: $ARGUMENTS

If no project name was provided, infer it from the current conversation context (e.g. recent file paths, discussed topic). If that fails, ask the user which project to run tests on.

Check the project root COMMANDS.md for the Code Tests section and run those commands.
