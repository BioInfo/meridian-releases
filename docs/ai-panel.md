# The AI panel

[README](../README.md) · [Getting started](getting-started.md) · [Keyboard shortcuts](keyboard-shortcuts.md) · **AI panel** · [Markdown notes](markdown-notes.md) · [Servers](servers.md) · [FAQ](faq.md)

The AI panel answers questions about the files you select and can tidy them for you. You pick the provider. By default it asks before it changes anything, and its changes go through the same undo as yours.

## Pick a provider

Open Settings > AI Keys. The choices are:

| Provider | Key | Where your data goes |
|---|---|---|
| Anthropic | your API key | Anthropic |
| OpenAI | your API key | OpenAI |
| OpenRouter | your API key | OpenRouter and the model it routes to |
| Any endpoint that speaks the OpenAI format | its key, if it needs one | that endpoint |
| Apple's on-device model | none | nowhere: it runs on your Mac |

Keys are stored in the macOS Keychain and nowhere else. The pane has a button to test each key. The on-device model needs Apple Intelligence turned on. It can list folders, read files, rename, move and make folders. The cloud providers can do more.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/stills/settings-ai-keys-dark.png">
  <img alt="Settings, AI Keys pane" src="../media/stills/settings-ai-keys-light.png">
</picture>

## Ask about the selection

Select some files and press Shift-Command-A. Type a question, like "Which of these are invoices?" Each step the AI takes shows as it happens, so you can see what it read.

To point at more files, type `@` and pick from the list, or drag files from Meridian or Finder onto the panel. Each one shows as a chip, and clicking a chip removes it. A folder gives the AI only a listing of what's in it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/stills/ai-ask-dark.png">
  <img alt="The AI panel with a question, the list step and the answer" src="../media/stills/ai-ask-light.png">
</picture>

## What it can change

The AI can list folders, read files, search, select items and tag files. It can also move and rename files, make folders and notes, edit text files and move files to the Trash.

- **A plan first.** By default a change waits as a plan you can read, and nothing happens until you press Apply. A planned step reads "Planned" until then, or "Canceled" if you cancel.
- **You set when it asks.** Settings > AI Keys > AI file changes ask first: Always ask first, When a change touches 2 or more files, or Only for 50 or more files.
- **Trash always asks**, whatever that setting says.
- **Edits show as a diff.** Ask it to fix a typo or add a section and you see the change before it's written. It won't edit a note with unsaved changes, a file that changed since it read it, binary files or files over 1 MB.
- **Undo works on the AI's changes** the same as on yours: the toast, Command-Z and Edit > Recent Operations.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/stills/crop-ai-plan-dark.png">
  <img alt="An AI plan waiting for Apply" src="../media/stills/crop-ai-plan-light.png" width="560">
</picture>

## Cost

The line under the prompt shows the model, the estimated input tokens and a cost range for one call before you send. A turn that uses tools makes several calls and can cost more. The panel shows the last request's cost and the month's total, and you can set a monthly cap. If a send could pass the cap, Meridian warns you and asks first. On-device turns cost nothing.

## Models and presets

The pop-up beside Send lists your provider's models and the on-device model. Your pick runs the next turns of this conversation. Settings > AI Models pins models and sets the default.

Presets are saved prompts that show up as commands. Meridian comes with Tidy This Folder by Type, Summarize Selected Files, Suggest Better Names, Draft a Note About This File and What Changed This Week. Add your own in Settings > AI Presets.

## Images and scans

The AI reads the text in photos, screenshots and scanned PDFs on your Mac, so a pile of receipts can be filed by vendor. Only that text goes to your provider. To send the image itself, turn on Send images to the AI provider in Settings > AI Keys. It's off by default, because a picture can show more than its text.

## History

Conversations are saved on your Mac as text: your messages and the AI's replies. Keys and the raw files the AI read aren't saved, but a reply can quote or describe them. Open one from History in the panel to carry on. Settings > AI Keys can turn history off or clear it.

## Search with a sentence

In the search box, a sentence like "PDFs from last month" gets turned into a normal search by your provider. Search by meaning runs on your Mac with Apple's language model and finds notes by what they're about.
