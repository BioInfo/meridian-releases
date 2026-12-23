# Markdown notes

[README](../README.md) · [Getting started](getting-started.md) · [Keyboard shortcuts](keyboard-shortcuts.md) · [AI panel](ai-panel.md) · **Markdown notes** · [Servers](servers.md) · [FAQ](faq.md)

Meridian opens Markdown files as notes. You read them rendered, edit the text, and link them to each other, in any folder on your disk. An Obsidian vault works like any other folder, and the files stay plain Markdown. Files your vault excludes in Obsidian stay out of links and search here too.

Option-Command-O opens a note by its name or one of its aliases.

## Read and edit

Select a note and it renders in the preview. Switch between Read and Edit at the top. Command-S saves. If you close a note with unsaved changes, Meridian asks first.

In Edit, Meridian checks spelling and grammar as you type. The word count, character count and reading time show beside Save. Select some text and the counts switch to the selection.

Command-B is bold, Command-I is italic, Command-K makes a link and Command-E marks code. Return carries on a list or a task list, and Tab indents it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/stills/markdown-edit-dark.png">
  <img alt="A note in Edit mode with the word count beside Save" src="../media/stills/markdown-edit-light.png">
</picture>

## Properties

If a note starts with frontmatter, it shows as a Properties block above the preview: text, lists, numbers, checkboxes and dates. Click a value to change it. Each edit is one step you can undo, and only the lines for that property change. If Meridian can't read the YAML, it shows it as it is and doesn't touch it.

Properties can hold links, like `up: "[[Hub]]"`. They show up as backlinks, and renaming the note fixes them too.

## What the preview shows

- **Callouts:** start a quote with `> [!tip]`, `> [!warning]` or another type.
- **Task lists:** `- [ ] item` shows a checkbox, and ticking it in the preview updates the file.
- **Diagrams and math:** a fenced `mermaid` block draws a diagram, and `$x^2$` is typeset.
- **Outline:** the Outline tab in the Inspector lists the note's headings.

The preview doesn't load anything from the internet. Images come from your disk.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/stills/crop-note-dark.png">
  <img alt="A rendered note with a callout, a Gantt chart and a task list" src="../media/stills/crop-note-light.png">
</picture>

## Link notes

Type `[[` and the start of another note's name, and Meridian suggests matches. `[[Project plan]]` links a note and `[[Project plan#Budget]]` links one heading. A link to a note that doesn't exist yet is marked.

Rest the pointer on a link and the linked note opens in a popover, scrolled to the heading the link names. Hold Command to open it right away. A wikilink to a missing note offers Create Note.

## Backlinks

Option-Command-L shows the note's links in the Inspector: what it links to, and what links back to it. Under Backlinks, Unlinked Mentions lists notes that use this note's title, or one of its `aliases`, as plain text. Link turns one mention into a link, Link all does every mention in that note, and Undo reverses it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/stills/crop-backlinks-dark.png">
  <img alt="Links for a note: outgoing links, backlinks and an unlinked mention" src="../media/stills/crop-backlinks-light.png" width="560">
</picture>

## Related notes

Under Related, the same tab lists up to 8 notes about the same thing as this one, even if nothing links them yet. Link adds the link for you. The matching runs on your Mac.

## Rename without breaking links

Rename or move a note and Meridian updates the links that point to it in your other notes. When two notes share a name, Meridian picks one the way Obsidian does. Command-Z puts back the name and the links together. A change that would rewrite links in a lot of notes waits for you to approve a plan.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/stills/rename-fixes-links-dark.png">
  <img alt="After a rename, the note that links to it shows the new name" src="../media/stills/rename-fixes-links-light.png">
</picture>

## New notes and today's note

- Option-Command-N makes an empty note in this folder.
- File > New > New Note from Template starts from one of your vault's templates.
- Option-Command-T opens today's daily note, using the vault's Daily Notes settings, and makes it if it isn't there.

## Note history

Each time Meridian saves over a note, or an AI edit changes it, it keeps the earlier version: at most one every five minutes, for seven days. Select a note and choose Note History to see what changed and restore a version. Restoring can be undone too. The versions are stored in Meridian's folder. Only changes made in Meridian are kept.

## Turn other files into notes

Convert to Markdown writes a Markdown copy of the selected document beside it. The original stays as it is.
