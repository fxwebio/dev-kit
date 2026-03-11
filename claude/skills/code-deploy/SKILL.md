---
name: code-deploy
description: Run code quality checks, then deploy via the project's deploy process
args: "[project-name]"
---

Deploy a project.

Project: $ARGUMENTS

If no project name was provided, infer it from the current conversation context (e.g. recent file paths, discussed topic). If that fails, ask the user which project to deploy.

Steps:

1. Run the Code QA commands from the project root COMMANDS.md. If any fail, stop and fix before continuing.
2. Check the project root COMMANDS.md for the Deploy section and follow the process described there.
3. If no COMMANDS.md exists, use the default deploy process: create a feature branch, commit, push, PR to main, merge.
