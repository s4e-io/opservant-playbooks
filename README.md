# Opservant Playbooks

<p align="center">
  <a href="https://github.com/s4e-io/opservant-playbooks/releases"><img src="https://img.shields.io/github/v/release/s4e-io/opservant-playbooks?label=release&color=blue" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/s4e-io/opservant-playbooks" alt="License"></a>
  <a href="https://github.com/s4e-io/opservant-playbooks/actions/workflows/ci.yml"><img src="https://github.com/s4e-io/opservant-playbooks/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
</p>

<p align="center">
  <b>Community-driven security playbook library for <a href="https://github.com/s4e-io/opservant-spark">Opservant Spark</a>.</b><br>
  100+ playbooks covering hardening, information gathering, configuration, maintenance, and reboot across Linux, macOS, and Windows.
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> •
  <a href="#playbook-categories">Categories</a> •
  <a href="#playbook-format">Format</a> •
  <a href="#contributing">Contributing</a>
</p>

---

## What is this?

This repository is a curated library of **machine-readable security playbooks** in JSON format. Each playbook defines a set of tasks and actions that [**Opservant Spark**](https://github.com/s4e-io/opservant-spark) executes on target machines — from SSH hardening to Active Directory audits.

- **No code to install** — this is a data-only repository
- **Spark does the execution** — just point it at a playbook file
- **One file = one playbook** — filename equals the playbook slug

## Quick Start

### 1. Install Spark

```bash
git clone https://github.com/s4e-io/opservant-spark.git
cd opservant-spark && make spark
```

Or download a [prebuilt binary](https://github.com/s4e-io/opservant-spark/releases).

### 2. Clone playbooks

```bash
git clone https://github.com/s4e-io/opservant-playbooks.git
```

### 3. Run a playbook

```bash
./spark playbook --config config.yaml opservant-playbooks/hardening/linux/linux-ssh-hardening.json
```

Or run an entire category:

```bash
./spark playbook --config config.yaml --dir opservant-playbooks/information-gathering/linux/
```

## Playbook Categories

```
opservant-playbooks/
├── hardening/                  # Security hardening
│   ├── linux/
│   ├── macos/
│   └── windows/
├── information-gathering/      # System audits & inventory
│   ├── linux/
│   ├── macos/
│   └── windows/
│       └── active-directory/   # AD-specific queries
├── configuration/              # System configuration
│   ├── linux/
│   └── windows/
├── maintenance/                # Routine maintenance
│   ├── linux/
│   └── windows/
└── reboot/                     # Safe reboot procedures
    ├── linux/
    ├── macos/
    └── windows/
```

### Hardening
Playbooks that lock down system configurations — SSH, firewall rules, password policies, service disabling, and more.

### Information Gathering
Read-only playbooks that collect system inventory, audit configurations, list open ports, check user accounts, and query Active Directory.

### Configuration
Apply or modify system settings — DNS configuration, protocol management, network tuning.

### Maintenance
Routine operational tasks — log cleanup, package updates, temp file removal.

### Reboot
Safe, controlled reboot procedures for each platform.

## Playbook Format

Every playbook is a self-contained JSON file with this structure:

```json
{
  "slug": "linux-ssh-hardening",
  "name": "Harden SSH Configuration",
  "description": "Disables root login, enforces key-based auth, and restricts SSH access.",
  "risk_level": "medium",
  "risk_score": 5,
  "supported_os": ["linux"],
  "timeout_seconds": 120,
  "target_tags": ["hardening", "ssh", "linux"],
  "tasks": [
    {
      "slug": "linux-ssh-disable-root-login",
      "name": "Disable Root Login",
      "actions": [
        {
          "slug": "linux-ssh-set-permitrootlogin-no",
          "name": "Set PermitRootLogin no",
          "command": "sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config",
          "supported_os": ["linux"],
          "requires_admin": true,
          "risk_level": "medium",
          "rollback_command": "sed -i 's/^PermitRootLogin no/PermitRootLogin yes/' /etc/ssh/sshd_config"
        }
      ]
    }
  ]
}
```

### Required Fields

| Level | Fields |
|-------|--------|
| **Playbook** | `slug`, `name`, `tasks` |
| **Task** | `slug`, `name`, `actions` |
| **Action** | `slug`, `name`, `command` |

### Optional Fields

| Field | Level | Description |
|-------|-------|-------------|
| `description` | All | What this item does |
| `risk_level` | Playbook, Action | `low` · `medium` · `high` · `critical` |
| `risk_score` | Playbook | Integer `1–10` |
| `supported_os` | All | `linux` · `macos` · `darwin` · `windows` · `cross-platform` |
| `timeout_seconds` | All | Execution deadline in seconds |
| `target_tags` | Playbook | Descriptive labels for categorization |
| `requires_admin` | Action | Requires root/administrator privileges |
| `approval_required` | Action | Pauses for interactive human approval |
| `rollback_command` | Action | Command to revert the action on failure |
| `auto_revert_on_failure` | Playbook | Automatically run rollbacks when a task fails |
| `depends_on` | Task, Action | List of slugs that must succeed first |
| `variables` | Playbook, Task | Key-value pairs for `${var}` substitution |
| `working_dir` | Action | Working directory for command execution |
| `environment` | Action | Environment variables (`{"KEY": "value"}`) |

### Slug Convention

```
playbook:  {os}-{purpose}         →  linux-ssh-hardening
task:      {os}-{purpose}         →  linux-ssh-disable-root-login
action:    {os}-{purpose}         →  linux-ssh-set-permitrootlogin-no
```

The playbook `slug` **must match the filename** (without `.json`). This is enforced by CI.

## Contributing

We welcome new playbooks! See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide.

**Quick version:**

1. Fork the repository
2. Create a branch: `git checkout -b feat/your-playbook`
3. Add your playbook in the correct `category/os/` folder
4. Ensure `slug` matches the filename
5. Open a pull request

We use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
feat: add linux-nginx-rate-limiting playbook
fix: correct rollback command in linux-ssh-hardening
```

## Getting Help

- [GitHub Issues](https://github.com/s4e-io/opservant-playbooks/issues) — bug reports and playbook requests
- [Opservant Spark](https://github.com/s4e-io/opservant-spark) — the agent that runs these playbooks
- [Opservant](https://opservant.org/) — the full Opservant ecosystem

## License

Opservant Playbooks is licensed under the [GNU Affero General Public License v3.0](LICENSE).

---

<p align="center">
  Built by <a href="https://s4e.io">s4e.io</a>
</p>
