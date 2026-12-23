![Meridian](images/meridian-hero.png)

# Meridian

Meridian is a file manager for the Mac with tabs, two panes, and list, icon, column and gallery views. It opens Markdown files as notes with wikilinks and backlinks, so an Obsidian vault is just another folder. It has an AI panel that works with your own key or Apple's on-device model, and by default it asks before it changes your files. Copies, moves, renames and trashes can be undone, and Meridian asks first before it deletes or replaces anything for good.

It's free. Website and a one-minute video: [meridianfiles.app](https://meridianfiles.app).

<p align="center">
  <a href="https://github.com/BioInfo/meridian-releases/releases/latest"><b>Download Meridian</b></a>
  &nbsp;·&nbsp; <a href="https://meridianfiles.app">Website</a>
  &nbsp;·&nbsp; <a href="#walkthrough">Walkthrough</a>
  &nbsp;·&nbsp; <a href="docs/getting-started.md">Docs</a>
  &nbsp;·&nbsp; <a href="docs/keyboard-shortcuts.md">Keyboard shortcuts</a>
  &nbsp;·&nbsp; <a href="https://github.com/BioInfo/meridian-releases/issues">Report a bug</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/stills/main-window-dark.png">
  <img alt="The Meridian window: sidebar, a project folder in list view, and the README rendered in the preview" src="media/stills/main-window-light.png">
</picture>

## Install

With [Homebrew](https://brew.sh):

```sh
brew install --cask bioinfo/tap/meridian
```

Or download it yourself:

1. Download the DMG from the [latest release](https://github.com/BioInfo/meridian-releases/releases/latest).
2. Open it and drag Meridian to Applications.
3. Open Meridian from Applications.

![Drag Meridian to Applications](images/install.png)

You need macOS 27 or later on an Apple silicon Mac. The app is signed with a Developer ID and notarized by Apple, so macOS opens it without a warning. Notarization is an automated malware check, not a review.

## Walkthrough

This takes about ten minutes. If you'd rather not touch your own files while you try it, the Welcome Tour makes a practice folder for you.

### 1. First launch

The Welcome Tour opens the first time. It has five short pages: what Meridian is, folder access, the command palette, a safe place to practice, and AI keys.

- **Folder access.** macOS keeps Mail, Messages and a few other folders closed until you give an app Full Disk Access. The tour asks once, and Not now is just as easy to press. Everything else works without it, and Help > Check Full Disk Access tests it again later.
- **Try it safely.** The tour makes a Tour folder with a few notes and files. Rename one, trash one, then press Command-Z and watch both come back.
- **Import from Finder.** If you've set up Finder's sidebar, Meridian offers once to bring your favorites over, and shows you what it'll import first.

You can skip the tour with Escape and open it again from the Help menu.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/stills/welcome-tour-dark.png">
  <img alt="The first page of the Welcome Tour" src="media/stills/welcome-tour-light.png" width="560">
</picture>

### 2. Tabs and two panes

Command-T opens a tab on the folder you're in, and Shift-Command-T brings back one you closed by mistake. Command-backslash splits the window into two panes. Tab moves between them, F5 copies the selection to the other pane, and F6 moves it.

Copies and moves run in the background, and a toast tells you what happened with an Undo button on it.

![Two panes: copy two invoices across with F5, then undo](media/clips/two-panes-copy-undo.gif)

### 3. Views

Command-1 to Command-4 switch between list, icons, columns and gallery, and each folder remembers the view you picked. Space opens Quick Look. Command-Shift-period shows hidden files in this folder.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/stills/views-columns-dark.png">
  <img alt="Column view on a notes folder with the daily note in the preview" src="media/stills/views-columns-light.png">
</picture>

### 4. Notes, wikilinks and backlinks

Open a folder of Markdown files, or your Obsidian vault. Select a note and it renders in the preview: callouts, task lists you can tick, Mermaid diagrams and math. Switch to Edit to change the text, and Command-S saves plain Markdown.

Type `[[` in the editor and Meridian suggests notes to link. A link to a note that doesn't exist yet is marked so you can spot it. Option-Command-L shows what the note links to and what links back to it, plus notes that mention it without a link, which you can link in one click.

Rename a note and Meridian fixes every link that points to it. Command-Z puts back the name and the links.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/stills/markdown-preview-dark.png">
  <img alt="A note rendered with a callout, a Gantt chart, a task list and wikilinks" src="media/stills/markdown-preview-light.png">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/stills/backlinks-dark.png">
  <img alt="The Links list for a note: outgoing links, backlinks and unlinked mentions" src="media/stills/backlinks-light.png">
</picture>

More in [Markdown notes](docs/markdown-notes.md).

### 5. The AI panel

First pick a provider in Settings > AI Keys. You can add a key for Anthropic, OpenAI, OpenRouter or any endpoint that speaks the OpenAI format, or use Apple's on-device model, which needs no key and sends nothing the AI reads off your Mac. Keys go in the macOS Keychain.

Select some files and press Shift-Command-A. Ask something like "Which of these are invoices?" and the panel lists each step the AI takes, so you can see what it read. The line under the prompt shows the model and what the call should cost before you send it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/stills/ai-ask-dark.png">
  <img alt="The AI panel answering which of the selected files are invoices" src="media/stills/ai-ask-light.png">
</picture>

### 6. Approve before anything changes

Ask the AI to change files, say "Tidy this folder by type", and you get a plan. By default nothing moves until you press Apply. Edits to a text file show up as a diff first. An AI move to the Trash always asks, and in Settings > AI Keys you can choose when the rest asks: always, from 2 files, or from 50 files.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/stills/ai-plan-dark.png">
  <img alt="An AI plan to make two folders and move five files, waiting for Apply" src="media/stills/ai-plan-light.png">
</picture>

![The AI plans a tidy-up, the plan is applied, then undone](media/clips/ai-plan-approve.gif)

The replies in these pictures are examples from a scripted demo run.

### 7. Undo

Copies, moves, renames and trashes go through one undo system, yours and the AI's. Command-Z takes back the last change and Shift-Command-Z does it again. Edit > Recent Operations lists earlier ones, and you can undo any of them. A few things can't be undone: Empty Trash and Delete Immediately, replacing a file that's already there, trashing on a disk that has no Trash, and saving over a very large file. Meridian shows you a plan and waits for your approval before each of those. Undo isn't a backup, so keep backups.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/stills/copy-undo-toast-dark.png">
  <img alt="The Undo toast after copying two files" src="media/stills/copy-undo-toast-light.png">
</picture>

### 8. Find things

Command-K opens the command palette. Every command is in it, with its key beside it.

Command-F searches names in this folder and everything under it, and Shift-Command-F searches the text inside files. The search box can also take a plain sentence like "PDFs from last month" and have your AI provider turn it into a search. Search by meaning finds notes by what they're about, and it runs on your Mac. Shift-Command-G jumps to a folder by name, and Command-L lets you type a path.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/stills/command-palette-dark.png">
  <img alt="The command palette with Split View at the top" src="media/stills/command-palette-light.png">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/stills/search-contents-dark.png">
  <img alt="Contents search finding a note by a phrase inside it" src="media/stills/search-contents-light.png">
</picture>

### Also in the box

Finder tags, iCloud Drive and other cloud folders, network shares (SMB, NFS, WebDAV and read-only FTP), a Drop Shelf for gathering files, folder compare and sync, themes, and a Commander key preset if your hands know Total Commander. You can also have many apps' Show in Finder open Meridian. It also connects to S3 buckets, and to SFTP servers for browsing and copying files to your Mac.

## Requirements

- macOS 27 or later
- An Apple silicon Mac
- For the on-device AI model: Apple Intelligence turned on

## Updates

Meridian checks this repo for new versions and asks before it installs one. You can also choose Check for Updates in the Meridian menu. Updates are signed, and Meridian checks the signature before it installs. If you installed with Homebrew, let Meridian do its own updates: `brew upgrade` skips apps that update themselves.

## AI keys and privacy

Meridian has no account and no AI service of its own. Nothing from your files goes to an AI provider until you add a key and ask it something. When you do, what the AI reads to answer you goes to that provider, and the provider bills you directly. With Apple's on-device model, Meridian sends nothing the AI reads off your Mac, and there's no cost.

Images only go to a provider if you turn on Send images in Settings > AI Keys. Chat history is saved on your Mac as text: your messages and the AI's replies. Keys and the raw files the AI read aren't saved, but a reply can quote or describe them. [PRIVACY.md](PRIVACY.md) lists what Meridian sends and where.

## Reporting a problem

Choose Help > Report a Problem. It gathers the app and macOS versions, the log and any crash reports into a zip. Meridian removes the keys, names and file names it can find, and shows you every file so you can check before you attach anything. Then it opens a new issue here in your browser for you to fill in. Nothing gets sent for you.

You can also [open an issue](https://github.com/BioInfo/meridian-releases/issues) yourself. Try Check for Updates first, since the bug may already be fixed.

## Docs

- [Getting started](docs/getting-started.md)
- [Keyboard shortcuts](docs/keyboard-shortcuts.md)
- [The AI panel](docs/ai-panel.md)
- [Markdown notes](docs/markdown-notes.md)
- [Servers](docs/servers.md)
- [FAQ](docs/faq.md)

The same help, with Try it buttons, is in the app under Help.

## License

Meridian is free. The source isn't public. This repo holds the downloads, the update feed and the docs. Use of the app is covered by [LICENSE.md](LICENSE.md).

© 2026 J&S Group, LLC
