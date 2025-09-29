# Installation Guide

Complete guide to installing and configuring The Agentic Startup for Claude Code.

## Prerequisites

- Claude Code CLI installed
- Git installed
- GitHub account (for GitHub Copilot integration)
- Basic command line knowledge

## Installation Methods

### Method 1: Direct Clone (Recommended)

```bash
# Navigate to your Claude config directory
cd ~/.claude

# Clone the repository
git clone https://github.com/nategarelik/agentic-startup-claude-config .

# Verify installation
ls CLAUDE.md
```

### Method 2: Manual Copy

```bash
# Clone to a temporary location
git clone https://github.com/nategarelik/agentic-startup-claude-config ~/temp-agentic

# Copy to Claude config directory
cp -r ~/temp-agentic/.claude/* ~/.claude/

# Clean up
rm -rf ~/temp-agentic

# Verify installation
ls ~/.claude/CLAUDE.md
```

### Method 3: Symlink (Advanced)

```bash
# Clone the repository
git clone https://github.com/nategarelik/agentic-startup-claude-config ~/agentic-startup

# Create symlink
ln -s ~/agentic-startup/.claude/CLAUDE.md ~/.claude/CLAUDE.md
ln -s ~/agentic-startup/.claude/agents ~/.claude/agents
ln -s ~/agentic-startup/.claude/policies ~/.claude/policies

# Verify installation
ls -la ~/.claude/
```

## Configuration

### 1. Basic Configuration

The default configuration works out of the box. No changes needed!

### 2. GitHub Copilot Integration (Optional)

To enable full GitHub Copilot integration:

```bash
# Install GitHub Copilot CLI extension
gh extension install github/gh-copilot

# Authenticate
gh auth login

# Test it works
gh copilot suggest "hello world script"
```

### 3. MCP Integration for Life-Ops (Optional)

To enable email and calendar management:

1. Install MCP servers:
```bash
npm install -g @modelcontextprotocol/server-gmail
npm install -g @modelcontextprotocol/server-google-calendar
```

2. Configure OAuth:
- Follow MCP setup guides for Gmail and Google Calendar
- Store OAuth tokens in `.claude/user-config.json` (gitignored)

3. Update `.claude/policies/security.json` with your tokens

### 4. Unity Builder Configuration (Optional)

If you're doing Unity development:

1. Ensure Unity is installed
2. Configure Unity path in your environment
3. Install Unity Test Framework in your project

## Verification

### Test Basic Commands

```bash
# Open Claude Code and test commands
/s:specify "test feature"
status
```

### Test Agent Delegation

```bash
"Chief: Assess the complexity of building a REST API"
"Analyst: Research authentication solutions"
```

### Test GitHub Copilot Integration

```bash
# In Claude Code or terminal
gh copilot suggest "create a Node.js Express server"
```

## Directory Structure After Installation

```
~/.claude/
├── CLAUDE.md                        # Main configuration (you're using it!)
├── agents/                          # Specialized agents
│   ├── opus-planner.md
│   ├── config-maintainer.md
│   ├── unity-builder.md
│   ├── researcher.md
│   └── life-ops.md
├── policies/                        # Permission and security
│   ├── permissions.json
│   └── security.json
├── commands/                        # Custom commands
├── state/                           # Runtime state (auto-created)
│   ├── artifacts/
│   ├── thinking/
│   ├── summaries/
│   └── checkpoints/
└── README.md                        # Quick reference
```

## Troubleshooting

### Issue: Commands not recognized

**Solution**: Verify CLAUDE.md is in the correct location:
```bash
ls ~/.claude/CLAUDE.md
```

### Issue: GitHub Copilot not working

**Solution**: Install and authenticate:
```bash
gh extension install github/gh-copilot
gh auth login
```

### Issue: Permission denied errors

**Solution**: Check file permissions:
```bash
chmod -R 755 ~/.claude
```

### Issue: Agents not delegating correctly

**Solution**: Verify agent files exist:
```bash
ls ~/.claude/agents/
```

## Updating

### Update to Latest Version

```bash
cd ~/.claude
git pull origin main
```

### Backup Before Update

```bash
# Backup current config
cp -r ~/.claude ~/.claude-backup-$(date +%Y%m%d)

# Update
git pull origin main
```

## Uninstallation

To remove The Agentic Startup:

```bash
# Backup first (optional)
cp -r ~/.claude ~/.claude-backup

# Remove configuration
rm -rf ~/.claude/*

# Or restore default
mv ~/.claude ~/.claude-agentic-backup
```

## Next Steps

- Read [Quick Start Guide](QUICKSTART.md)
- Explore [Command Reference](../commands/COMMANDS.md)
- Check out [Example Workflows](../../examples/)
- Join the community discussions

## Support

- Issues: [GitHub Issues](https://github.com/nategarelik/agentic-startup-claude-config/issues)
- Discussions: [GitHub Discussions](https://github.com/nategarelik/agentic-startup-claude-config/discussions)
- Documentation: [docs/](../)

---

Need help? Open an issue on GitHub!