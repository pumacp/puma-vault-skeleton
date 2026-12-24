---
id: Git-GitHub-Setup
title: "Git & GitHub Setup Guide"
type: meta
jd: "00.04"
para: Meta
tags: [meta, git, github, setup]
created: 2026-06-08
---

# ⚙️ Git & GitHub Setup

> Optional: sync your vault with GitHub for version control, backup, and sharing. Pairs with the **Obsidian Git** plugin (see [[Recommended-Plugins]]).

## One-time setup

### 1. Create an empty repository
Create it without a README, license, or `.gitignore`, because the vault already has them. Keep it **private** unless you intend to publish your notes.

```bash
gh repo create my-vault --private --description "My knowledge vault"
```

The GitHub web page works too.

### 2. Connect your vault
Run **one** of these from the vault root (the folder that contains `README.md`).

**If you cloned the skeleton**, `origin` already points to it. Point it to your own repository instead:

```bash
git remote set-url origin https://github.com/<your-username>/my-vault.git
git push -u origin main
```

**If you downloaded the ZIP**, there is no Git history yet, so create it:

```bash
git init -b main
git add .
git commit -m "chore: initial vault"
git remote add origin https://github.com/<your-username>/my-vault.git
git push -u origin main
```

### 3. Check the result
```bash
git remote -v    # both lines should show your repository
```

## Daily workflow
```bash
git pull                 # get changes from another device
git add -A
git commit -m "notes: $(date +%Y-%m-%d) — short description"
git push
```

The Obsidian Git plugin can automate this (auto-pull on startup, auto-commit on an interval).

## Commit message conventions (suggestion)
| Type | Example |
|------|---------|
| New note | `feat: add permanent note on X` |
| Edit | `update: refine note on Y` |
| Fix | `fix: repair broken link in a MOC` |

## Tips
- Tag milestones: `git tag -a v1.0 -m "first stable version" && git push origin --tags`.
- Add `.obsidian/workspace*` to the existing `.gitignore`, so window layout changes are not committed.
- Before making a repository public, review its whole history: deleted notes remain in earlier commits.

> [!danger] Irreversible
> `git checkout -- .` permanently discards uncommitted changes. Use only when sure.

## See also
[[Recommended-Plugins]] · [[Quartz-Publishing]] · [[MOC Meta]]
