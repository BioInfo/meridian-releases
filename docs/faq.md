# FAQ

[README](../README.md) · [Getting started](getting-started.md) · [Keyboard shortcuts](keyboard-shortcuts.md) · [AI panel](ai-panel.md) · [Markdown notes](markdown-notes.md) · [Servers](servers.md) · **FAQ**

## Is it free?

Yes. The source isn't public. The AI uses your own key, so the provider bills you directly, and the on-device model costs nothing.

## Which Macs does it run on?

macOS 27 or later on Apple silicon. The on-device AI model also needs Apple Intelligence turned on.

## Can it replace Finder?

Partly. Turn on Use Meridian as the default file manager in Settings > General, and Show in Finder from many apps goes to Meridian. Folders other apps open and `open .` in Terminal go there too where macOS allows it. Finder still handles the Desktop, its own Dock icon, the Open and Save panels and anything macOS won't hand over. The same pane has a key that brings Meridian forward from any app.

## Can I undo mistakes?

Move to Trash puts files in the Trash. Deleting for good (Delete Immediately, Empty Trash, or trashing on a disk with no Trash) and replacing a file can't be undone, so each waits for you to approve a plan. Other copies, moves, renames and trashes go through one undo system, so Command-Z puts things back, and so does the Undo button on the toast after each change. By default, changes the AI wants to make wait for your approval, and the AI moving files to the Trash always asks.

Keep backups of anything you care about, the same as with any app that changes files.

## Do I need Full Disk Access?

macOS hides folders such as Mail and Messages from apps without Full Disk Access, so they can look empty. Meridian tells you when a folder you opened is blocked, and Help > Check Full Disk Access tests it again and shows where to allow it in System Settings. If you say no, the rest of Meridian still works.

## What does the AI see?

The AI reads what the chips above the prompt show: the current folder, your selected items, any files you add with `@`, and a folder's `.meridian.md` instructions only once you trust them. Keys for Anthropic, OpenAI, OpenRouter or another endpoint that speaks the OpenAI format go in the macOS Keychain. With a cloud provider, what the AI reads goes to that provider. With Apple's on-device model, Meridian sends nothing the AI reads off your Mac. More in [the AI panel](ai-panel.md) and [PRIVACY.md](../PRIVACY.md).

## How do I move files?

Select files, press Command-X, open the destination and press Command-V to move them. Command-C first copies instead. Cut files stay where they are until you paste, and Escape cancels the cut. Dragging works like Finder: it moves within a volume and copies to another one, Option forces a copy and Command forces a move.

## How do I show hidden files?

Shift-Command-period, or View > Show Hidden Files. The choice is kept per folder. Meridian counts both names that start with a dot and files with the macOS hidden flag, such as `~/Library`.

## Do my Finder tags carry over?

Yes. Meridian reads and writes the same tags Finder uses. Pick tags from File > Tags or the context menu, type `tag:name` in the filter box, or open the Tags section of the sidebar.

## Can I keep my Windows or Total Commander keys?

Partly. The defaults follow Explorer where macOS allows it: F2 renames, Delete trashes, Command-X and Command-V cut and paste, and Command-K finds every command. Settings > Keyboard has a Commander preset with Total Commander's F3 to F8 keys, and you can change any key there. See [Keyboard shortcuts](keyboard-shortcuts.md).

## Does it work with iCloud Drive, Dropbox, Google Drive and network shares?

Cloud folders that show up on your Mac open like any other folder. For files that live only in the cloud, Download Now and Remove Download are in the Commands menu and the context menu, and View > Columns can add a status column. Connect to Server (Shift-Command-K) takes smb://, nfs://, WebDAV (http:// or https://) and read-only ftp:// addresses, and the sidebar's Network section lists file servers nearby. It also connects to S3 buckets, and to SFTP servers for browsing and copying files to your Mac. More in [Servers](servers.md).

## Will it change my Obsidian notes?

Only when you ask it to. Open the vault folder and notes show in a Markdown preview with wikilinks and backlinks, and the editor saves plain Markdown. When you rename or move a note, Meridian updates the links to it in your other notes, and Command-Z puts the links back along with the name. A change that would rewrite links in a lot of notes waits for your approval.

## How fast is it on huge folders?

Meridian lists folders off the main thread and in batches, so the window keeps responding and the first rows show while the rest load. Folder sizes aren't counted unless you turn them on in View > Columns, and then they're worked out in the background. Network and cloud folders depend on the connection.

## Where are my settings stored?

Preferences are in Meridian's standard macOS preferences file in `~/Library/Preferences`. API keys are in the Keychain. Other data, such as folder sync pairs and plugins, is in `~/Library/Application Support/Meridian`.

## How do I report a bug?

Choose Help > Report a Problem. It gathers the app and macOS versions, the log and Meridian's crash reports into a zip. Meridian removes the keys, names and file names it can find, and shows you every file so you can check before you attach anything. Then it opens a new issue on [meridian-releases](https://github.com/BioInfo/meridian-releases/issues) in your browser for you to fill in. Nothing gets sent for you. Try Check for Updates first, since the bug may already be fixed.

## How do I support Meridian?

Help > Sponsor Meridian on GitHub or Help > Buy Me a Coffee. A clear bug report helps too.
