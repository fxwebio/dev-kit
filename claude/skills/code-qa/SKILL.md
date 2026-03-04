---
name: code-qa
description: Run code quality checks for a project
args: "[project-name]"
---

Run the code quality checks for a project.

Project: $ARGUMENTS

If no project name was provided, infer it from the current conversation context (e.g. recent file paths, discussed topic). If that fails, ask the user which project to run QA on.

Check the project root COMMANDS.md for the Code QA section and run those commands.
