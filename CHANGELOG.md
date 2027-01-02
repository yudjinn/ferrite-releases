# Changelog

What changed in each release of Ferrite, newest first. Inside the app, the
full list is under Settings → Help and about → What's new.

## 0.1.21 (2027-01-02)

Ferrite has a new look, and most things are quicker to reach.

- **New themes: Ember and Ember Dark.** Warm paper and orange by day, deep
  blue and orange by night. If you chose a theme before, it stays. Settings
  has a page for the look now: pick a theme by its picture, and a reading
  font for your notes.
- **Home is about today**: what's overdue, what's due today, and the to-dos
  in today's note, then the sparks and notes you used last. It also brings
  back to-dos you left open last month.
- **Sparks feel better to use.** Tick several items in a row: they glow,
  stay put, and leave together a moment later. Tap an item to edit it, hold
  it to drag it, swipe it to tick or delete it. **+** adds items one after
  another or a whole pasted list, and you can drag it to the place where the
  item should go.
- **Write things down with +** on Home, Todos and Sparks. It goes to today's
  note unless you pick a spark, and **Change** and **Undo** are right there
  afterwards. This replaces the Inbox; a spark that was your Inbox keeps
  everything in it.
- **A calmer note page.** The title, then your text. Write, Read only and
  Markdown (they were Live, Preview and Source) are in the **⋯** menu. Notes
  no longer sit on a sheet; you can turn that back on in Settings → Look.
- **Find or do anything** (Ctrl+K, or the magnifier): one box for notes, the
  text in them, actions and settings.
- **A simpler menu**: Home, Sparks and Todos first, the rest behind one row.
  On a phone, swipe right anywhere on a page to open it.
- **Settings save as you change them**, on pages that say what's in them.
- **Keys for lists**: j and k to move, x to tick, i to edit, o to add, and
  **?** to see them all.

## 0.1.20 (2027-01-01)

- **Adding from a widget no longer waits for a sync (Android).** If
  Ferrite was syncing in the background when you tapped **+** or ticked an
  item, the change waited until that sync ended, which could take minutes
  on a poor connection. Now the item shows on the list widget straight
  away, and the sync is interrupted to save it and send it.
- **The list widget's + brings back done items (Android).** As you type,
  it suggests matching items from the spark's **Done** section, like the
  add box in the app. Tap one to put it back on the list.

## 0.1.19 (2026-12-17)

- **Your code editor syncs your notes.** The `ferrite` language server
  (for Neovim, Helix, Emacs and other code editors) now syncs the vault
  while your editor is open, using the Ferrite app's sign-in on the same
  computer: shortly after you save, and every minute for changes from your
  other devices. **Sync now** syncs at once and tells you what happened.
  You can turn the automatic part off in your editor's settings. If a note
  you have open changes on another device, the editor tells you, and
  nothing you typed is lost.
- **Live lists in the terminal and in code editors.** `ferrite live Plan`
  prints what the live lists in a note show. In a code editor, each list
  shows a summary and its results (right under the list in Neovim, Emacs
  and Helix), with a page where you can tick to-dos and jump to notes.
  Ticking a to-do there ticks it in its own note. See
  [the guide](docs/CLI.md).

## 0.1.18 (2026-12-17)

- **Numbered lists keep counting.** Add, delete, cut or paste items in a
  numbered list, or move one in or out with Tab, and the numbers after it
  update by themselves, in Live mode and in Source. One Undo puts it all
  back. A list that starts at another number keeps starting there.
- **Paste a list into a spark.** Copy a few lines from a note, a web page
  or another app and paste them into a spark's add box: each line becomes
  its own item, with bullets, numbers and checkboxes taken off. **Undo**
  takes the whole paste back.
- **The Ferrite list widget keeps to what's left (Android).** It no longer
  shows done items. A ticked item stays ticked where it is for about 3
  seconds, then leaves; tap it again within those seconds to keep it.
  When everything is ticked, the widget says **All done**.
- **See the whole item while you edit it in a spark.** A long item now
  wraps over as many lines as it needs instead of one line you had to
  scroll through.
- **Fixed:** typing quickly after pressing Enter in a spark's add box could
  lose the first letters or join them to the item before.
- In Source mode on computers and Android, Enter now continues a list and
  Tab and Shift+Tab indent, as they already did in the browser.

## 0.1.17 (2026-12-13)

- **Tick off to-dos from your home screen (Android).** The **Upcoming
  to-dos** widget now has a tick box on each to-do and a **+** to add one
  to today's note. A tick is saved in its note and synced within seconds,
  even when Ferrite is closed; offline, it goes out later.
- **A spark on your home screen (Android).** The new **Ferrite list**
  widget shows one spark, like a shopping list. Tick things off, tap a
  done item to put it back, and add items with **+**.
- **A reminder each morning for what's due.** Turn it on in **Settings →
  Reminders**: one notification, such as "2 due today, 3 overdue", at the
  time you choose. On Android it comes even when Ferrite is closed; on
  Linux and Windows, while Ferrite is open.
- **Share to Ferrite (Android).** Share text, a link or a picture from any
  app and choose where it goes: a spark, today's note or a new note.
- **Live lists.** Type **/live list** in a note and give it a tag, a topic
  or a folder: the note then shows every matching note with its open
  to-dos, or only the to-dos. Tick them right there. The list is rebuilt
  whenever you open the note.
- **To-dos on a calendar.** The Todos page has a **List / Calendar**
  switch: a month at a time, with what's due each day.
- **`ferrite sync` for the terminal.** Sync a vault without opening the
  app, once or continuously with `--watch`. It uses the sign-in of the
  desktop app on the same computer. See [the guide](docs/CLI.md).
- **Fixed:** on a computer, the `/` menu in a spark's add box sometimes
  didn't open until you typed one more letter.

## 0.1.16 (2026-12-12)

- **Overdue to-dos on Home.** Home's Upcoming list now starts with what's
  late, oldest first, with how late it is and the note it's in. Tick them
  off right there; with more than five, **Show all** opens the full list.
- **A home-screen widget for Android.** Add **Upcoming to-dos** from your
  home screen's widgets: what's overdue, today, tomorrow and over the next
  two weeks. Tap one to open its note. Resize it from two squares wide to
  a whole screen; it follows your phone's light or dark mode.
- **Drag things on a folder's page.** Drag a note or folder onto a folder
  listed on the page, onto the path at the top to move it up, or between
  the page and the sidebar. In a folder sorted by hand, reorder with the
  dotted handle.
- **A calmer sidebar.** Only the list of files scrolls now; the vault's
  name, search, Pinned and the pages stay put. Tap **Categories** to fold
  the pages into one line.
- **Long folder paths fit.** Above a note, folders that don't fit become
  "…" (tap it to pick any folder in the path), and the note's name stays
  readable.
- **Fixed:** on a phone, the bar above a long note (like a big shopping
  list) shrank until it ran into the note's title.
- **The `ferrite` command for Linux.** A separate download
  (`ferrite-cli-0.1.16-linux-x86_64.tar.gz`) for working with a vault
  from the terminal: to-dos, what's due, sparks, notes, search, tags and
  links, with Tab completion in bash, zsh and fish. `ferrite lsp` adds
  link and tag completion, jumping to links, backlinks and broken-link
  warnings to Neovim, Helix and Emacs. See [the guide](docs/CLI.md).

## 0.1.15 (2026-12-05)

- **Callouts and sections that fold.** `> [!tip] Title` makes a coloured
  box with an icon, the same as Obsidian and GitHub; add `-` and it starts
  folded. `<details>` sections fold too.
- **Highlights and math.** `==like this==` highlights text, and formulas
  written in LaTeX (`$x^2$`, or `$$ … $$` on their own) show as real math.
  Amounts like "$5 and $10" stay as they are.
- **Picture sizes.** `![[photo.png|300]]` shows a picture at most 300
  pixels wide.
- **Notes from Obsidian look right in more places:** `%%comments%%` are
  hidden when you read, and links to a block (`[[Note#^id]]`) work.
- **Import from Evernote.** Settings → Import → Import from Evernote…
  takes the .enex files Evernote exports: notebooks become folders, with
  formatting, checklists, tables, pictures, attachments, tags and dates.
- **Drag notes into folders.** In the sidebar, drag a note or folder onto
  a folder to move it; on a phone, press and hold it first.
- **A slimmer sidebar.** The button above a note now folds the sidebar
  down to a strip of icons instead of hiding it. The pages are in a new
  order: Home, Sparks, Todos, Tags, Topics, Attachments. Close vault sits
  beside the vault's name, and sync and Settings share one row.
- **The Reference is built in.** Open it from Settings or the command
  menu; it's always up to date and can't be changed by accident. The old
  copy in your vault is removed if you never changed it.

## 0.1.14 (2026-12-04)

- **A fresher look.** The open note sits on a page of its own, in your
  theme's colours (Settings → Appearance → General → Show notes on a sheet
  turns it off). The sidebar has small headings, numbers beside its pages
  and folders, and New folder / New note buttons; a button above the note
  hides it. Your themes are unchanged.
- **Around a note.** The panel beside it starts with the note's headings:
  click one to jump there. Then come its tags, topics, links, backlinks
  and, only when there are some, broken links. The word count and one
  status, Saved and then Synced, show at the top right.
- **One button for the view.** Live, Preview, Source and Split are now a
  single button at the top right of a note: rest the mouse on it, or tap
  it on a phone.
- **Properties start folded.** A note's fields at its top show as one
  line you can open.
- **Settings is a page of its own,** with Appearance (General, Custom
  themes, Theme editor), Notes, Account, Import and Updates down the left.
  Nothing changes until you press Save.
- **A tidier quick switcher (Ctrl+K),** with each note's folder under its
  name and key hints at the bottom.
- **The / menu in more places:** in the middle of a to-do, a list item or
  a heading, and in a spark's add box. The new **Web link** writes
  `[name](address)`; pasting an address over selected text makes it a
  link.
- **Lost your recovery phrase?** While a device is still signed in,
  Settings → Account → Make a new emergency kit… gives you 24 new words
  for the same account. With no device left, **I've lost my recovery
  phrase** at sign-in lets you start over with the same email; notes on
  your devices stay.
- **Fixed: Ferrite on Android no longer closes** when you open it right
  after the phone starts, or when Android rebuilds its window.

## 0.1.13 (2026-12-03)

- **Choose how a note looks as a card.** In a note's Appearance… window,
  the new Card section turns its name and text on or off and sets its
  cover picture: pick one from the note's folder, choose a file, or paste
  or drop one. A preview shows the result.
- **Cards with just a picture and a name.** `![[Note|card no-text]]` leaves
  out the text; `card no-title no-text` shows only the picture. Right-click
  a card (on a phone, press and hold it) for Show name and Show text.

## 0.1.12 (2026-12-02)

- **Peek at linked notes, and show notes as cards.** Rest the mouse on a
  link (on a phone, press and hold it) to peek at the note.
  `![[Note|card]]` shows it as a card with its picture; `![[Note]]` shows
  it inside the note, framed. Type /card or /embed, or right-click a link
  to switch.
- **Columns.** Type /columns to put parts of a note side by side.
- **Videos, music and maps in a note.** A YouTube, Vimeo, Spotify or
  OpenStreetMap link on its own line becomes a player. Nothing loads until
  you tap Load player.
- **Sort a folder's page** by name, by last change, or in your own order
  by dragging. Each folder keeps its order on all your devices.
- **Crash reports you can see and send.** If Ferrite closes unexpectedly,
  it says so next time, with a report you can read, copy or email. Nothing
  is ever sent by itself, and reports never contain your notes or their
  names.
- **Android: your password manager now suggests your Ferrite login.**
- Making a folder no longer opens it; the folders above a note's title
  open their pages; "10" now sorts after "9".

## 0.1.11 (2026-11-30)

- **Android: a new app, ready for Google Play.** This version installs as
  a separate app next to your old one. Let your vaults finish syncing,
  install it, sign in, then uninstall the old app. A vault that only lives
  on the phone and was never synced would be lost with the old app: sync
  it first.
- **Deleting your account when you share vaults.** The Delete account
  screen lists every vault, shared folder and shared note you own that
  others are in. Offer each one to a member (it's theirs once they accept)
  or delete it for everyone; Delete my account works once none are yours.
- **A page that explains deleting your account**, at `/delete-account` on
  the web app's address, for when the app isn't at hand. Questions about
  your data: ferrite@yudjinn.dev.

## 0.1.10 (2026-11-30)

- **Import from Notion.** Export from Notion as "Markdown & CSV", then
  Settings → Bring in notes → Import from Notion…. Pages, sub-pages, links,
  pictures and databases come along; nothing in your vault is replaced.
- **Topics in one click.** A note's details have a Topics row under its
  tags: pick or create a topic, × to take the note out.
- **A topic for a whole folder.** In a folder's menu, "Notes here belong to
  a topic…" puts every note in it (and its sub-folders) in that topic,
  notes added later too. Topics can be inside other topics.
- **Every folder has a page.** Click a folder's name to see what's in it,
  with New note here, New spark here and New folder at the top. The arrow
  beside a folder only folds and unfolds it.
- **Folders on their own.** New… → Folder just makes the folder, without
  asking for a note. It stays, empty, until you add something.
- **In the browser, a folder that already syncs** is recognised as that
  vault right away when you open it.

## 0.1.9 (2026-11-30)

- **A synced vault shows its own name** everywhere, instead of its
  folder's. Renaming a vault renames its folder too (on a computer you can
  untick that), and a folder whose name differs can be renamed to match.
- **Add Ferrite to your applications menu** (Linux AppImage): Ferrite asks
  once, or use Settings → Updates. The dock shows Ferrite's logo, and the
  entry keeps working through updates.
- **A note's actions are behind ⋯ now** instead of a wrench.
- **Deleting a vault for everyone** also removes its copy on this device
  straight away, and the confirmation says how many files it holds. Lists
  update at once after a rename, delete or leave.
- **No accidental second vaults** when you first sync: your existing vaults
  are offered first, and a name you already have asks before making another.
- **"Get my notes from another device"** marks vaults already on this
  device, and vaults with the same name show when they were created.
- The AppImage's own icon is sharp now.

## 0.1.8 (2026-11-29)

- **Manage your vaults from the vault list.** Each vault's **⋯** shows
  whether it's personal or shared and when it last changed, and offers
  Rename, Remove from this device, Delete for everyone or Leave. Vaults in
  your sync account that aren't on this device are listed too.
- **Use a folder you already have** (computer): connect a folder that
  already holds a copy of a synced vault's notes, without duplicates.
  Ferrite also offers to reconnect a folder that used to sync.
- **Tags under a note.** **+ Tag** suggests the tags you already use or
  creates a new one; **×** removes one, and Ctrl+Z takes it back.
- **Double-click a spark item anywhere on its row** to change its words.
- **Windows: Ferrite has its own icon** on the program, its shortcuts and
  the installer.

## 0.1.7 (2026-11-29)

- **Updates on a computer.** Ferrite now looks for new versions. On Linux
  (AppImage) it updates itself with one click; on Windows it links to the new
  installer, which updates Ferrite where it is. You stay signed in.
- **Vault names are private.** The names of your vaults and shared folders
  are now encrypted like your notes: the sync server can't read them.
- **Rename a vault or a share** (owners only); everyone in it sees the new
  name.
- **Sharing in one step**: one window to pick the person and what they can
  do. Invitations show at the top of the page and **Accept** adds the share
  as a folder in one click.
- **Links to notes.** **Copy link** gives a link that opens the note in the
  Ferrite of anyone who has the same shared folder.
- **Shared lists keep everyone's ticks**: two people changing a spark at the
  same time no longer makes a "conflict" copy.
- **Sync no longer signs you out for no reason** after a dropped connection.
- **Change a spark item's words** by holding it (phone), double-clicking it,
  or **Edit text** in its ⋯ menu.
- **Space picks in the `/` menu**, like Enter.
- **Home shows your three latest sparks.**
- **Your account in Settings.**
- **Copy and Paste on Android**: holding text shows the phone's menu again.
- In a browser, a note says when a new version is ready, with **Reload**.
- A sync server can ask for a newer app; older apps then say so with a link
  to the new version.
- Apps older than 0.1.7 show vault names as "Vault" or "Shared vault".

## 0.1.6 (2026-11-25)

- **A theme editor for everyone.** Six colours in plain words; click any part
  of a sample note to change its colour. Ferrite works out the rest and keeps
  text easy to read.
- **Give a theme a feel**: fonts, text size, line spacing, page width and
  corners, saved in the theme. No fonts are downloaded.
- **Light and dark versions** of a theme with one button.
- **Make a theme** from a picture or from one colour, or import Base16,
  Base24 and terminal colour schemes.
- **A shared note brings its pictures.** Sharing a single note now shares the
  pictures and PDFs it shows or links to.
- Pasting part of a note into another folder keeps its pictures beside the new
  note.
- Broken-link warnings now cover pictures and other files renamed outside
  Ferrite.

## 0.1.5 (2026-11-25)

- **A simpler sign-in screen** with two buttons, Log in and Register.
- **Copy your recovery phrase** from the emergency kit, and an easier check
  that you saved it.
- Quitting the desktop app can no longer get stuck waiting for sync.

## 0.1.4 (2026-11-25)

- **A look for each note**: its own theme, a background picture that stays
  still, and a border (Frame, Card or Notebook).
- **Theme files in the vault**, so a shared folder can carry its own theme.
- **Ferrite asks before a likely accident reaches every device.** If many
  files disappear from a synced vault outside the app, sync pauses until you
  say what happened.
- **New files from other programs wait for you** to choose which to add.
- Broken links after a rename outside Ferrite are pointed out, with a fix.

## 0.1.3 (2026-11-25)

- **Pictures live beside their notes**, and moving a note takes its pictures
  along.
- **PDFs in your notes.**
- **Shrink large pictures?** Ferrite offers to shrink very large pictures when
  you add them.
- **History**: see and bring back earlier versions of a note.
- **Recently deleted**: bring back files deleted in the last 90 days or so.
- **Calmer syncing while you type.**
- Every folder shows in the file tree again; attachments hide behind a
  paperclip button. Unused pictures are never deleted on their own.

## 0.1.2 (2026-11-24)

- **New…** in the sidebar makes a note, spark or topic.
- **Right-click menu** in the file tree.
- **Tables of any size**: `/table 4x3`.
- **Links to headings**: `[[Note#Heading]]`, with suggestions.
- **Escape finishes a paragraph** in Live mode.
- **Look at a picture** on its own page; the Attachments page shows
  everything. The same picture is stored once.
- Fixes for dragging spark items and for menus that stayed open.

## 0.1.1 (2026-11-24)

- **Notes open in Live mode** on a computer too.
- **Pin notes to the sidebar.**
- **An Inbox**: make one spark your Inbox and send lines to it with `/add`.
- **Sections in a spark**, **Reset list**, and moving an item to another
  spark.
- **Sparks on Home.**
- A friendlier Welcome note.

## 0.1.0 (2026-11-24)

The first release.

- **Your notes are plain files**: a vault is a folder of Markdown files and
  ordinary pictures.
- **Writing**: Live, Source, Split and Preview modes; the `/` insert menu.
- **Connecting notes**: `[[links]]`, backlinks, embeds, tags and a Todos page.
- **Due dates**: `@fri`, `@tomorrow`, `@dec 3`; Upcoming on Home.
- **Sparks**: living lists with swipe, drag and reorder.
- **Finding things**: a quick switcher and search that forgives typos.
- **Themes and fonts**, kept with your account.
- **Sync and sharing**, encrypted on your device.
- **Command menu** (Ctrl+Shift+P) and a keyboard shortcuts page.
- On Android, Back goes back through where you've been.
