# Contributing to Opservant Playbooks

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/s4e-io/opservant-playbooks.git`
3. Create a branch: `git checkout -b feat/your-playbook`
4. Add or edit playbooks
5. Open a pull request against `main`

## Adding a New Playbook

1. Choose the right category: `hardening/`, `configuration/`, `information-gathering/`, `maintenance/`, `reboot/`
2. Choose the right OS subfolder: `linux/`, `macos/`, `windows/`
3. Name the file: `{os}-{purpose}.json` (e.g., `linux-ssh-hardening.json`)
4. Set `slug` to match the filename without `.json`

## Required Fields

Playbook level:

```json
{
  "slug": "linux-example",
  "name": "Example Playbook",
  "tasks": [...]
}
```

Task level:

```json
{
  "slug": "linux-example-task",
  "name": "Example Task",
  "actions": [...]
}
```

Action level:

```json
{
  "slug": "linux-example-action",
  "name": "Example Action",
  "command": "echo hello"
}
```

## Optional Fields

Playbook:

```json
{
  "description": "What this playbook does.",
  "risk_level": "low",
  "risk_score": 2,
  "supported_os": ["linux"],
  "timeout_seconds": 60,
  "target_tags": ["tag1", "tag2"],
  "human_in_the_loop": false,
  "auto_revert_on_failure": false,
  "variables": {},
  "notes": []
}
```

Task:

```json
{
  "description": "What this task does.",
  "supported_os": ["linux"],
  "timeout_seconds": 30,
  "depends_on": ["other-task-slug"],
  "variables": {}
}
```

Action:

```json
{
  "description": "What this action does.",
  "supported_os": ["linux"],
  "risk_level": "low",
  "timeout_seconds": 10,
  "requires_admin": false,
  "approval_required": false,
  "rollback_command": "echo rollback",
  "rollback_timeout_seconds": 60,
  "depends_on": ["other-action-slug"],
  "working_dir": "/tmp",
  "environment": {"KEY": "value"}
}
```

## Slug Convention

```
playbook: {os}-{purpose}        → linux-ssh-hardening
task:     {os}-{purpose}        → linux-ssh-disable-root-login
action:   {os}-{purpose}        → linux-ssh-set-permitrootlogin-no
```

Slugs must be globally unique across the repository.

## Field Rules

| Field | Rule |
|-------|------|
| `risk_level` | `low`, `medium`, `high`, or `critical` |
| `risk_score` | integer `1–10` |
| `supported_os` | `linux`, `macos`, `darwin`, `windows`, `cross-platform` |
| `timeout_seconds` | playbook-level timeout in seconds |
| `target_tags` | list of descriptive tags |

## Commit Messages

We use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
feat: add linux-nginx-rate-limiting playbook
fix: correct rollback command in linux-ssh-hardening
docs: update contributing guidelines
```

## Reporting Issues

Open a [GitHub Issue](https://github.com/s4e-io/opservant-playbooks/issues) with:
- OS and version
- Playbook name
- Expected vs actual behavior
