# Servers

[README](../README.md) · [Getting started](getting-started.md) · [Keyboard shortcuts](keyboard-shortcuts.md) · [AI panel](ai-panel.md) · [Markdown notes](markdown-notes.md) · **Servers** · [FAQ](faq.md)

Shift-Command-K opens Connect to Server. From there you can open a network share, an S3 bucket or an SFTP server in a normal Meridian window.

| Server | What you can do |
|---|---|
| SMB, NFS and WebDAV shares | Whatever the server lets you do |
| FTP | Browse, and copy files to your Mac |
| SFTP | Browse, and copy files to your Mac |
| S3 buckets | Browse, upload, copy, move, rename and delete |

## Network shares

Type an address that starts with `smb://`, `nfs://`, `http://`, `https://` (for WebDAV) or `ftp://`. The Network section of the sidebar lists the file servers near you. You can keep the ones you use as favorites in Connect to Server.

## S3 buckets

Click Amazon S3 in Connect to Server and pick your service: Amazon S3, Cloudflare R2, Backblaze B2, Wasabi, MinIO or another S3-compatible server. The sheet only asks for what that service needs. Leave the bucket blank to see all of them.

Test Connection tells you what's wrong before you save. Your secret key goes in the macOS Keychain. Saved connections show under Connections in the sidebar.

S3 has no Trash, so a delete can't be undone. Meridian shows you a plan and waits for your approval first. Renames, moves, copies and new files can be undone.

MinIO, Backblaze B2, Wasabi and custom servers don't support a safety check Meridian asks for when it moves or copies files. Don't move files there while another program is writing to them. We've tested S3 against a MinIO server, but not against Amazon S3 or Cloudflare R2.

## SFTP servers

Click SFTP in Connect to Server and type a server, a name from your `~/.ssh/config`, or an `sftp://` address. Meridian uses the SSH that comes with macOS, so your keys, your SSH agent and your ProxyJump hosts work.

Post-quantum key exchange is required by default. If a server can't do it, Meridian says so, and you can choose Connect without post-quantum for that server. A badge beside each connected server shows which kind it uses.

SFTP is read-only. Meridian still shows Move, Delete and New Folder there and then refuses them.

## When a network drive stops answering

When you right-click a file there, Meridian waits up to a second for the drive and then opens the menu without Services. Clicking Share for a file on a drive like that can still freeze the window, for about 23 seconds in our test. Pasting files you copied from it in another app can wait the same way.
