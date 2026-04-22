# vault-skills

Claude Code skills for Obsidian vault management.

A collection of agent skills that bridge your terminal and your Obsidian vault — ingesting notes, decisions, and knowledge into the right place, automatically.

---

## Skills

### brain-sync

A PKM ingestion agent that understands your vault structure and decides whether to update an existing note or create a new one — keeping your knowledge base consolidated and clean.

**Key features:**
- **Update vs Create**: Finds the right host file before creating a new one
- **Multi-vault support**: Switch between Work, Personal, or any other vault using aliases
- **Auto-generation**: On first run, explores your vault and generates a tailored configuration
- **Privacy first**: All processing happens locally — your vault paths and notes never leave your machine

---

## Installation

### Requirements
- [Claude Code](https://claude.ai/code) CLI installed

### Install

```bash
claude install github:marianamohr/vault-skills
```

### Manual install (global)

```bash
git clone https://github.com/marianamohr/vault-skills.git ~/.claude/skills/vault-skills
```

---

## Usage

Once installed, invoke the skill from any Claude Code session:

```
/brain-sync save my notes from today's meeting
```

**First run**: The skill will ask for your vault path, explore its structure, and generate a `brain-map` config file automatically. This only happens once per vault.

**Multi-vault**: If you have more than one vault, the skill generates a separate map for each. You can switch by referencing the vault name:

```
/brain-sync save this to my work vault
```

---

## Configuration

User config files live in `~/.claude/skills/brain-sync/config/` (gitignored). They are generated automatically and never committed to this repo. To reset a vault map, delete the corresponding `brain-map-<alias>.md` file.

---

## Contributing

Pull requests welcome. Direct pushes to `main` are disabled — open a PR and request a review.

## License

MIT
