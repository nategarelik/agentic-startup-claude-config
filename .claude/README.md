# The Agentic Startup - Configuration Directory

This directory contains the core configuration for The Agentic Startup Claude Code system.

## Directory Structure

```
.claude/
├── CLAUDE.md                    # Main configuration file (Claude reads this)
├── README.md                    # This file
├── agents/                      # Specialized agent definitions
│   ├── opus-planner.md         # Complex planning with Opus 4.1
│   ├── config-maintainer.md    # Config management and evolution
│   ├── unity-builder.md        # Unity development specialist
│   ├── researcher.md           # Research and domain analysis
│   └── life-ops.md             # Email/calendar management
├── policies/                    # Permission and security policies
│   ├── permissions.json        # Auto-approve + deny-list rules
│   └── security.json           # MCP integration and security
├── commands/                    # Custom command definitions
└── state/                       # Runtime state (gitignored)
    ├── artifacts/              # Offloaded bulky content
    ├── thinking/               # Extended thinking outputs
    ├── summaries/              # Content summaries
    └── checkpoints/            # Recovery points
```

## Key Files

### CLAUDE.md
The main configuration file that Claude Code reads. Contains:
- Development methodology
- 11 role archetypes
- 5 specialized subagents
- Commands and workflows
- Safety policies
- Model routing

### agents/
Specialized agent definitions for:
- **opus-planner.md**: Complex planning (complexity > 8)
- **config-maintainer.md**: Configuration management
- **unity-builder.md**: Unity game development
- **researcher.md**: Research and analysis
- **life-ops.md**: Email/calendar operations

### policies/
Permission and security framework:
- **permissions.json**: What operations are auto-approved, require approval, or are denied
- **security.json**: MCP integration, OAuth, secrets detection, audit logging

### state/
Runtime artifacts (not committed to git):
- **artifacts/**: Bulky content offloaded from context
- **thinking/**: Extended thinking outputs for auditing
- **summaries/**: Summarized artifacts
- **checkpoints/**: Recovery points for long tasks

## Usage

### Installation

Copy this entire `.claude/` directory to your home directory:

```bash
cp -r .claude/* ~/.claude/
```

Or symlink for development:

```bash
ln -s $(pwd)/.claude/CLAUDE.md ~/.claude/CLAUDE.md
```

### Verification

Check that Claude Code can read the configuration:

```bash
ls ~/.claude/CLAUDE.md
```

### Customization

1. **Edit permissions**: Modify `.claude/policies/permissions.json`
2. **Configure security**: Update `.claude/policies/security.json`
3. **Add custom agents**: Create new files in `.claude/agents/`
4. **Define commands**: Add custom commands in `.claude/commands/`

## Safety Notes

### State Directory
The `state/` directory is **gitignored** and contains:
- Temporary artifacts
- Thinking outputs
- Checkpoints
- Sensitive data

**Never commit `state/` to version control!**

### Security Configuration
The `security.json` file may contain:
- OAuth client IDs (OK to commit)
- OAuth secrets (use environment variables!)
- API tokens (store in `.claude/user-config.json`, gitignored)

**Never commit secrets or tokens!**

## Updating

### Pull Latest Changes

```bash
cd ~/.claude
git pull origin main
```

### Backup Before Update

```bash
cp -r ~/.claude ~/.claude-backup-$(date +%Y%m%d)
```

## Troubleshooting

### Commands Not Working
Check that `CLAUDE.md` is in the correct location:
```bash
ls -la ~/.claude/CLAUDE.md
```

### Permissions Issues
Verify file permissions:
```bash
chmod -R 755 ~/.claude
```

### State Directory Growing Too Large
Clean old artifacts:
```bash
rm -rf ~/.claude/state/artifacts/*
rm -rf ~/.claude/state/checkpoints/*
```

## Learn More

- [Main README](../README.md)
- [Installation Guide](../docs/guides/INSTALLATION.md)
- [Quick Start](../docs/guides/QUICKSTART.md)
- [Agent Documentation](../docs/agents/)

---

Part of [The Agentic Startup](https://github.com/nategarelik/agentic-startup-claude-config)