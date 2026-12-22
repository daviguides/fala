# Fala - Claude Code Project Instructions

## Project Overview

**Fala** provides multi-channel communication drafting for Claude Code.

**Purpose**: Plugin that handles drafting messages, one-pagers, and any content the user will send to someone else. Detects the target channel (WhatsApp, Slack, email) and produces a local HTML file with complete template, copy button, and text in the channel's native format.

---

## Structure

```
fala/
├── fala/                     # BUNDLE (installed to ~/.claude/fala)
│   ├── spec/
│   │   └── communication/    # Drafting rules, AI tells, channel detection
│   ├── context/
│   │   ├── guides/           # Channel-specific format rules
│   │   ├── examples/         # Real communication failures
│   │   └── templates/        # Complete HTML templates per channel
│   └── prompts/
├── skills/
│   └── load/                 # Load communication principles
├── commands/
│   └── load.md
└── .claude-plugin/
    └── plugin.json
```

---

## Channels

| Channel | Template | Copy Method | Format |
|---------|----------|-------------|--------|
| WhatsApp | `templates/whatsapp.html` | Plain text from hidden textarea | `*bold*`, `•` bullets, newlines |
| Slack | `templates/slack.html` (Slack conversation preview) | Rich text from rendered HTML | `<b>`, `<i>`, `<blockquote>`, `<br><br>`, `<ul><li>` |
| Email | `templates/email.html` | HTML with inline styles | `<table>`, inline `style="..."` |
| Slack via API/CLI | none (sent directly) | n/a | mrkdwn: `*bold*`, `•` bullets, no HTML |

---

## Skills

| Skill | Trigger | Purpose |
|-------|---------|---------|
| `/fala:load` | "email", "e-mail", "mensagem para", "whatsapp", "slack", "rascunho", "redigir" | MANDATORY before any draft for a third party; loads specs and templates |

---

## Relationship with Other Plugins

- **Pragma**: Fala extracts the communication/drafting responsibility from Pragma. Pragma keeps delegation, persistence, and anti-waste.
- **Arche**: Behavioral principles (mode detection). Fala handles communication mechanics, not modes.

---

## Core Principle

Every draft sounds like the user wrote it. No AI tells, no invented decisions, right format for the right channel.

---

## Development Notes

- **Size constraint**: Keep total under 50KB
- **No em-dashes**: Use commas, periods, or parentheses
- **Evidence-based**: Every rule traces to a real session failure
- **Templates**: Must be COMPLETE, working HTML files, not code snippets

---

## Releasing — mandatory workflow

Every plugin modification MUST follow this sequence. No exceptions.

### 1. Bump version

Patch for fixes/tweaks, minor for new skills or behavioral changes:

```bash
# From gradients/fala/
# Edit .claude-plugin/plugin.json version field
# Also update install.sh header if it shows a version
```

### 2. Commit and push

```bash
git add -A && git commit -m "bump: vX.Y.Z — <what changed>"
git tag -a vX.Y.Z -m "<what changed>"
git push && git push origin vX.Y.Z
```

### 3. Run install.sh

```bash
~/work/sources/continuum/gradients/fala/install.sh
```

Note: install.sh clones from the GitHub remote (not local source), so
the push in step 2 must land before running it.

### 4. Verify the cache matches the release

install.sh refreshes the marketplace (`claude plugin marketplace update daviguides`),
runs `claude plugin update` (`install` the first time), and exits non-zero unless
`installed_plugins.json` records the released version and commit. Confirm independently:

```bash
claude plugin list | grep -A1 "fala@daviguides"    # Version: X.Y.Z
python3 -c "import json,os; print(json.load(open(os.path.expanduser('~/.claude/plugins/installed_plugins.json')))['plugins']['fala@daviguides'][0]['gitCommitSha'])"
git rev-parse "vX.Y.Z^{commit}"                        # must match the sha above
```

Do NOT report done while version or commit differ.

# Compare installed vs source timestamps
diff <(ls -lR ~/.claude/fala/skills/) <(ls -lR skills/)

# Check cache version matches
ls ~/.claude/plugins/cache/daviguides/fala/

# If stale, nuke cache and reinstall
rm -rf ~/.claude/plugins/cache/daviguides/fala/
rm -rf ~/.claude/fala/
./install.sh
```

Do NOT move to the next task with a stale cache — the session will
load outdated skills silently.
