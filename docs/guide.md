# Ferrite guide

How Ferrite works, for looking things up. This is the same text as the **Reference** note every new vault starts with, as of version 0.1.11.

## Writing

**Modes.** The buttons above a note switch how you see it:

- **Live**: one page where formatting shows as you type. The paragraph you're in shows its plain text.
- **Preview**: the finished note, for reading.
- **Source**: only the plain text.
- **Split**: plain text and preview side by side (not on a phone).

**Ctrl+E** switches between Live and the mode you used before.

**The `/` menu.** In Live mode, type `/` at the start of an empty line for headings, lists, checkboxes, quotes, tables, pictures, dividers, links to other notes, code, diagrams and due dates. Keep typing to narrow it down, then press Enter or Space, or tap one. A space typed right after the `/` stays a space, so you can still write "and / or". In any mode, **Ctrl+Shift+P** then `i` inserts the same things where the cursor is.

**Tables of any size.** Table gives 3 columns and 2 rows under the header row. Type a size after it for another: `/table 4x3` makes 4 columns and 3 rows (`4×3` and `4 3` work too, up to 20 by 20). The menu shows the size as you type it. Press Enter to add the table; Space adds it once both numbers are typed.

**Done with a paragraph?** In Live mode, press Escape, or click outside the note (the sidebar, the note's title bar), and the paragraph you were editing shows formatted again. Type or click to carry on where you were. Escape and then Tab moves on to the next thing on the page.

**Formatting.** Live mode turns these into formatting as you type:

| Type this | To get |
| --- | --- |
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `~~struck~~` | ~~struck~~ |
| `` `code` `` | `code` |
| `#`, `##` or `###` and a space at the start of a line | a heading |
| `-` and a space | a bullet list |
| `1.` and a space | a numbered list |
| `- [ ]` and a space | a checkbox |
| `>` and a space | a quote |

Enter at the end of a list item starts the next one. Tab and Shift+Tab indent and outdent it.

**Links between notes.** Put a note's name in double brackets, like `[[Welcome]]`. In Live mode, typing `[[` suggests names. Pick one with Enter or Tab and the cursor waits right after the name: type `#` to pick one of that note's headings (the link then goes straight to that part of the note, like `[[Reference#Sparks]]`), `|` to show the link under other words, or press Tab to carry on after the link. `[[#` suggests the headings of the note you're in. A link to a note that doesn't exist yet offers to create it when you open it. Under each note, **Backlinks** lists the notes that link to it.

**Pictures.** Paste a picture (Ctrl+V), drop it onto a note, or pick one with Image in the `/` menu. PNG, JPEG, GIF (animated ones move), WebP and SVG all work, up to 25 MB each. Ferrite saves the picture in the same folder as the note you add it to, under its own name. Adding the same picture again to a note in that folder reuses the file; adding it in another folder puts a copy there.
- **Copying a picture from a note.** Copy a picture shown in one note (right-click, Copy Image) and paste it into another. In the same folder Ferrite links the same file; in another folder it copies the file next to that note. Either way an animated GIF stays a GIF. A picture copied from a web page is pasted as the still image your browser copies (Ferrite never downloads it from the site).
- **Moving a note takes its pictures along.** Move a note to another folder and the pictures only it uses go with it. Pictures another note also uses are copied, so both notes keep theirs. Moving a whole folder moves everything in it. Links keep working.
- **Looking at a picture.** Click it on the Attachments page (or in the sidebar's file list, once the paperclip above the list shows attachments) to see it large (click the picture for its actual size), with its size, the notes that use it, and Rename, Delete and Copy markdown. Renaming updates every note that uses it.
- **The Attachments page** (in the sidebar) shows every picture in your notes, grouped by folder, with how much space they take and how many notes use each. Sort by name or size, or show only the unused ones. A note's actions menu (⋯ beside its title) shows "Attachments" when the note has pictures, to see just those.
- **Unused pictures stay until you delete them.** Ferrite never deletes a picture by itself, even when no note uses it any more. Find them with "Unused only" on the Attachments page, or "Review unused attachments" in Storage and usage.

**PDFs.** You can add PDFs the same way as pictures: paste, drop, or use the `/` menu's Image item. Ferrite keeps the PDF with your pictures and adds a link to it in the note, shown as a small PDF chip. Click the chip to open the PDF's page. In the web app the PDF opens right there in your browser's viewer, with buttons to open it in a new tab or download it. On a computer or a phone, tap **Open in PDF viewer** to see it in your usual PDF app. A file that only pretends to be a PDF is refused.

**Big pictures.** When you add a picture that is very large (longer than 2000 pixels, or bigger than 1 MB), Ferrite first asks whether to shrink it, and shows how big it is now and how big it would be. Shrinking is ticked by default. The picture keeps its format and is made 2000 pixels on its longer side, which also removes hidden details such as where a photo was taken. Small pictures, GIFs (so animations keep moving) and PDFs are never changed. Tick "Don't ask again" to keep your answer; you can change it later in Settings → Pictures.

Notes save by themselves as you type.

**Syncing while you type.** Ferrite saves your typing on this device within a second. It sends it to your other devices after about 10 seconds without typing, or every 30 seconds while you keep typing, so the server doesn't keep a version for every few words. Leaving the note, switching to another app, tab or window, closing the vault, or pressing Sync now sends it straight away. Quick changes such as ticking an item on a shared list, adding a note or renaming one go out at once too. While a change is waiting, the sync indicator says “Saved · syncing soon”.

## Making your own theme

Open Settings, then **Theme editor**. Pick **Light** or **Dark** at the top to choose which of your two themes you are changing. The presets stay as they are: your first change makes a copy of your own.

**Six colours.** A theme starts as six colours: **Page** (the paper everything sits on), **Text**, **Accent** (buttons, tags, checkboxes), **Links**, **Headings**, and **Code & quotes**. Click one to change it. Ferrite works out everything else from them: the shades of the sidebar and panels, faded text, lines, the highlight behind selected text, the box around code, and the colours inside code, always keeping text easy to read.

**Click the sample.** The sample note beside the colours shows your theme as you go. Click any part of it, a heading, a link, a tag, a quote, a word in the code, and the colour that paints it opens. Hold the pointer over a part to see its name.

**Choosing a colour.** Slide **Hue** around the rainbow, **Vividness** from grey to strong, and **Lightness** from dark to light. You can also type or paste a colour, such as `#3366cc` or `rgb(51, 102, 204)`. Below are the theme's own colours and the ones you used lately on this device. Where the browser can, **Eyedropper** picks a colour from anywhere on the screen.

**The whole palette.** Four sliders change all six colours together: **Warmth** (cooler or warmer), **Brightness**, **Colourfulness** and **Contrast**. While you drag, only the sample changes; let go to use it. **Reset** goes back to where you started.

**Easy to read?** If some text would be hard to read on its background, a note says so, and **Fix** changes its lightness just enough. It's only advice: you can save the theme either way.

**A light or dark version.** **Make the dark version** (or **Make the light version**) turns your colours around into a matching theme of the other kind, saved as a theme of its own that you can change afterwards. Ferrite then offers to use the two as your light and dark themes.

**Starting fresh.** **New theme…** shows every preset and your own themes as little cards in their colours. Pick one to start from a copy of it. The same place has three more ways to begin, and whatever you pick opens here, ready to change.

**Make your own.** *From a picture…* finds the main colours of a photo or painting you like and suggests a few light and dark themes, and *From a colour…* builds themes around one colour and a mood (Calm, Matching, Contrasting or Vivid); press **Shuffle** for other ideas, then **Create theme**.

**Themes from elsewhere.** *Import a file…* (and Settings → Import a theme) also takes Base16 and Base24 colour schemes (the files in the tinted-theming gallery) and terminal themes, like the ones you can download from https://terminalcolors.com/ for Alacritty, Ghostty, Warp or iTerm2. Ferrite turns them into a full theme that stays easy to read.

**Feel.** Below the colours, the Feel section sets how notes read: pick fonts by how they look (Clean, Classic, Typewriter, Handwritten, Rounded or your own), and set the text size, line spacing, page width and how round the corners are. The feel is saved in the theme, so a note or a shared theme file that uses the theme looks the same. Your own Interface font (Settings → General) is always used instead of a theme's fonts, and a theme's text size makes your own text size bigger or smaller from there. Fonts are never downloaded: Ferrite uses fonts already on your device.

**Advanced.** **Advanced** lists every colour a theme can set, one by one, and **TOML** shows the theme as text, in the format of the Helix editor. A colour you set by hand there stays as you set it when you change the six colours later; **Reset** next to it hands it back to the six.

## A look for a note

Any note can have a look of its own: different colours, a picture behind the text, and a border. Open the note's actions menu (⋯ beside its title) and choose **Appearance…**. What you pick shows on the note straight away; **Apply** keeps it, **Cancel** puts it back. Only that note changes: the sidebar and the rest of the app keep your usual theme. Everyone who opens the note, on any device or in a shared folder, sees the same look.

- **Theme.** Pick one of the presets, one of your own themes, or a theme file from the vault. **Use my normal theme** takes it away again. A note's theme keeps its own light or dark colours, whatever the app is set to.
- **Background picture.** **Choose a picture…** adds one next to the note (big pictures are offered a shrink first), or pick one that is already in the note's folder. The picture stays still while the text scrolls over it. The text sits on a panel in the theme's background colour; the slider sets how see-through it is (85% opaque to start with). On a wide screen the picture shows on both sides of the text.
- **Border.** **Frame** draws a thin line around the note, **Card** makes it a rounded card with a soft shadow, and **Notebook** adds a margin line at the left, like a page of ruled paper.

**Theme files.** A theme can also live in the vault as a file ending in `.toml`, in the same format as the themes in Settings. A note looks for its theme first in its own folder, then in the folders above it, then among your own themes, then among the presets. So a theme file in a shared folder works for everyone the folder is shared with. Theme files always show in the sidebar, with a little palette, even when attachments are hidden. Open one to see a sample in its colours, **Save to account** to add it to your own themes, or **Edit** to change it. In a note's Appearance window, the link icon next to a vault theme shows its file.

**Sharing a look.** When you pick one of your own themes for a note in a shared folder, Ferrite offers to copy the theme into the folder so the people you share with see it too. Sharing a folder whose notes use your own themes offers the same. A note shared on its own has no folder to carry a theme, so the people you share it with see their own theme. **Copy to this vault** next to one of your themes puts a copy beside the note, so the vault carries the theme wherever it goes.

## Kinds of notes

The sidebar has a page for each.

- **Notes**: anything you write. Make one with **New…** in the sidebar or **New note** on the Home page.
- **Daily notes**: one note per day, for a journal or a running log. **Today** in the sidebar (or **Ctrl+Shift+D**) opens today's, creating it the first time.
- **To-dos**: any checkbox in any note. The **Todos** page collects them, groups them by date and can filter them by status or tag. Ticking one there ticks it in its note.
- **Sparks**: living lists, like groceries or things to pack. See *Sparks* below.
- **Tags**: type `#` and a word anywhere in a note, like `#recipes`. Tap a tag to see every note that has it; the **Tags** page lists them all.
- **Tags under a note.** Below a note (in the side panel on a wide screen), **+ Tag** adds a tag: type to pick one you already use (most used come first), or a new name to create it. Each tag in the note's `tags:` list has a **×** to remove it, and Ctrl+Z takes a change back. A tag written in the text itself is marked **in text**; click it to see where it is, and change it there.
- **Topics**: a note that a group of notes belongs to. Add one on the **Topics** page and write what it's about. A note belongs to a topic when it links to it, when you add the topic in the note's **Topics** row (below its tags: **+ Topic** suggests your topics as you type, or **Create topic** makes a new one; **×** takes the note out again), or when it is in a folder of the topic. A topic's page lists all of them. Use a topic instead of a tag when the group deserves a page of its own.
- **A topic for a folder.** In a folder's menu, **Notes here belong to a topic…** picks or creates a topic: every note in that folder and its sub-folders belongs to it, notes added later too, without changing the notes. Their Topics row says **from the folder …**. Change or remove it from the same menu. A topic can be in another topic; its page then lists it under **Sub-topics**.

## Dates

**Giving a to-do a date.** In Live mode, type `@` after a checkbox's text and pick a day, or keep typing a phrase and press Enter: `@today`, `@tomorrow`, `@fri`, `@next week`, `@dec 3` or `@+2w` (two weeks from now). The date shows as a small label; tap it to change it.

**Where dates show up.**

- The **Todos** page groups open to-dos into Overdue, Today, This week, Later and No date.
- **Upcoming** on the Home page lists what's due today and in the next three days. Tick things off right there.
- When something is late, a red "overdue" link beside Upcoming opens everything past its date.
- A daily note shows what's due that day above its text.

**A whole note can be due**, not just a line in it. See *Under the hood* for how.

## Sparks

A spark is a list that never closes: groceries, ideas for a project, things to pack. Items come and go; the list stays. A new vault comes with one called Groceries to start from.

**The list.** A spark opens as a list. **Edit** at the top shows its text; **List** goes back.

- **Add** an item in the box below the list and press Enter. End it with a date like `@fri` to give it one.
- **Swipe** an item right to tick it, left to delete it. With a mouse, drag it sideways.
- **Drag** an item by its handle to move it. With a keyboard, Alt+Up and Alt+Down.
- **Change an item's words**: hold it for a moment (on a phone), double-click it (with a mouse), or choose **Edit text** in its ⋯ menu. Press Enter to keep the change, or Escape to leave it as it was.
- Use an item's ⋯ button for more: Edit text, Move up or down, Move to section, Move to spark, Turn into note, Delete.

**Done.** A ticked item moves to **Done** at the bottom. Tick its box there to bring it back. **Clear done** (in the ⋯ menu above the list) deletes everything in Done, and you can undo it.

**Suggestions.** The add box suggests items from Done as you type. Typing an item that's already in Done brings it back instead of adding it twice, so a shopping list fills itself in.

**Reset list.** For packing lists and routines: ⋯ above the list, then **Reset list**, puts everything from Done back on the list.

**Sections.** A heading in a spark starts a section, like Produce or Pantry. Drag items between sections, or pick a section beside the add box. A ticked item remembers its section and goes back there.

**Turn into note** makes an item its own note and leaves a link to it on the list. **Move to spark** moves it to another list.

**Adding from anywhere.**

- **Ctrl+Shift+P** then `a` adds to any spark without opening it.
- Make one spark your **Inbox** with "Make this my Inbox" in its ⋯ menu. Then `a` goes straight to it.
- In Live mode, type `/add` at the end of a line with text to send that line to your Inbox.
- **Pin** a spark (or any note) to keep it at the top of the sidebar: "Pin to the sidebar" in its ⋯ menu, or `p` in the command menu.
- The Home page shows the three sparks that changed most recently, each with its own add box. **All sparks** there opens the Sparks page with the rest.

## Getting around

**The command menu** (**Ctrl+Shift+P**) does most things with one key:

| Key | What it does |
| --- | --- |
| `f` | Find a note by name |
| `?` | Search inside notes |
| `t` | Go to a tag |
| `i` | Insert into the note |
| `a` | Add to a spark |
| `p` | Pin this note to the sidebar |
| `n` | New note |
| `d` | Today's note |
| `l` | Copy link to this note |
| `o` | Open a Ferrite link… |
| `.` | Settings |
| `v` | Switch vault |
| `k` | Keyboard shortcuts |
| `m` | Import from Notion… |

**Shortcuts** that work anywhere:

| Shortcut | What it does |
| --- | --- |
| Ctrl+K | Find a note, or search all your notes |
| Ctrl+Shift+P | Open the command menu |
| Ctrl+Shift+D | Open today's note |
| Ctrl+E | Switch the editing mode |
| Ctrl+, | Settings |
| Ctrl+S | Save now (notes also save by themselves) |

On a Mac, use ⌘ instead of Ctrl. Settings → Keyboard shortcuts (or `k` in the command menu) lists every one.

**On a phone**, the ☰ button at the top left opens the sidebar, with your notes and pages. The button at the top right opens the command menu: tap `f` to find a note, `?` to search, or `i` to insert something where you're typing. On Android, the Back button goes back through the notes and pages you opened. Press and hold text to select it; the phone's Cut, Copy, Paste and Select all bar appears. If your password manager doesn't suggest your Ferrite login in the Android app, add `dioxus.index.html` as a second website address on that login: that's the name the app's built-in page shows to password managers.

**The sidebar.**

- **New…** makes a note. Its dialog lets you pick **Note**, **Spark** or **Topic**. Type a name, with `/` for folders (`Work/Plan`); the line under the name shows where it will go.
- **Where new notes go.** No kind of note has a folder of its own. Started from a folder (its **+**, or **New note here** in its menu), a new note goes in that folder. Otherwise it goes where you last put one of the same kind on this device (a new spark beside your last spark), or at the top of your notes the first time. The folder is already filled in, so you can see it and change it. The arrow beside **New…** also offers today's daily note and **Folder**, which makes a folder on its own: it shows in the sidebar right away and stays there, empty, until you put something in it. Deleting a folder's last note keeps the folder. An empty folder is only on the device you made it on; it reaches your other devices with its first note.
- The **+** beside Todos, Sparks and Topics makes one of those right away. A to-do from Todos' **+** goes at the end of today's daily note.
- Opening a link to a note that doesn't exist yet asks what to make: a note, a spark or a topic, with the link's name, so the link finds it. It goes in the same folder as the note with the link.
- Below the pages are all your folders and notes. Sparks show a list icon, topics a stack and daily notes a calendar. Pictures and other files that aren't notes are left out of the list until you turn on the paperclip button above it (**Show attachments**); they then show, greyed, in their folders. A folder with nothing but such files in it shows up with them. The paperclip is remembered for each vault on each device.
- **A folder's page.** Click a folder's name to see what's in it: its folders first, then its notes (and its other files while the paperclip is on), with when each note last changed. The path above the name takes you to the folders above it, up to the vault itself. **New note here**, **New spark here** and **New folder** sit at the top, and the folder's own ⋯ offers its topic, sharing, rename or move, and delete. Right-click a row (on a phone, tap ⋯) for the same menu as in the sidebar. The little arrow beside a folder in the sidebar only folds and unfolds it.
- **Right-click** a note or folder (or press Shift+F10 on it) for its menu: open, new note here, duplicate, pin, share, rename or move, delete, and for a folder a topic for its notes. Deleting a folder deletes everything in it, after telling you how much that is. On a phone, hold the row or tap ⋯.

**At the bottom of the sidebar** are the sync button, Settings (⚙) and Close vault (⏏), which takes you back to your list of vaults. On a computer there's a command menu button there too.

## Sync and sharing

Ferrite works offline, and nothing leaves this device until you turn on sync.

**Your account.** Open Settings (⚙) and look under **Account**, or use the sync button at the bottom of the sidebar (it says "Sync off" until you sign in), and create an account. Once you're signed in, Settings → Account shows who you are signed in as, on which server, whether sync is up to date, and buttons for your devices, your password and signing out. To get your notes on another device, choose "Get my notes from another device" on its list of vaults (Close vault, ⏏, gets you there) and sign in with the same account.

**Your vaults.** Close vault (⏏) shows the list of your vaults. Each one's **⋯** shows whether it's personal or shared and when it last changed, and offers **Rename…**, **Remove from this device…**, **Delete for everyone…** (if it's yours) or **Leave…** (if someone shared it with you). Removing a folder of notes from the list leaves the folder and its notes on your computer; a vault kept inside the browser or the phone app is deleted from this device, and Ferrite says first whether it's still in your sync account. When you're signed in, vaults in your account that aren't on this device are listed too.

**Vault names.** A vault that syncs shows the name of the synced vault everywhere in Ferrite. Renaming it (its ⋯ on the vault list, if it's yours) renames it on all your devices and renames its folder too; on a computer you can untick "Also rename the folder". If a vault's folder has a different name from the vault, its ⋯ offers **Rename folder to** the vault's name. "Get my notes from another device" marks vaults that are already on this device, and under "In your sync account" vaults with the same name show when they were created.

**Already have the notes in a folder?** On a computer, **Get my notes from another device → Use a folder that already has these notes** connects that folder to your synced vault. Notes that are the same are kept as they are, ones only in the folder are added to the vault, ones only in the vault are downloaded, and a note that differs is kept both ways. Nothing is deleted and nothing is doubled.

**Bring notes from Notion.** In Notion, export as “Markdown & CSV”. Then **Settings → Bring in notes → Import from Notion…** (or `m` in the command menu) and choose the .zip (on a computer, an unzipped folder works too). Pages keep their titles and sub-pages, links become Ferrite links, pictures sit beside their notes, and each database becomes a folder of notes with an overview table. Nothing in your vault is replaced.

**Your recovery phrase.** When you create an account you get a **recovery phrase**. Keep it somewhere safe: it's how you get back into your notes if you lose your devices, and nobody else can recover them for you.

**Deleting your account.** Settings → Account → Account and sync… → Delete account…. If you own a vault, shared folder or shared note that other people are members of, it's listed there first: offer it to one of its members (it's theirs once they accept; until then it says "Waiting for … to accept") or delete it for everyone. **Delete my account** works once none of them is yours. Notes on your devices stay. Without the app, the web app's address followed by `/delete-account` explains it all.

**Sharing.** Once you're signed in, click ⇪ next to a folder or note in the sidebar (or Share… in a note's ⋯ menu). Type the email address of the person's Ferrite account, or click their name if you've shared with them before, choose whether they can edit or only read, and press Share. They'll see it the next time they open Ferrite. A note shared on its own takes the pictures and files it shows or links to along, and those you add to it later; one you take out of the note stops being shared after a few minutes, but stays in your vault.

**When someone shares with you.** A note appears at the top of the page saying who shared what. Press **Accept**: it appears in your vault as a new folder with that name, and the sidebar opens on it. Its notes arrive once the other person's Ferrite has shared the keys (usually the next time they have it open). **More…** lets you put it somewhere else or keep it as a separate vault; **Decline** says no; **Later** hides the note for now.

**Sharing a spark.** A spark in a shared folder, or a spark you share on its own, is a list several people can use at once, like a family grocery list. Everyone's ticks and new items show up on the others' devices within about a minute, even with the list open. If two of you change the list at about the same time, Ferrite combines both sets of changes, so nobody's ticks get lost. Only when the changes really can't go together (say, both of you renamed the list differently) do you get a second copy marked "conflict" next to it, as with notes. A spark shared with you read-only says so at the top.

**Links to notes.** **Copy link** (in a note's ⋯ menu, its menu in the sidebar, or the command menu) copies a link to the note. Send it to someone who has the same shared folder: clicking it opens the note in their Ferrite, wherever the folder is in their vault. A link doesn't give anyone access; people without the note just get a message. In the desktop app, use Go → Open Link…, or paste the link into the quick switcher.

**If Ferrite asks you to sign in again**, your notes and any changes that haven't uploaded yet are still on the device. This happens when the device was removed under Devices on another device, when the account's password was changed, or after a month without syncing. A lost connection or a server update doesn't sign you out: Ferrite just tries again later.

**Vault names are private.** The names of your vaults and shared folders are encrypted like your notes: the sync server can't read them. Everyone in a shared vault or folder sees its name, and an invitation shows it before you accept. Older versions of Ferrite show every vault as "Vault" (or "Shared vault"); update to see the names.

**Renaming a vault or a share.** Settings → Account → **Account and sync…** → This vault → **Rename…**, or **Rename…** in a share's **Sharing…** window. Only the owner can rename. Everyone in it sees the new name, including people who haven't accepted yet. A folder someone already added to their vault keeps its folder name.

**Who can read what.** Notes, pictures, file names, vault names and tags are encrypted on your device before they're sent. Only you and the people you share with can read them. The server stores them but can't read them; it does see things like how many files you have, their sizes and when they change.

**History.** If you sync, your sync server keeps earlier versions of your notes for a while (at least 30 days, and always the last 10). Choose History… in a note's ⋯ menu to see them, newest first, with when and on which device each was saved. Pick one to read it, or Show changes to see what is different from the note now. Restore this version makes it the note's text again — the text it replaces stays in History, so nothing is lost. Pictures have History… too, on the picture's page. In something shared with you read-only you can look at old versions but not restore them. Old versions are opened on your device; the server can't read them.

**Recently deleted.** While you sync, the sidebar has Recently deleted: notes and files deleted in the last while (about 90 days) that can still come back. Restore puts a file back where it was; if that name is taken, it gets a number. A note that was only renamed or moved says where it is now. Clearing version history on the storage page removes what History and Recently deleted can bring back.

**When other programs change your notes folder.** Edits other programs make to your notes sync like your own. If many files disappear without Ferrite deleting them (for example, a folder deleted in your file manager, even while Ferrite was closed), Ferrite pauses syncing instead of deleting them on your other devices too. The sync button then says "Sync paused — review changes": click it to see what disappeared, then choose "Yes, they're deleted — sync it" or "No, bring them back" (Ferrite downloads them again from your sync server, with any changes made on your other devices). "Later" keeps syncing paused. A few files deleted elsewhere still sync as usual, and Recently deleted can bring them back.

New files another program puts in a synced vault wait for you: a note says how many appeared, and Review lets you pick which to add. The ones you leave out stay on this device only, shown greyed as "not in vault"; right-click one and choose Add to vault to sync it later. Temporary files of other programs are ignored. If a note, picture or other file your notes link to is renamed or moved outside Ferrite, Ferrite tells you which links now point to nothing and offers to point them to the renamed file, restore the old one (if you sync), or leave them. When a whole folder was moved, one button fixes all its links.

**What's new** in each update is under Settings → Changelog, and in [CHANGELOG.md](../CHANGELOG.md).

## Updates

**On a computer,** Ferrite looks for a new version once a day and when it starts. When there is one, a note at the top of the window says so.

- **Linux (AppImage):** choose **Update now**. Ferrite downloads the new version, checks that it really comes from Ferrite and arrived complete, and puts it in place of the old one; then choose **Restart now**. If Ferrite can't replace its own file (for example, you installed it some other way), the note offers **Download** instead.
- **Windows:** choose **Download** and run the installer. It updates Ferrite where it is installed. Windows may say "Windows protected your PC" because the installer isn't signed: choose **More info**, then **Run anyway**.

Updating never signs you out, and your vaults, settings and themes stay as they are.

**Settings → Updates** shows which version you have and has **Check now**. Turn off **Check for new versions automatically** to stop the daily check. New versions are downloaded from GitHub, which sees your computer's IP address when Ferrite checks; nothing about your account or your notes is sent.

**Ferrite in your applications menu** (Linux AppImage). The first time you start the AppImage, Ferrite asks once whether to add itself to your applications menu, with its icon in the dock. You can add or remove it any time in Settings → Updates. The entry keeps working when Ferrite updates itself, and if you move the AppImage file, Ferrite fixes the entry the next time you start it. If you delete the entry yourself, Ferrite leaves it deleted.

**In a browser,** when the server has a new version of Ferrite, a note says "A new version of Ferrite is ready" with **Reload**. Ferrite never reloads by itself, so you can finish what you're typing first.

**On Android,** install the new version when you get it.

**"This version of Ferrite is too old for your sync server."** A sync server can ask for a newer app. Ferrite then says so, with a link to the new version. Your notes stay on your device and nothing is lost; syncing starts again once you've updated.

## Under the hood

For the curious. You never need any of this.

**Notes are plain files.** Each note is a Markdown file (`.md`) in a folder: your vault. Folders in the sidebar are real folders. Pictures sit next to the notes that use them (older vaults may still have an `Attachments` folder, and it keeps working), daily notes in `Daily/` (named like `2026-11-24.md`). Other notes go wherever you put them. When your notes are in a folder on your computer, any text editor can open them too.

**Frontmatter.** A note can start with a block of settings between two `---` lines:

```yaml
---
type: spark
tags: [recipes, family]
topics: [Cooking]
due: 2026-12-01
pinned: true
inbox: true
theme: dusk
background: beach.jpg
border: card
panel: 70
---
```

- `type`: `spark` or `topic` (leave it out for an ordinary note)
- `tags`: tags for the whole note, as well as any `#tags` in the text
- `topics`: the topics the note belongs to, by name
- `folders`: on a topic, the folders whose notes all belong to it (like `folders: [Grimoire/Tarot]`)
- `due`: the date the whole note is due
- `pinned`: shows the note at the top of the sidebar
- `inbox`: makes this spark your Inbox
- `theme`: the note's own theme, by name (a `<name>.toml` theme file in the note's folder or a folder above it, one of your themes, or a preset such as `paper` or `dusk`)
- `background`: a picture in the vault, written like a picture link (next to the note: just its name). Web addresses are ignored
- `border`: `frame`, `card` or `notebook`
- `panel`: how opaque the text's panel is over the background picture, from 50 to 100 (85 if left out)

A value Ferrite can't use is ignored and listed on the Frontmatter problems page.

**Due dates in the text.** The date picker writes the date after the to-do like this:

```markdown
- [ ] Renew passport @due(2026-12-01)
```

**Sparks in the text.** A spark's items are its top-level checkboxes. Ticked ones sit under a last heading called `## Done`. An item ticked in a section remembers it in brackets at the end:

```markdown
# Groceries

## Produce
- [ ] Apples

## Done
- [x] Spinach (Produce)
```

**Code** in fenced blocks is highlighted:

```rust
fn main() {
    println!("Hello, Ferrite!");
}
```

**Diagrams** are written in Mermaid:

```mermaid
graph LR
  Idea --> Note --> Link
```

**Footnotes** work too.[^1]

[^1]: Like this one.
