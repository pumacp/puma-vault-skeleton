---
title: "Quartz Publishing"
jd: "00.11"
para: Meta
type: guide
tags: [guide, quartz, publishing, website]
---

# 🌐 Publishing with Quartz 5

This repository ships **no Quartz configuration**. Quartz is a separate tool you install only if you want a website, which keeps the skeleton tool-agnostic.

> [!warning] Publish only what you mean to share
> Quartz publishes the notes in its content folder. Work from a copy that holds only public notes.

## What Quartz is
[Quartz](https://quartz.jzhao.xyz) (by **jackyzha0**) turns a folder of Markdown into a static website, preserving `[[wikilinks]]`, backlinks, and the graph view. Source: <https://github.com/jackyzha0/quartz>.

These steps were checked with Quartz 5.6. If they differ from what you see, follow the [official installation guide](https://quartz.jzhao.xyz/getting-started/installation).

## Steps
1. **Install prerequisites:** `git`, Node.js 22.22 or later, and npm 10.9.2 or later.
2. **Get Quartz**, in a folder outside your vault:
   ```bash
   git clone https://github.com/jackyzha0/quartz.git
   cd quartz
   npm install
   ```
3. **Create the site from a copy of your notes.** Replace the path and the address with your own, and leave out `https://`:
   ```bash
   npx quartz create --template obsidian --strategy copy --source /path/to/my-vault --baseUrl example.github.io/my-site
   ```
   Quartz uses `index.md` as the landing page, and this skeleton already provides one.
4. **Configure:** edit `quartz.config.yaml`, which the previous step created. Set `pageTitle`, and add what you want to leave out to the existing `ignorePatterns` list. Excluding the note templates also avoids warnings about their `{{date}}` placeholders:
   ```yaml
   ignorePatterns:
     - "00 - Meta/Templates/**"
     - "10 - Inbox/**"
   ```
   Links to excluded notes will not lead anywhere on the site. See the [configuration guide](https://quartz.jzhao.xyz/configuration).
5. **Preview locally:**
   ```bash
   npx quartz build --serve
   ```
   Open <http://localhost:8080>.
6. **Deploy:** publish the generated `public/` folder to GitHub Pages, Netlify, Cloudflare Pages, or any static host. See the [hosting guide](https://quartz.jzhao.xyz/hosting).

## Without installing Quartz
If your notes are already on GitHub, the [Quartz GitHub Action](https://quartz.jzhao.xyz/github-action) can build and publish them from your repository.

## Notes
- Keep authoring in Obsidian. With the `copy` strategy, copy your changes into Quartz's `content/` folder before rebuilding.
- `public/` is git-ignored in this repository.

## See also
[[Getting-Started]] · [[LLM Wiki]] · [[Diataxis]] · [[MOC Navigation]]
