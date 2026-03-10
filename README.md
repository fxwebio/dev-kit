# dev-kit

A collection of reusable prompts and Claude Code skills for software development workflows.

## Structure

```
dev-kit/
├── prompt/          # Standalone prompt files
│   ├── plan         # Feature planning & architecture prompt
│   ├── code-review  # Code review (security, resilience, correctness, consistency)
│   ├── critique     # Design critique prompt
│   └── fix          # Bug diagnosis & fix prompt
└── claude/
    └── skills/      # Claude Code skill definitions
        ├── plan/
        ├── code-review/
        ├── critique/
        ├── fix/
        ├── code-qa/
        ├── code-test/
        └── code-deploy/
```

## Setup

### Install Skills

Copy the skills into your Claude Code user skills directory:

```bash
cp -r claude/skills/* ~/.claude/skills/
```

Once copied, skills are available in any Claude Code session:

- `/plan` — Plan a solution design for a new feature or task
- `/code-review` — Code review for security, resilience, correctness and consistency
- `/critique` — Critique a design for assumptions, scale issues and engineering concerns
- `/fix [context]` — Diagnose and fix a bug with structured root-cause analysis
- `/code-qa [project]` — Run code quality checks (reads project COMMANDS.md)
- `/code-test [project]` — Run tests (reads project COMMANDS.md)
- `/code-deploy [project]` — Run code QA, then deploy via the project's deploy process (reads project COMMANDS.md)

### Project COMMANDS.md

The `code-qa` and `code-test` skills look for a `COMMANDS.md` file in the project root to find the commands to run. Both accept an optional project name argument — if omitted, they infer the project from conversation context. Example:

```markdown
# Commands

## Code QA

\```bash
cd /path/to/project/.server
sudo docker compose exec http composer cs-fix
sudo docker compose exec http composer phpstan
\```

## Code Tests

\```bash
cd /path/to/project/.server
sudo docker compose exec http composer ci-test
\```
```

## Tips

### Passwordless sudo for Docker commands

If your development workflow runs Docker commands via `sudo` (e.g. `sudo docker compose exec ...`), CLI tools like Claude Code will be blocked by the password prompt. You can allow specific Docker commands to run without a password by adding a sudoers rule.

Create a new sudoers file:

```bash
sudo visudo -f /etc/sudoers.d/docker-devops
```

Add the following line (replace `devops` with your username):

```
devops ALL=(ALL) NOPASSWD: /usr/bin/docker ps, /usr/bin/docker-compose, /usr/bin/docker compose *
```

This allows:
- `sudo docker ps` — list running containers
- `sudo docker-compose` — legacy compose commands
- `sudo docker compose *` — all modern compose subcommands (e.g. `exec`, `up`, `down`)

**Important:**
- Always use `visudo` to edit sudoers files — it validates syntax and prevents lockouts
- The file must have permissions `0440` (visudo handles this automatically)
- Only grant the minimum commands needed — avoid blanket `NOPASSWD: ALL`
- Changes take effect immediately, no restart required
