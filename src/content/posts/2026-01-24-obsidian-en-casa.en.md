---
title: "Personal Knowledge Management"
date: "2026-01-24"
draft: false
categories: ["productivity"]
tags: ["documentation", "kiss", "pkm", "markdown", "obsidian", "nextcloud", "wireguard", "webdav", "homelab"]
cover:
  image: "/img/posts/logo-pkm.svg"
  hidden: true
---

<img src="/img/posts/logo-pkm.svg" alt="PKM Logo" width="150px" height="150px" style="float:left; padding-right:25px" />

Personal Knowledge Management (PKM) is a challenge. I've been taking notes for years, accumulating ideas, notes, meeting notes. I've tried everything: paper, loose files, Evernote, Notes.app, Craft, Standard Notes and Notion. They all promised to be "the definitive one." None of them were.

The problem isn't the application, it's the **model**. When your notes live in a proprietary format, on someone else's servers, you're renting your knowledge. And one day the company shuts down, raises prices, or you simply decide to switch... and you discover that migrating is hell.

<br clear="left"/>
<!--more-->

## The Notion case

Notion was exciting. Database, views, templates, collaboration. But it has a fundamental problem: **your data is theirs**. You don't have files, you have "blocks" in their cloud. Exporting to Markdown produces a Frankenstein full of IDs and broken links. If Notion disappears tomorrow, your years of knowledge become hard-to-recover digital garbage.

It's not just Notion. Any app that:

- Saves in a proprietary format
- Requires internet to access
- Doesn't let you export cleanly

...is holding you hostage. And the ransom is your time and frustration when you want to leave.

## The philosophy: Markdown + local files

My solution is to go back to basics: **text files on my disk**. Sounds old-fashioned, but it's liberating:

| Note characteristics | Proprietary apps | Local Markdown |
| --- | --- | --- |
| Format | Proprietary, opaque | Plain text, universal |
| Location | Their cloud | Your disk |
| Dependency | Requires their app | Any editor |
| Migration | Painful or impossible | Copy the folder |
| Search | Only with their app | You can use anything: VSCode, Obsidian... |
| Apply AI | Depends on their features | Use any AI, just point it to your folder |

A `.md` file from today will be openable in 50 years.

## Why Obsidian

[Obsidian](https://obsidian.md/) is not a notes app, it's an **editor + searcher** on top of your Markdown folder. The difference is crucial:

- **Your files first**: Obsidian works on your folder. If you uninstall it, your notes are still there.
- **Powerful search**: Indexes everything in `.obsidian/` for instant searches.
- **Bidirectional links**: Connect ideas with `[[wikilinks]]` or normal links.
- **Plugins**: Dataview, templates, canvas, diagrams...
- **Cross-platform**: macOS, Windows, Linux, iOS, Android.

And the best part: I can open the same folder with VSCode, Typora or any AI CLI. Obsidian is my primary interface, not my jailer.

## Synchronization: the options

You need the folder synchronized between devices. There are three paths:

### Option 1: Obsidian Sync (recommended to start)

The official solution. Works perfectly, no configuration needed, E2E encryption. If you value your time more than money, it's the best option.

### Option 2: Cloud Storage providers

You can sync the folder with your favorite cloud service:

| Service | Works on desktop | Works on iOS |
| --- | --- | --- |
| iCloud | Yes | Yes (native) |
| Google Drive | Yes | With limitations |
| Dropbox | Yes | With plugin |
| OneDrive | Yes | With plugin |

**Warning**: some have conflict or slow sync issues. Research before committing.

### Option 3: Self-hosted (my current setup)

If you have a server at home (NAS, Raspberry Pi, etc.), you can set up your own cloud. This is what I use: **Nextcloud + WireGuard**. More initial work, total control. I detail it below.

## Basic installation

### Desktop (macOS / Windows / Linux)

1. Download [Obsidian](https://obsidian.md/)
2. **Open folder as vault** → select your notes folder (or create a new one)

<div class="image-box">
  <img src="/img/posts/2026-01-24-obsidian-02.png" alt="Obsidian: open directory as vault" width="450px" />
  <div class="image-caption">As simple as opening a folder.</div>
</div>

If the folder doesn't have `.obsidian/`, it creates it automatically to store configuration and indexes.

### Recommended configuration

- **Editor**
  - Spellcheck: On
  - Spellcheck languages: as needed
- **Files and Links**
  - Automatically update internal links: On
  - Default location for new notes: Same folder as current file
  - New link format: Relative path to file
  - Default location for new attachments: In subfolder under current folder (`assets`)
- **Sync**
  - According to your chosen option

### iOS and Android

**With Obsidian Sync**: install the app, log in, done.

**With iCloud**: on iOS it works natively if your vault is in iCloud Drive.

**With other providers**: you need the [Remotely Save](https://github.com/remotely-save/remotely-save) plugin, which supports WebDAV, S3, Dropbox and OneDrive. More details in the home setup section.

## Home setup: Nextcloud + WireGuard

This section is for tech-savvy folks who want total control. If you prefer simplicity, use Obsidian Sync and skip this.

### The architecture

<div class="image-box">
  <img src="/img/posts/2026-01-24-obsidian-01.png" alt="Home Obsidian architecture" width="700px" />
  <div class="image-caption">My setup: Nextcloud at home + WireGuard for remote access.</div>
</div>

- **Nextcloud**: self-hosted file server, syncs between all clients
- **WireGuard**: lightweight VPN for accessing from outside the house

### Desktop with Nextcloud

1. Install the [Nextcloud client](https://nextcloud.com/install/#install-clients)
2. Configure your account and sync the vault folder
3. In Obsidian: **Open folder as vault** → the synced folder

Verify it syncs both ways: create a test note, wait to see it on another device, delete it.

### iOS with Nextcloud

Here's the trick. Obsidian iOS doesn't support "Open folder as vault" due to system restrictions. The solution is the **Remotely Save** plugin:

1. Install Obsidian on iOS
2. **Create a local vault** (I call it "Notas")
3. Install the **Remotely Save** plugin (Settings → Community Plugins)
4. Configure WebDAV:
   - Server: `https://nextcloud.tu-dominio/remote.php/dav/files/USUARIO/RUTA/AL/VAULT`
   - User: `USUARIO`
   - Password: `<application password>`
5. Launch manual sync when needed

{{< admonition "warn" "Security" >}}
**Do not use your main Nextcloud password** for WebDAV. Create a specific **application password** (Settings → Security) for this.
{{< /admonition >}}

{{< admonition "tip" "Practical tip" >}}
Back up the vault on desktop before playing with mobile synchronization.
{{< /admonition >}}

### `workspace.json` conflicts

Obsidian stores which panes and tabs you have open in `.obsidian/workspace.json`, and rewrites it every time you touch the interface (on mobile it's `.obsidian/workspace-mobile.json`). With Obsidian open on two computers, that file gets edited on both at once, and the Nextcloud client starts creating `workspace (conflicted copy YYYY-MM-DD HHMMSS).json` copies and asking you to resolve the conflict. I got four in a row one morning; no note was affected, but it's noise.

It's per-machine interface state, not content, so there's no point in syncing it:

- **Desktop, on every computer running the Nextcloud client**: Settings → Advanced → **Edit Ignored Files** → Add `RUTA/AL/VAULT/.obsidian/workspace.json` and `RUTA/AL/VAULT/.obsidian/workspace-mobile.json` → check **Allow Deletion** → OK. `RUTA/AL/VAULT` is the vault's path inside the folder Nextcloud syncs; if the vault is the sync root itself, it's just `.obsidian/workspace.json`. For example, if Nextcloud syncs `~/Nextcloud` and the vault lives in `~/Nextcloud/Documentos/Obsidian/MiVault`, the pattern is `Documentos/Obsidian/MiVault/.obsidian/workspace.json`. It starts there because the client matches any pattern containing `/` against the root of the synced folder, not the vault: a bare `.obsidian/workspace.json` won't do if the vault lives in a subfolder. Plain `workspace.json` also works, but it ignores every file with that name across everything you sync. The client reloads the list without a restart, and each machine keeps its own pane layout. You'll know it works when you move a pane on one computer and the other one no longer copies the layout.
- **iOS with Remotely Save**: the exclusion filter uses regular expressions, not wildcards. `^\.obsidian/workspace` covers both files.
- **If you already have a conflicted copy**, resolve it by keeping the server version.
- **If you keep the vault in git**, add `.obsidian/workspace*.json` to `.gitignore`.

### An idle phone can bring deleted notes back

An iPad that hadn't opened Obsidian in weeks synced with Remotely Save and uploaded to the server 14 notes I had deleted or renamed on the computers. Nextcloud then handed them out to every device. It didn't overwrite any live note, it only added the old ones, but suddenly I had duplicates and notes I thought were dead.

The fix was simple: delete them again on the desktop. Nextcloud propagated the deletion to the server and, on the next sync, Remotely Save removed them from the iPad too.

- **Before any serious deleting or renaming, sync every phone and tablet.** That way none of them keeps an old copy it later pushes back to the server.
- **If a device has been idle for a long time**, it's safer to delete its local vault and download it again from the server than to sync it as is.
- **If you keep the vault in git**, a resurrected note shows up as a new file at a path git has already seen deleted. You can spot them with `git log --no-renames --diff-filter=D --name-only`; without `--no-renames`, renamed files slip through.

### WireGuard for remote access

WireGuard lets you connect to your home network from anywhere. You bring up the VPN and access Nextcloud as if you were on the couch. Configuring it is outside the scope of this post, but it's relatively straightforward if you already have a home server.

## Organizing your vault

Before creating 500 notes, **stop and think**. Decide your folder structure, naming conventions, and whether you'll use MOCs (Map of Content). Migrating later is tedious.

An example structure:

```text
Notas/
├── .obsidian/             # Obsidian config (don't touch)
├── .vscode/               # If you use VSCode in parallel
├── .claude/               # If you use Claude Code
├── :
└── Priv/                  # My notes, organized in pillars
    ├── Personal/
    │   ├── 00.Personal.md           # Domain MOC
    │   ├── Casa/
    │   │   ├── 00.Casa.md           # Subdomain MOC
    │   │   └── 2026/
    │   │       ├── 00.2026.Casa.md  # Year MOC
    │   │       └── Antenista.md     # Note
    │   └── :
    ├── Trabajo/
    │   ├── :
    └── :
```

The `00.*.md` files are MOCs that link to the content in that section. With the Dataview plugin they can auto-generate lists of child notes.

## Maintenance and normalization

### Consistent indentation

If you edit from multiple editors, standardize indentation. I use 4 spaces:

- **In Obsidian**: Settings → Editor → Use tabs: Off, Tab size: 4

### Linting with markdownlint

To keep the Markdown clean I use `markdownlint-cli2` and `prettier`, but **without installing anything globally**. With `pnpm dlx` they're downloaded on the fly and cached:

```bash
pnpm dlx markdownlint-cli2@0.23.2 "**/*.md"          # check
pnpm dlx markdownlint-cli2@0.23.2 --fix "**/*.md"    # fix
```

Create `.markdownlint-cli2.jsonc` at the root:

```jsonc
{
  "ignores": [".obsidian/**", "Templates/**"],
  "config": {
    "MD007": { "indent": 4, "start_indented": false },
    "MD012": { "maximum": 1 },
    "MD013": false
  }
}
```

{{< admonition "warn" "Two traps that cost me time" >}}
**Don't put `"fix": true` in the config.** That file is discovered automatically on every run and also takes precedence over `--config`, so `true` makes *any* check rewrite files, and `false` means `--fix` never works. Leave the key out: without `--fix` it reports, with `--fix` it fixes.

**Pin the version.** `pnpm dlx markdownlint-cli2` without a version resolves to *latest*, so the same command ends up running different versions on each computer.

**If you add `prettier`, `tabWidth` must match `MD007.indent`**, or the two tools undo each other on every pass. And turn on `embeddedLanguageFormatting: "off"`, or prettier will also reindent your YAML frontmatter.
{{< /admonition >}}

## Using AI

If you have access to Claude Code, Gemini CLI, Cursor, Copilot or similar, you can apply AI directly on your vault. The advantage of having local files: any tool can open them.

### Two modes

- **Chat mode**: copy/paste into the web. Works, but it's slow.
- **Agentic mode**: give it access to the folder and let it work. The good one.

### Example with Claude Code

```bash
cd ~/ruta/a/tu/vault
claude
```

Once inside:

- "*Create a note about Docker Compose in the Trabajo folder*"
- "*Review the formatting of all notes*"
- "*Find orphan notes without incoming links*"
- "*Improve the writing in this note*"

### CLAUDE.md + rules + skills

The powerful part is **teaching it your system**. Everything lives in `.claude/`, which is the only thing I edit by hand:

```text
Notas/
├── .claude/
│   ├── CLAUDE.md          # Main instructions (~100 lines)
│   ├── rules/             # Rules loaded AUTOMATICALLY when certain files are touched
│   │   ├── doc-coding.md      # how a note is written
│   │   └── doc-frontmatter.md # frontmatter schema
│   ├── context/           # Documentation read on demand
│   ├── scripts/           # Shared library
│   └── skills/            # Custom commands
│       ├── creating-note/
│       ├── fixing-markdown/
│       └── finding-orphans/
├── .codex/  AGENTS.md     # generated from .claude/
└── .gemini/ GEMINI.md     # generated from .claude/
```

Three layers, and the distinction matters:

- **`CLAUDE.md`** is always loaded. Keep it short.
- **`rules/`** load *on their own* when the AI opens a file that matches their pattern. That way the formatting rules only take up context when it's touching a note.
- **`context/`** is only read when the task calls for it.

Skills are commands defined in `SKILL.md` files. Since their descriptions include the phrases I actually use, I just ask in plain Spanish:

```text
"créame una nota sobre Git worktrees en Developer"
→ Priv/Trabajo/Developer/2026/Git worktrees.md
  with parent, tags and date already correct
```

What has worked best for me: having skills **call scripts** instead of describing the algorithm in prose. A script that walks the hierarchy and returns JSON is deterministic; asking the AI to walk it every time isn't. And having them **fail instead of guessing**: if the subdomain doesn't exist or the filename isn't valid on Windows, error out explaining why. A note silently filed in the wrong place is worse than an error.

### One `.claude/`, several assistants

Codex and Gemini don't read `CLAUDE.md`, they read `AGENTS.md` and `GEMINI.md`. Instead of maintaining three copies, `.claude/` is the single source and a script generates the rest. It isn't copy and paste: Claude Code loads `.claude/rules/` automatically and the others don't, so the rules table is regenerated as *"before editing X, read Y"*. Copying it verbatim would be lying to them.

## Conclusion

My current stack:

- **Format**: Markdown in local files
- **Editor**: Obsidian (+ VSCode when I feel like it)
- **Sync**: Home Nextcloud (but Obsidian Sync is equally valid)
- **History**: git against a Forgejo at home, from a single computer
- **AI**: Claude Code, with the same configuration replicated to Codex and Gemini

About git: it doesn't replace Nextcloud, it does something Nextcloud can't. Nextcloud recovers files one at a time; git gives you back **the state before a whole operation**. When you ask an AI to rewrite 30 notes in one go, that difference matters.

Two warnings from experience:

- **Exclude `.git` from Nextcloud sync.** Otherwise Nextcloud syncs the repository itself while git is writing to it. In the desktop client: Settings → your account → ⋯ → Ignored Files Editor.
- **Only one computer runs git.** With the working tree already synced by Nextcloud, two machines committing on the same files is asking for trouble.

The important thing is that **my notes are mine**. Text files on my disk, that I can open with any tool, move anywhere, and that will still be readable in 50 years. Notion can't say the same.

## Useful links

| Notes | Sync | AI |
| --- | --- | --- |
| [Obsidian](https://obsidian.md/) | [Nextcloud](https://nextcloud.com/) | [Claude Code](https://docs.anthropic.com/en/docs/claude-code) |
| [Remotely Save Plugin](https://github.com/remotely-save/remotely-save) | [Nextcloud WebDAV](https://docs.nextcloud.com/server/latest/user_manual/en/files/access_webdav.html) | [Gemini CLI](https://github.com/google-gemini/gemini-cli) |
| | [WireGuard](https://www.wireguard.com/) | |
