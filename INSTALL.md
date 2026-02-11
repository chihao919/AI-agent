# A-GEN Installation Guide

This file contains instructions for Claude Code to automatically install A-GEN and its dependencies.

## Automatic Installation

When the user says "幫我安裝" or "install this", follow these steps:

### Step 1: Check Dependencies

Check if the required skills from `tip` are installed:

```bash
# Check for vibe-coding-workflow.md
ls ~/.claude/skills/vibe-coding-workflow.md

# Check for security-check.md
ls ~/.claude/skills/security-check.md
```

### Step 2: Install Dependencies (if missing)

If the skills are not found, download them from the tip repository:

```bash
# Create skills directory if it doesn't exist
mkdir -p ~/.claude/skills

# Download vibe-coding-workflow.md
curl -o ~/.claude/skills/vibe-coding-workflow.md \
  https://raw.githubusercontent.com/chihao919/tip/main/skills/vibe-coding-workflow.md

# Download security-check.md
curl -o ~/.claude/skills/security-check.md \
  https://raw.githubusercontent.com/chihao919/tip/main/skills/security-check.md
```

### Step 3: Install A-GEN Skills

Copy A-GEN skills to the global skills directory:

```bash
# Copy boss-mode.md
cp skills/boss-mode.md ~/.claude/skills/

# Create roles directory
mkdir -p ~/.claude/skills/roles

# Copy all role definitions
cp skills/roles/*.md ~/.claude/skills/roles/
```

### Step 4: Verify Installation

```bash
# List all installed skills
ls -la ~/.claude/skills/
ls -la ~/.claude/skills/roles/
```

Expected output:
```
~/.claude/skills/
├── vibe-coding-workflow.md  (from tip)
├── security-check.md        (from tip)
├── boss-mode.md             (from A-GEN)
└── roles/
    ├── frontend.md
    ├── backend.md
    ├── tester.md
    ├── devops.md
    └── reviewer.md
```

### Step 5: Confirm Success

Tell the user:

```
✅ A-GEN 安裝完成！

已安裝的 skills：
- boss-mode.md（老闆模式）
- vibe-coding-workflow.md（開發流程）
- security-check.md（安全檢查）
- 5 個角色定義（frontend, backend, tester, devops, reviewer）

你現在可以使用 /boss 指令來啟動老闆模式！
```

## Manual Installation

If automatic installation fails, users can manually:

1. Clone the tip repository and copy skills:
   ```bash
   git clone https://github.com/chihao919/tip.git /tmp/tip
   cp /tmp/tip/skills/vibe-coding-workflow.md ~/.claude/skills/
   cp /tmp/tip/skills/security-check.md ~/.claude/skills/
   ```

2. Clone A-GEN and copy skills:
   ```bash
   git clone https://github.com/chihao919/AI-agent.git /tmp/AI-agent
   cp /tmp/AI-agent/skills/boss-mode.md ~/.claude/skills/
   cp -r /tmp/AI-agent/skills/roles ~/.claude/skills/
   ```

## Uninstallation

To remove A-GEN:

```bash
rm ~/.claude/skills/boss-mode.md
rm -rf ~/.claude/skills/roles
```

To also remove tip dependencies:

```bash
rm ~/.claude/skills/vibe-coding-workflow.md
rm ~/.claude/skills/security-check.md
```

## Troubleshooting

### Skills directory doesn't exist

```bash
mkdir -p ~/.claude/skills
```

### Permission denied

```bash
chmod 755 ~/.claude/skills
chmod 644 ~/.claude/skills/*.md
```

### curl not available

Use wget instead:
```bash
wget -O ~/.claude/skills/vibe-coding-workflow.md \
  https://raw.githubusercontent.com/chihao919/tip/main/skills/vibe-coding-workflow.md
```
