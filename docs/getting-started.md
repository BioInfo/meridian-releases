# Getting started

[README](../README.md) · **Getting started** · [Keyboard shortcuts](keyboard-shortcuts.md) · [AI panel](ai-panel.md) · [Markdown notes](markdown-notes.md) · [Servers](servers.md) · [FAQ](faq.md)

## Install

With [Homebrew](https://brew.sh):

```sh
brew install --cask bioinfo/tap/meridian
```

Or download it yourself:

1. Download the DMG from the [latest release](https://github.com/BioInfo/meridian-releases/releases/latest).
2. Open it and drag Meridian to Applications.
3. Open Meridian from Applications.

You need macOS 27 or later on an Apple silicon Mac.

## The Welcome Tour

The tour opens the first time you start Meridian. Escape skips it, and Help > Welcome Tour brings it back. It has five pages:

1. **Welcome.** What Meridian is. Take the tour or start right away.
2. **Folder access.** macOS keeps Mail, Messages and a few other folders closed until an app has Full Disk Access. You can allow it or press Not now. Everything else works without it.
3. **Command palette.** Press Command-K. Every command is in there.
4. **Try it safely.** The tour makes a Tour folder with a few notes and text files. Rename one, trash one, and undo both.
5. **Your AI, your key.** Where the AI panel is and where keys go.

If Finder's sidebar has favorites, Meridian offers once to import them and shows you what it'll bring over first. If you use Obsidian, it also offers to add your vaults. File > Add Obsidian Vaults to Favorites does that any time.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/stills/welcome-tour-dark.png">
  <img alt="The first page of the Welcome Tour" src="../media/stills/welcome-tour-light.png" width="560">
</picture>

## Practice folder

Help > Create Sample Folder makes the same practice folder any time, so you can try rename, trash and undo without touching your own files.

## Get around

- **Go to a folder by name:** Shift-Command-G, then type part of the name. Folders you visit most and most recently come first.
- **Type a path:** Command-L.
- **Open a note by name:** Option-Command-O, then type part of its name or one of its aliases. Files you opened lately are in there too, and Command-K finds notes as well as commands.
- **Pin a folder to the sidebar:** select it and press Control-Command-T. With nothing selected it pins the folder you're in.
- **Connect to a server:** Shift-Command-K. See [Servers](servers.md).

## Change how a folder looks

Command-1 to Command-4 switch between list, icons, columns and gallery. Each folder keeps the view you chose. Columns shows every folder from the top down to this one.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/stills/views-gallery-dark.png">
  <img alt="Gallery view on a folder of photos" src="../media/stills/views-gallery-light.png">
</picture>

Space opens Quick Look. Shift-Command-period shows hidden files, and that choice is kept per folder. In View > Columns you can add folder sizes, creation dates and a git column that marks changed files in a repository.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/stills/git-status-dark.png">
  <img alt="The git column showing a modified and an untracked file" src="../media/stills/git-status-light.png">
</picture>

## Tabs and two panes

- Command-T opens a tab, Command-W closes it, Shift-Command-T brings it back with its folder and history.
- Command-backslash shows a second pane. Tab switches between them, Command-U swaps their folders, and View > Panes > Stack Panes puts one above the other.
- F5 copies the selection to the other pane, F6 moves it. Both run in the background, and Window > Transfers shows progress, with pause and resume.
- Window > Save Workspace keeps a window's tabs, panes and folders under a name.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/stills/crop-tabs-dark.png">
  <img alt="Three tabs: a project, notes and an inbox" src="../media/stills/crop-tabs-light.png" width="560">
</picture>

## Terminal

Control-backtick, or View > Show Terminal, opens a terminal at the bottom of the window in the folder you're looking at. It runs your own shell. Hide it and the shell keeps running. It can start in any folder on your Mac, but not on an SFTP server or in an S3 bucket.

## Undo

Copies, moves, renames and trashes can be undone with Command-Z, and the toast after each change has an Undo button. Edit > Recent Operations goes further back. Empty Trash, replacing a file and other changes that can't be undone ask you to approve a plan first, and so does any large change.

## Make it yours

Settings has panes for General, Appearance, Keyboard, AI Keys, AI Presets, Plugins, MCP Server and Automation.

- **Themes:** System, Graphite, Ocean, Forest, Sand, High Contrast and Compact, with your own accent color if you like.
- **Keys:** change any key in Settings > Keyboard. The Commander preset gives you Total Commander's F-keys.
- **Default file manager:** Settings > General can send Show in Finder to Meridian, and folders other apps open where macOS allows it. Finder still handles the Desktop, its Dock icon and the Open and Save panels.

## Next

- [The AI panel](ai-panel.md)
- [Markdown notes](markdown-notes.md)
- [Servers](servers.md)
- [Keyboard shortcuts](keyboard-shortcuts.md)
