# Privacy

Effective date: 2026-12-23, version 2.

Meridian is published by J&S Group, LLC ("we"). Below is what the app sends, where it goes and when, as of Meridian 1.0.0.

## The short version

Meridian has no account, no telemetry and no analytics. We don't run a server that the app talks to, and we don't receive your files, your notes, your AI conversations or your keys. Your files leave your Mac only when you send them somewhere: to an AI provider you chose, an assistant app you connected, a server or cloud folder you use, or an issue you filed.

## What leaves your Mac

- **Update check.** Goes to: GitHub, where this repo's update feed lives. Meridian checks for updates about once a day on its own, and when you choose Check for Updates. You can turn the daily check off in Settings. The request is an ordinary download of the feed file: GitHub sees your IP address and a short app identifier with the Meridian version (and possibly the macOS version), like any download. No system profile is sent. Meridian asks before it installs an update.
- **Finding shared computers.** Goes to: Your local network only. When the sidebar's Network section loads, and again when you switch back to Meridian. macOS asks you to allow Local Network access first. Meridian then asks nearby devices which of them share files (Bonjour, for SMB and WebDAV). The request says nothing about you or your files and doesn't go to the internet. Say no to the macOS prompt, or turn it off in System Settings > Privacy & Security > Local Network, and it stops.
- **AI requests.** Goes to: The provider whose key you added: Anthropic, OpenAI, OpenRouter, or the endpoint you typed in. Only when you do one of these: send a message in the AI panel, type a sentence in the search box for the AI to turn into a search, test a key, or refresh that provider's model list in Settings. Messages and searches need a key (an endpoint on your own Mac can work without one). A model-list refresh carries no file data and can go out before a key is saved. A message carries your prompt, the conversation so far, Meridian's own instructions to the AI, a folder's `.meridian.md` instructions if you trusted them, and what the AI reads to answer you: file names, folder listings, file text, file properties and tags, links between notes, and text read from images. The image itself goes only if you turn on Send images to the AI provider. That provider's own terms and privacy policy cover what it does with it, and it bills you directly.
- **On-device AI.** Goes to: Nowhere. Apple's on-device model runs on your Mac.
- **Search by meaning.** Goes to: Nowhere. The index is built and searched on your Mac. The first time, macOS downloads Apple's language model once, through Apple.
- **Report a Problem.** Goes to: Nowhere, until you send it. It saves a zip on your Mac. Meridian removes the keys, names and file names it can find, and shows you every file so you can check before you attach anything. Then it opens a new GitHub issue in your browser with the app version and a short summary filled in. Nothing is filed until you press Submit on GitHub. Issues on this repo are public.
- **Network shares, S3 buckets and SFTP servers.** Goes to: The server you connect to. When you use Connect to Server, or open a share or a saved connection. While you have a folder on a server open, Meridian reads the notes in it in the background, for links and search by meaning. It reads them from that server and sends them nowhere else.
- **Cloud folders.** Goes to: Your cloud provider's own app. Meridian opens iCloud Drive and other cloud folders the way Finder does. Downloading or freeing up a file asks the provider's app to do it.
- **Plugin directory.** Goes to: The index address you set. Only if plugins are on and you set a plugin directory address in Settings. Meridian then reads that index at launch and when you browse plugins. There's no default address.
- **MCP server.** Goes to: The app you connect it to. Only if you connect an assistant such as Claude Code, Claude Desktop, Codex or Cursor. It runs locally and answers that app's requests. What that app sends on to its own AI service is covered by its terms.
- **Help and support links.** Goes to: Your browser. Links in the Help menu open in your browser.

The Markdown preview loads nothing from the internet. Images in a note come from your disk.

## What stays on your Mac

- **API keys** are stored only in the macOS Keychain. So are S3 secret keys and the server passwords you save.
- **The search by meaning index** is kept on your Mac, in `~/Library/Application Support/Meridian/SemanticIndex`. It holds short passages from your notes, including notes on servers you open.
- **AI chat history** is saved on your Mac as text: your messages and the AI's replies. Keys and the raw files the AI read aren't saved, but a reply can quote or describe them. You can turn history off or clear it in Settings > AI Keys.
- **Note history** (earlier versions of notes you edit in Meridian) is kept for seven days in Meridian's own folder.
- **Logs and crash reports** stay where macOS keeps them. Report a Problem reads them only when you ask.
- **Preferences** are in `~/Library/Preferences`, and other app data is in `~/Library/Application Support/Meridian`.

## Things outside Meridian

- macOS has its own setting to share crash reports with app developers. Apple runs it.
- GitHub serves the downloads and the update feed, under GitHub's privacy statement.

## The rest

- **Changes.** If this notice changes in a way that matters, the release notes say so, and the new version replaces this one here and in the app.
- **Issues and email.** If you file a GitHub issue or email us, we see what you send (your GitHub name or email address and the content). We use it to answer you and fix the bug. Issues stay public on GitHub until you or we delete them. We delete support email after two years.
- **We don't sell or share personal data**, and Meridian has no ads or tracking, so there's nothing for a Do Not Track signal to switch off.
- **Children.** Meridian isn't directed at children under 13.
- **AI providers.** For what you send to an AI provider under your own key, you and that provider decide how it's used. We never receive it.

## Contact

J&S Group, LLC. Email admin@jandsgroupllc.com for anything private. For bugs, open an issue at [github.com/BioInfo/meridian-releases/issues](https://github.com/BioInfo/meridian-releases/issues). Issues are public.
