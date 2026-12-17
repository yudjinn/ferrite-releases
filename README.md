# Ferrite

Ferrite is a notes app. Your notes are plain Markdown files in a folder you
own, and when you turn on sync they are encrypted on your device before they
leave it, so the server that stores them can't read them.

This repository holds Ferrite's **downloads**, its **guide** and its
**changelog**. The source code is not here.

## What it does

- **Write** in Live mode, where formatting shows as you type, or in Source,
  Split or Preview. Tables, checkboxes, pictures, PDFs, code and diagrams.
- **Connect** notes with `[[links]]`, backlinks, tags and topics.
- **To-dos and dates**: any checkbox in any note is a to-do; give it a date
  with `@fri` or `@dec 3` and it shows up on the day.
- **Sparks**: living lists such as groceries or packing lists, with swipe,
  drag and a Done pile that refills the list.
- **Sync and sharing**: end-to-end encrypted. Share a folder, a note or a
  whole vault with other people, as editors or read-only.
- **History**: earlier versions of a note and recently deleted files can be
  brought back while you sync.
- **Make it yours**: themes, fonts, and a look of its own for any note.

## Downloads

Downloads are under [Releases](../../releases): the newest one is at the
top.

- **Linux:** `Ferrite-<version>-x86_64.AppImage`. Make it executable
  (`chmod +x`, or Properties → Allow executing) and open it. It updates
  itself.
- **Windows:** `Ferrite-<version>-windows-x64-setup.exe`. Windows may say
  "Windows protected your PC" because the installer isn't signed: choose
  **More info**, then **Run anyway**. A newer installer updates the
  installed app in place; you stay signed in.
- **Android:** `Ferrite-<version>-android-arm64.apk`.
- **The `ferrite` command (Linux):** `ferrite-cli-<version>-linux-x86_64.tar.gz`.
  See [From the terminal](#from-the-terminal-linux).

Each release carries `latest.json`, signed with Ferrite's release key, with
the checksum of every download. The desktop app checks the signature and the
checksum before it installs an update, and only ever moves to a newer
version. `SHA256SUMS` lists the checksums for checking by hand.

Server operators: `ferrite-deploy.tar.gz` (with its signature) holds each
release's server deploy files; the server's update script fetches and checks
it by itself.

## From the terminal (Linux)

`ferrite` works with a vault from the terminal: to-dos and what's due,
sparks, notes, search, tags, links and live lists, with Tab completion in
bash, zsh and fish. `ferrite sync` syncs a vault using the Ferrite app's
sign-in on the same computer.

`ferrite lsp` brings the same to Neovim, Helix, Emacs and other code
editors: completion for links, headings, tags and dates, going to links and
headings, backlinks, broken-link warnings, ticking to-dos, renaming notes,
live list results, and syncing while you write.

Unpack the download and put `ferrite` somewhere on your `PATH`. The
[`ferrite` guide](docs/CLI.md) covers every command and the editor setup.

## Guide and changelog

- [Guide](docs/guide.md): how everything works, for looking things up.
- [The `ferrite` command](docs/CLI.md): the terminal and code editors (Linux).
- [Privacy](docs/privacy.md): what a sync server can and can't see.
- [Changelog](CHANGELOG.md): what changed in each release.

## Reporting a problem

Issues are closed on this repository for now. If you were given Ferrite by
someone, tell them.
