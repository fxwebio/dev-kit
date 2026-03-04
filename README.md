# dev-kit

A collection of reusable prompts and Claude Code skills for software development workflows.

## Structure

```
dev-kit/
├── prompt/          # Standalone prompt files
│   ├── plan         # Feature planning & architecture prompt
│   ├── review       # Code review (security, resilience, correctness, consistency)
│   └── critique     # Design critique prompt
└── claude/
    └── skills/      # Claude Code skill definitions
        ├── plan/
        ├── review/
        ├── critique/
        ├── run-code-qa/
        └── run-code-tests/
```

## Setup

### Install Skills

Copy the skills into your Claude Code user skills directory:

```bash
cp -r claude/skills/* ~/.claude/skills/
```

Once copied, skills are available in any Claude Code session:

- `/plan` — Run the planning prompt for a new feature or task
- `/review` — Code review for security, resilience, correctness and consistency
- `/critique` — Critique a design for assumptions, scale issues and engineering concerns
- `/run-code-qa` — Run code quality checks (reads project COMMANDS.md)
- `/run-code-tests` — Run tests (reads project COMMANDS.md)

### Project COMMANDS.md

The `run-code-qa` and `run-code-tests` skills look for a `COMMANDS.md` file in the project root to find the commands to run. Example:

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
