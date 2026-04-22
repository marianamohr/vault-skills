# 🧠 Claude Brain-Sync Skill

A professional data ingestion agent for **Claude Code** (CLI) designed to bridge the gap between your active terminal and your **Obsidian** vault. 

Unlike simple "note-takers," Brain-Sync uses **Directed Exploration** to understand your vault's structure and decides whether to update an existing file or create a new one, keeping your knowledge base consolidated and clean.

## ✨ Key Features

- **Semantic Update vs. Create**: Instead of cluttering your vault with thousands of tiny files, it finds the right "host" file and appends the information.
- **Zero Configuration**: If no map is found, the skill automatically explores your vault and generates a tailored configuration for you.
- **Multi-Vault Support**: Seamlessly switch between Work, Personal, or Project vaults using aliases.
- **STAR Method Ingestion**: Automatically formats technical achievements and PRs into the Situation-Task-Action-Result framework.
- **Privacy First**: All processing happens locally. Your vault paths and notes never leave your machine.

---

## 🛠️ Installation

### Global Installation (Recommended)
This allows you to use `brain-sync` in any project folder. 

1. **Clone this repository** to your preferred projects folder:
   ```bash
   git clone [https://github.com/your-username/brain-sync-skill.git](https://github.com/your-username/brain-sync-skill.git) ~/projects/brain-sync-skill
   ```

2. Create a Symbolic Link to Claude's global skills directory:

 ```bash
   git clone [https://github.com/your-username/brain-sync-skill.git](https://github.com/your-username/brain-sync-skill.git) ~/projects/brain-sync-skill
   ```