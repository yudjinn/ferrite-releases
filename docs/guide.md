# Ferrite guide

How Ferrite works, for looking things up. This is the same text as the **Reference** page built into the app (Settings → Help and about → Reference), as of version 0.1.21.

## Writing

**Ways to look at a note.** A note opens in **Write**. The others are in the note's **⋯** menu, at the top right:

- **Write**: one page where formatting shows as you type. The paragraph you're in shows its plain text.
- **Read only**: the finished note.
- **Markdown**: only the plain text.
- **Split**: plain text and the finished note side by side (not on a phone).

**Ctrl+E** switches between Write and the one you used before. Ferrite opens notes the way you chose last.

**Around a note.**
- **The panel beside it** (on a phone or in a narrow window, tap the line under the note, or ⋯ → **Tags, topics and links**) starts with **On this note**: the note's headings, indented by level. Click one to go straight to it, in any view (in Markdown the cursor goes to that line); the heading you're reading is highlighted as you scroll. Then come its **Tags**, **Topics**, **Links**, **Backlinks** and, when there are some, **Broken links**. On a phone, the end of a note also says where it is mentioned.
- **The + at the bottom right** adds a to-do, a line of text or a heading to the end of the note.
- **Word count.** The number of words shows quietly at the top right of the page. It counts the note's text, not the fields at its top.
- **Saved and synced.** At the top right of a note: **Saved** once it's saved on this device; with sync on, **Synced** once the change is uploaded (**Syncing…** while it goes). A sync problem shows there too; click it to see what to do.
- **Properties.** A note's fields at its top (tags, a cover picture…) show as a folded **Properties** line in Write; click it to see and edit them. It starts folded each time you open a note.
- **On a sheet.** **Settings → Look → Show notes on a sheet** puts the open note on a page with a little space around it, in your theme's colours (off unless you turn it on; this device only). A note with its own border or background picture keeps its own look instead.

**The `/` menu.** In Write, type `/` at the start of a line or after a space for headings, lists, checkboxes, quotes, tables, pictures, dividers, links to other notes, web links, code, diagrams and due dates. It works in the middle of a to-do or list item, in a heading, and in a spark's **+** or an item you're editing too. In the middle of text it lists Link to a note, Web link and Due date first, and puts things that need their own line (headings, tables, checkboxes) on a new line below. Keep typing to narrow it down, then press Enter or Space, or tap one (in the middle of text, Space just types a space). A `/` inside a word (and/or, 3/4, web addresses) stays text, and so does a space typed right after the `/`. In any view, **Ctrl+Shift+P** then `i` inserts the same things where the cursor is.

**Web links.** **Web link** in the `/` menu asks for a name and an address and writes `[name](address)`. Selected text becomes the name; only http(s) addresses work. Pasting a web address over selected text also makes it a link (Ctrl+Z gives the plain text back).

**Callouts.** Start a quote with a kind in brackets to make a coloured box with an icon and a title:

```
> [!tip] Good to know
> The text of the tip.
```

Leave out the title and it shows the kind's name. The kinds are note, abstract (or summary, tldr), info, todo, tip (or hint, important), success (or check, done), question (or help, faq), warning (or caution, attention), failure (or fail, missing), danger (or error), bug, example and quote (or cite); any other word shows as a note. A callout can hold lists, to-dos, links and other callouts. Type **/callout** to add one.

**Sections that fold.** Put `-` after the kind (`> [!faq]- Why?`) and the callout starts folded; `+` starts it open. Click the title to open or fold it. For a plain folding section use **/collapsible section**, which writes:

```
<details>
<summary>Details</summary>

Text that can be folded away.

</details>
```

Leave a blank line after the summary line and before `</details>`. Folding only changes what you see, never the note.

**Highlights.** `==like this==` highlights text. **/highlight** puts the marks around the text you selected.

**Math.** Write formulas in LaTeX: `$x^2 + y^2$` inside a line, and

```
$$
\frac{a}{b} = c
$$
```

for a formula on its own. **/math** and **/math block** add them. Amounts of money stay as they are: "$5 and $10" isn't a formula (no space just inside the `$`, and no digit straight after the closing one). A formula Ferrite can't read shows as written, in grey; rest the mouse on it to see why.

**Comments and block links.** Text between `%%` marks (`%%a note to self%%`) is hidden when you read the note; Markdown still shows it. A block id at the end of a line (`^my-id`) is hidden too, and `[[Note#^my-id]]` opens the note at that line.

**Tables of any size.** Table gives 3 columns and 2 rows under the header row. Type a size after it for another: `/table 4x3` makes 4 columns and 3 rows (`4×3` and `4 3` work too, up to 20 by 20). The menu shows the size as you type it. Press Enter to add the table; Space adds it once both numbers are typed.

**Done with a paragraph?** In Write, press Escape, or click outside the note (the sidebar, the bar at the top), and the paragraph you were editing shows formatted again. Type or click to carry on where you were. Escape and then Tab moves on to the next thing on the page.

**Formatting.** Write turns these into formatting as you type:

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

Enter at the end of a list item starts the next one. Tab and Shift+Tab indent and outdent it. In a numbered list, the numbers after it update by themselves when you add, remove or paste items; a list where every item has the same number stays that way. In Markdown, press Escape and then Tab to leave the text with the keyboard.

**Links between notes.** Put a note's name in double brackets, like [[Welcome]]. In Write, typing `[[` suggests names. Pick one with Enter or Tab and the cursor waits right after the name: type `#` to pick one of that note's headings (the link then goes straight to that part of the note, like `[[Reference#Sparks]]`), `|` to show the link under other words, or press Tab to carry on after the link. `[[#` suggests the headings of the note you're in. A link to a note that doesn't exist yet offers to create it when you open it. In the panel beside each note, **Backlinks** lists the notes that link to it.

**Peek, cards and notes inside notes.**
- **Peek:** rest the mouse on a link to another note for a moment: a small preview shows the start of the note (or the part `[[Note#Part]]` points to), its picture and **Open**. On a phone, press and hold the link and choose **Peek**.
- **A note inside a note:** `![[Note]]` on a line of its own shows that note here, framed, with its name on top (click the name to open it). `![[Note#Part]]` shows just that part.
- **A card:** `![[Note|card]]` on a line of its own shows the note as a card with its picture, name and first lines; click it to open the note. `![[Note|card no-text]]` leaves out the text, `![[Note|card no-title]]` the name, and `![[Note|card no-title no-text]]` shows just the picture. Right-click a card (on a phone, press and hold it) for **Show name** and **Show text**. The picture is the note's `cover:` (see *Under the hood*), or else its first picture.
- Type **/card** or **/embed** and pick a note to add one. Right-click a link, card or note inside a note (on a phone, press and hold it) and choose **Show as link**, **card** or **embedded** to switch; Ctrl+Z takes it back. A note that shows itself, or two notes that show each other, appear once and then as a link.

**Columns.** Type **/columns** on an empty line to put two parts of a note side by side (**/columns 3** or **/columns 4** for more), then write in each column as usual. On a phone the columns sit one above the other. In the text, columns are three short lines: `::: columns` before them, `+++` between them and `:::` after them. Delete those lines and the parts go back to one after another.

**Live lists.** Type **/live list** (or pick **Live list** in the command menu) to add a list that gathers notes and to-dos for you. It is a few lines you can also type yourself:

````
```list
tag: work
show: todos
```
````

- `tag: work` lists the notes tagged `#work`, and tags under it like `#work/client`. `topic: Garden` lists the notes of that topic, as its page shows them. `folder: Projects` lists the notes in that folder and the folders inside it. With several of these lines, a note has to match them all.
- `show: notes` lists just the notes. `show: todos` lists their open to-dos, soonest due first, each with the note it's in. `show: all` (the default) lists each note with its open to-dos under it. In a spark, only the dated items are listed.
- Tick a to-do in the list and it's ticked in its own note. Click a note's name to open it. The note holding the list is never in it.
- The list is made fresh each time you open the note and keeps up while it's open. Only the lines you typed are saved in the note, so it syncs like any text and other Markdown apps show those lines as they are.
- To change it in Write, click the list's title bar to see its lines. In Markdown it's just the lines. Long lists stop at 50 notes or 100 to-dos, then say how many more there are.

**Videos, music and maps.** A YouTube, Vimeo, Spotify or OpenStreetMap link on a line of its own shows as a player. Nothing loads until you tap **Load player**; only then does that service learn anything (your IP address and what you play). **Settings → Writing → Load embedded players automatically** loads them when you open the note (this device only). A Google Maps link with coordinates shows on an OpenStreetMap map; Spotify plays 30-second previews here. On Linux, YouTube links show as a card with **Open in YouTube**.

**Pictures.** Paste a picture (Ctrl+V), drop it onto a note, or pick one with Image in the `/` menu. PNG, JPEG, GIF (animated ones move), WebP and SVG all work, up to 25 MB each. Ferrite saves the picture in the same folder as the note you add it to, under its own name. Adding the same picture again to a note in that folder reuses the file; adding it in another folder puts a copy there.
- **Copying a picture from a note.** Copy a picture shown in one note (right-click, Copy Image) and paste it into another. In the same folder Ferrite links the same file; in another folder it copies the file next to that note. Either way an animated GIF stays a GIF. A picture copied from a web page is pasted as the still image your browser copies (Ferrite never downloads it from the site).
- **Moving a note takes its pictures along.** Move a note to another folder and the pictures only it uses go with it. Pictures another note also uses are copied, so both notes keep theirs. Moving a whole folder moves everything in it. Links keep working.
- **Looking at a picture.** Click it on the Attachments page (or in the sidebar's file list, once the paperclip above the list shows attachments) to see it large (click the picture for its actual size), with its size, the notes that use it, and Rename, Delete and Copy markdown. Renaming updates every note that uses it.
- **The Attachments page** (in the sidebar) shows every picture in your notes, grouped by folder, with how much space they take and how many notes use each. Sort by name or size, or show only the unused ones. A note's actions menu (⋯ at the top right) shows "Attachments" when the note has pictures, to see just those.
- **Unused pictures stay until you delete them.** Ferrite never deletes a picture by itself, even when no note uses it any more. Find them with "Unused only" on the Attachments page, or "Review unused attachments" in Storage and usage.

**PDFs.** You can add PDFs the same way as pictures: paste, drop, or use the `/` menu's Image item. Ferrite keeps the PDF with your pictures and adds a link to it in the note, shown as a small PDF chip. Click the chip to open the PDF's page. In the web app the PDF opens right there in your browser's viewer, with buttons to open it in a new tab or download it. On a computer or a phone, tap **Open in PDF viewer** to see it in your usual PDF app. A file that only pretends to be a PDF is refused.

**Picture sizes.** Add a width after a `|`: `![[photo.png|300]]` shows the picture at most 300 pixels wide, `![[photo.png|300x200]]` at most 300 wide and 200 high, and `![A photo|300](photo.png)` works too. Pictures never get bigger than they are, or wider than the note.

**Big pictures.** When you add a picture that is very large (longer than 2000 pixels, or bigger than 1 MB), Ferrite first asks whether to shrink it, and shows how big it is now and how big it would be. Shrinking is ticked by default. The picture keeps its format and is made 2000 pixels on its longer side, which also removes hidden details such as where a photo was taken. Small pictures, GIFs (so animations keep moving) and PDFs are never changed. Tick "Don't ask again" to keep your answer; you can change it later in **Settings → Writing → Big pictures**.

Notes save by themselves as you type.

**Syncing while you type.** Ferrite saves your typing on this device within a second. It sends it to your other devices after about 10 seconds without typing, or every 30 seconds while you keep typing, so the server doesn't keep a version for every few words. Leaving the note, switching to another app, tab or window, closing the vault, or pressing Sync now sends it straight away. Quick changes such as ticking an item on a shared list, adding a note or renaming one go out at once too. While a change is waiting, the line under your vault's name says “Saved · syncing soon”, and the note's status says **Saved** until it's uploaded, then **Synced**.

## Making your own theme

Open **Settings → Look** and choose **New theme** or **Edit the theme in use**. Pick **Light** or **Dark** at the top to choose which of your two themes you are changing. The presets stay as they are: your first change makes a copy of your own.

**Six colours.** A theme starts as six colours: **Page** (the paper everything sits on), **Text**, **Accent** (buttons, tags, checkboxes), **Links**, **Headings**, and **Code & quotes**. Click one to change it. Ferrite works out everything else from them: the shades of the sidebar and panels, faded text, lines, the highlight behind selected text, the box around code, and the colours inside code, always keeping text easy to read.

**Click the sample.** The sample note beside the colours shows your theme as you go. Click any part of it, a heading, a link, a tag, a quote, a word in the code, and the colour that paints it opens. Hold the pointer over a part to see its name.

**Choosing a colour.** Slide **Hue** around the rainbow, **Vividness** from grey to strong, and **Lightness** from dark to light. You can also type or paste a colour, such as `#3366cc` or `rgb(51, 102, 204)`. Below are the theme's own colours and the ones you used lately on this device. Where the browser can, **Eyedropper** picks a colour from anywhere on the screen.

**The whole palette.** Four sliders change all six colours together: **Warmth** (cooler or warmer), **Brightness**, **Colourfulness** and **Contrast**. While you drag, only the sample changes; let go to use it. **Reset** goes back to where you started.

**Easy to read?** If some text would be hard to read on its background, a note says so, and **Fix** changes its lightness just enough. It's only advice: you can save the theme either way.

**A light or dark version.** **Make the dark version** (or **Make the light version**) turns your colours around into a matching theme of the other kind, saved as a theme of its own that you can change afterwards. Ferrite then offers to use the two as your light and dark themes.

**Starting fresh.** **New theme** shows every preset and your own themes as little cards in their colours. Pick one to start from a copy of it. The same place has three more ways to begin, and whatever you pick opens here, ready to change.

**Make your own.** *From a picture…* finds the main colours of a photo or painting you like and suggests a few light and dark themes, and *From a colour…* builds themes around one colour and a mood (Calm, Matching, Contrasting or Vivid); press **Shuffle** for other ideas, then **Create theme**.

**Themes from elsewhere.** *Import a file…* (and **Settings → Look → Import a theme**) also takes Base16 and Base24 colour schemes (the files in the tinted-theming gallery) and terminal themes, like the ones you can download from https://terminalcolors.com/ for Alacritty, Ghostty, Warp or iTerm2. Ferrite turns them into a full theme that stays easy to read.

**Feel.** Below the colours, the Feel section sets how notes read: pick fonts by how they look (Clean, Classic, Typewriter, Handwritten, Rounded or your own), and set the text size, line spacing, page width and how round the corners are. The feel is saved in the theme, so a note or a shared theme file that uses the theme looks the same. An **Interface font** or **Reading font** you choose in **Settings → Look** is used instead of the theme's (the reading font is for your notes, on this device only), and a theme's text size makes your own text size bigger or smaller from there. Fonts are never downloaded: Ferrite uses fonts already on your device.

**Advanced.** **Advanced** lists every colour a theme can set, one by one, and **TOML** shows the theme as text, in the format of the Helix editor. A colour you set by hand there stays as you set it when you change the six colours later; **Reset** next to it hands it back to the six.

## A look for a note

Any note can have a look of its own: different colours, a picture behind the text, and a border. Open the note's actions menu (⋯ at the top right) and choose **Appearance…**. What you pick shows on the note straight away; **Apply** keeps it, **Cancel** puts it back. Only that note changes: the sidebar and the rest of the app keep your usual theme. Everyone who opens the note, on any device or in a shared folder, sees the same look.

- **Theme.** Pick one of the presets, one of your own themes, or a theme file from the vault. **Use my normal theme** takes it away again. A note's theme keeps its own light or dark colours, whatever the app is set to.
- **Background picture.** **Choose a picture…** adds one next to the note (big pictures are offered a shrink first), or pick one that is already in the note's folder. The picture stays still while the text scrolls over it. The text sits on a panel in the theme's background colour; the slider sets how see-through it is (85% opaque to start with). On a wide screen the picture shows on both sides of the text.
- **Border.** **Frame** draws a thin line around the note, **Card** makes it a rounded card with a soft shadow, and **Notebook** adds a margin line at the left, like a page of ruled paper.
- **Card.** How the note looks when another note shows it as a card: turn **Show name** and **Show text** on or off, and pick its cover picture: **Choose a picture…**, paste or drop one onto the section, or pick one already in the note's folder. **Use the first picture** goes back to the note's first picture. The preview shows the card as it will look.

**Theme files.** A theme can also live in the vault as a file ending in `.toml`, in the same format as the themes in Settings. A note looks for its theme first in its own folder, then in the folders above it, then among your own themes, then among the presets. So a theme file in a shared folder works for everyone the folder is shared with. Theme files always show in the sidebar, with a little palette, even when attachments are hidden. Open one to see a sample in its colours, **Save to account** to add it to your own themes, or **Edit** to change it. In a note's Appearance window, the link icon next to a vault theme shows its file.

**Sharing a look.** When you pick one of your own themes for a note in a shared folder, Ferrite offers to copy the theme into the folder so the people you share with see it too. Sharing a folder whose notes use your own themes offers the same. A note shared on its own has no folder to carry a theme, so the people you share it with see their own theme. **Copy to this vault** next to one of your themes puts a copy beside the note, so the vault carries the theme wherever it goes.

## Kinds of notes

The sidebar has a page for each.

- **Notes**: anything you write. Make one with the **+** at the bottom of the menu.
- **Daily notes**: one note per day, for a journal or a running log. **Today's note** in the menu (or **Ctrl+Shift+D**) opens today's, creating it the first time.
- **To-dos**: any checkbox in any note. The **Todos** page collects them, groups them by date and can filter them by status or tag. Ticking one there ticks it in its note; it stays a moment before it leaves, and tapping it again before then keeps it.
- **Sparks**: living lists, like groceries or things to pack. See *Sparks* below.
- **Tags**: type `#` and a word anywhere in a note, like `#recipes`. Tap a tag to see every note that has it; the **Tags** page lists them all.
- **Tags under a note.** In the panel beside a note, **+ Tag** adds a tag (on a phone, ⋯ → **Add a tag…**): type to pick one you already use (most used come first), or a new name to create it. Each tag in the note's `tags:` list has a **×** to remove it, and Ctrl+Z takes a change back. A tag written in the text itself is marked **in text**; click it to see where it is, and change it there.
- **Topics**: a note that a group of notes belongs to. Add one on the **Topics** page and write what it's about. A note belongs to a topic when it links to it, when you add the topic in the note's **Topics** row (below its tags: **+ Topic** suggests your topics as you type, or **Create topic** makes a new one; **×** takes the note out again), or when it is in a folder of the topic. A topic's page lists all of them. Use a topic instead of a tag when the group deserves a page of its own.
- **A topic for a folder.** In a folder's menu, **Notes here belong to a topic…** picks or creates a topic: every note in that folder and its sub-folders belongs to it, notes added later too, without changing the notes. Their Topics row says **from the folder …**. Change or remove it from the same menu. A topic can be in another topic; its page then lists it under **Sub-topics**.

## Dates

**Giving a to-do a date.** In Write, type `@` after a checkbox's text and pick a day, or keep typing a phrase and press Enter: `@today`, `@tomorrow`, `@fri`, `@next week`, `@dec 3` or `@+2w` (two weeks from now). The date shows as a small label; tap it to change it.

**Where dates show up.**

- The **Todos** page groups open to-dos into Overdue, Today, This week, Later and No date.
- The **Todos** page has a **List / Calendar** switch at the top. **Calendar** shows a month at a time with how many things are due each day; a red number means a day in the past with something still open. Tap a day to see its to-dos below (beside the calendar on a wide screen) and tick them off, or tap a note's name to open it. The arrows change the month and **Today** comes back. Each device remembers which view you chose. To-dos without a date are only in the list.
- **Home** is about today: what is overdue comes first, oldest first, with how late it is ("2 days overdue") and the note it's in, then what is due today, your sparks' items too, and the to-dos without a date in today's note. Tick things off right there. What is due in the next days is one line that opens the calendar.
- A daily note shows what's due that day above its text.

**A whole note can be due**, not just a line in it. See *Under the hood* for how.

**Home-screen widgets (Android).** Press and hold an empty spot on your home screen, tap **Widgets**, find Ferrite and drag a widget onto the screen. There are two.

*Upcoming to-dos* lists what's overdue (in red) and what's due today, tomorrow and over the next two weeks in the vault you have open, with the note each one is in; notes with a due date are listed too. Tap the circle next to a to-do to mark it done: it's ticked in its note and synced within seconds, even when Ferrite is closed. Without a connection it's saved on your phone and sent later. Tap **+** to add a to-do to today's note, with or without a due date. Tap a to-do's text to open its note, or the top of the widget to open the Todos page.

*Ferrite list* shows one spark, like a shopping list. It shows only what's still to do. Pick the spark when you add the widget; to change it later, press and hold the widget and choose **Settings** (Android 12 and later). Tap an item's circle to tick it: it's ticked in the spark straight away and leaves the widget about 3 seconds later; tap it again before then to keep it. When everything is ticked, the widget says **All done**. **+** adds an item: it suggests items from Done as you type, and tapping one brings it back instead of adding it twice. The title opens the spark.

Things shared with you read-only show a dot instead of a circle and can't be ticked. Both widgets update whenever Ferrite is open or syncs in the background, and move things along at midnight by themselves; if you haven't opened Ferrite for a day or more, *Upcoming to-dos* says when it was last updated. Make either as small as two squares wide or as big as a whole screen. The lists stay on your phone, in Ferrite's own storage.

**Reminders (Android and computers).** Get one notification each morning about what's due. Turn it on in **Settings → Morning reminder**, or tap **Turn on** when Home or Todos asks "Get a reminder each morning for what's due?" (**Not now** puts that question away). The notification says how many to-dos are due today and how many are overdue, and lists the first few with the note each one is in. Tap it to open your Todos page. On a day with nothing due today and nothing overdue, nothing comes. It comes at 9:00 unless you pick another hour and minutes in Settings → Morning reminder, and the switch there turns it off. Each phone or computer has its own setting.

- **On Android** it comes even when Ferrite is closed, and after the phone restarts. It may arrive a few minutes after the time you set. Ferrite asks for permission to show notifications only when you turn reminders on. If you said no, allow notifications for Ferrite in your phone's settings (**Open phone settings**), then turn reminders on again.
- **On a computer** it comes while Ferrite is open: at the time you set, or when you start Ferrite later that day. Click it to bring Ferrite up on your Todos page.
- Reminders aren't available in the browser.

## Sparks

A spark is a list that never closes: groceries, ideas for a project, things to pack. Items come and go; the list stays. [[Groceries]] is one to start from.

**The list.** A spark opens as a list: its title, a hexagon that fills as you tick things off, then the items. **Edit as text** in the **⋯** at the top shows its text; **Show as a list** in the same menu goes back.

- **Add** an item with the **+** at the bottom right and press Enter; the box stays open for the next one. End an item with a date like `@fri` to give it one. You can also drag the **+** into the list to add an item right there.
- **Paste a list** into the **+** to add each line as an item: from a note, a web page or another app. Bullets, numbers and checkboxes are taken off; headings and lines already ticked are left out. Over 50 lines, Ferrite asks first (or pastes it all as one item). **Undo** takes the whole paste back.
- **Tick** an item and it stays a moment before it goes to the done items. Tap it again before then to keep it.
- **Swipe** an item right to tick it, left to delete it. With a mouse, drag it sideways.
- **Move** an item: hold it and drag it (with a mouse, just drag it). With a keyboard, Alt+Up and Alt+Down.
- **Change an item's words**: tap or click it. Enter keeps the change, Escape leaves it as it was.
- **More**: on a phone, hold an item and let go; on a computer, use its ⋯ or right-click it: Edit, Move to spark, Move to section, Turn into note, Move up, Move down, Delete.

**Done.** Ticked items are folded away at the bottom ("3 done"). Tick one there to bring it back. **Clear done** in the ⋯ at the top deletes them all, and you can undo it.

**Suggestions.** The **+** suggests items from Done as you type. Typing an item that's already in Done brings it back instead of adding it twice, so a shopping list fills itself in.

**Put everything back.** For packing lists and routines: ⋯ at the top, then **Put everything back**, puts everything from Done back on the list. **Tick everything** is there too.

**Sections.** A heading in a spark starts a section, like Produce or Pantry. Drag items between sections, or pick a section in the **+**. A ticked item remembers its section and goes back there.

**Turn into note** makes an item its own note and leaves a link to it on the list. **Move to spark** moves it to another list.

**With the keyboard**, when you aren't typing: `j` and `k` go down and up, `gg` and `G` to the first and last, `x` ticks, `i` edits, `o` adds, `dd` deletes, `J` and `K` move the item, `u` undoes, `/` finds, `m` goes to the menu and Space opens the command menu. `?` shows them all. Home, Todos and the Sparks page have the ones that make sense there; Enter opens the note or spark of the chosen line.

## Writing something down

- **The + on Home, Todos and Sparks** adds to today's note unless you pick a spark; the box says where. **Due today** gives it today's date. Afterwards **Change** moves what you added somewhere else, and **Undo** takes it back. Paste several lines and each becomes a to-do (or an item of the spark you picked). With a spark picked, it suggests its done items.
- **Ctrl+Shift+P** then `a` does the same from anywhere. **Tab**, then **Enter**, picks a spark instead.
- In Write, type `/add` at the end of a line with text to move that line to today's note or a spark.
- **Pin** a spark (or any note) to keep it at the top of the sidebar: "Pin to the sidebar" in its ⋯ menu, or `p` in the command menu.
- **Home** shows the sparks you used last, and up to three to-dos from last month's daily notes that are still open. **Today** gives one today's date, **Not now** hides it for a month on this device. When there are none, it shows what you wrote around this day a year ago.

## Getting around

**Find or do anything** (**Ctrl+K**, or the magnifier at the top). Type a few letters: notes by name come first, then things you can do on this page, actions and settings, then notes with those words inside. At the end you can make a note with that name, or add the text to today's note. Anything that deletes or puts back is never picked for you unless you type its whole name.

**The command menu** (**Ctrl+Shift+P**) does most things with one key:

| Key | What it does |
| --- | --- |
| `f` | Find a note by name |
| `?` | Search inside notes |
| `t` | Go to a tag |
| `i` | Insert into the note |
| `a` | Add to today's note or a spark |
| `p` | Pin this note to the sidebar |
| `n` | New note |
| `d` | Today's note |
| `l` | Copy link to this note |
| `o` | Open a Ferrite link… |
| `.` | Settings |
| `v` | Switch vault |
| `k` | Keyboard shortcuts |
| `r` | Reference |
| `m` | Import from Notion… |
| `e` | Import from Evernote… |

**Shortcuts** that work anywhere:

| Shortcut | What it does |
| --- | --- |
| Ctrl+K | Find or do anything (↑ and ↓ move, Enter picks, Esc closes) |
| Ctrl+Shift+P | Open the command menu |
| Ctrl+Shift+D | Open today's note |
| Ctrl+E | Switch between Write and the view you used before |
| Ctrl+, | Settings |
| Ctrl+S | Save now (notes also save by themselves) |

On a Mac, use ⌘ instead of Ctrl. **Settings → Help and about → Keyboard shortcuts** (or `k` in the command menu) lists every one.

**On a phone**, the ☰ button at the top left opens the menu, with your notes and pages; you can also swipe right anywhere on a page to open it, and left to close it. The magnifier at the top finds notes and everything you can do. The button beside it opens the command menu: tap `i` to insert something where you're typing. On Android, the Back button goes back through the notes and pages you opened. Press and hold text to select it; the phone's Cut, Copy, Paste and Select all bar appears.

**The sidebar.**

- **Your vault's name** at the top is a menu: switch or close the vault, or open the command menu. The line under it shows sync; tap it for your account. **At the bottom** are Settings, **Today's note** and **+**.
- **+** makes a note, a spark, a topic, a to-do in today's note or a folder. For notes, sparks and topics, type a name, with `/` for folders (`Work/Plan`); the line under the name shows where it will go.
- **Where new notes go.** No kind of note has a folder of its own. Started from a folder (**New note here** in its menu), a new note goes in that folder. Otherwise it goes where you last put one of the same kind on this device (a new spark beside your last spark), or at the top of your notes the first time. The folder is already filled in, so you can see it and change it. **Folder** makes a folder on its own: it shows in the sidebar right away and stays there, empty, until you put something in it. Deleting a folder's last note keeps the folder. An empty folder is only on the device you made it on; it reaches your other devices with its first note.
- **Home**, **Sparks** and **Todos** come first. **Tags, topics, attachments** is one row that unfolds; Recently deleted (while you sync) is in there too. Each device remembers whether it's open. Nothing is shown for zero.
- **Numbers** beside the pages show how many open to-dos, tags, sparks, topics and attachments you have, and beside each folder how many notes are directly in it.
- Opening a link to a note that doesn't exist yet asks what to make: a note, a spark or a topic, with the link's name, so the link finds it. It goes in the same folder as the note with the link.
- Below the pages, under **Files**, are all your folders and notes. **New folder** and **New note** next to "Files" make one at the top of your vault. Sparks show a list icon, topics a stack and daily notes a calendar. Pictures and other files that aren't notes are left out of the list until you turn on the paperclip button next to "Files" (**Show attachments**); they then show, greyed, in their folders. A folder with nothing but such files in it shows up with them. The paperclip is remembered for each vault on each device.
- **Moving by dragging.** Drag a note or a folder onto a folder in the sidebar to move it there: with a mouse, press it and drag; on a phone, press and hold it until it lifts, then drag. The folder under it is highlighted; rest on a closed folder and it opens. Drop on **Files**, or in the empty space under the list, to move it to the top of your vault. It's the same as **Rename or move…** (links to it are updated). Esc, or letting go anywhere else, changes nothing. A folder can't go inside itself, and nothing can go into a folder shared with you to read only.
- **A folder's page.** Click a folder's name to see what's in it: its folders first, then its notes (and its other files while the paperclip is on), with when each note last changed. The path above its name takes you to the folders above it, up to the vault itself. **New note here**, **New spark here** and **New folder** sit at the top, and the folder's own ⋯ offers its topic, sharing, rename or move, and delete. Right-click a row (on a phone, tap ⋯) for the same menu as in the sidebar. The little arrow beside a folder in the sidebar only folds and unfolds it.
- **Moving things on a folder's page.** Drag a note or a folder onto one of the folders listed to move it there (with a mouse, click and drag; on a phone, press and hold until it lifts, then drag). Drop it on a name in the path at the top of the page to move it up. With the sidebar open, you can also drop it on any folder in the sidebar, or drag a note from the sidebar onto the page. Links are updated and the pictures beside a note go along. Press Esc, or let go anywhere else, to change nothing.
- **Sorting a folder's page.** **Sort** puts what's inside by name, by when each note last changed (newest or oldest first), or in your own order (**Manual**): drag a row by the dotted handle at its left to where you want it, or press Alt+Up and Alt+Down. Each folder keeps its own order, on all your devices, in a small `_options.md` file inside it that Ferrite doesn't list. Choosing **Name** again removes the file. The sidebar keeps name order.
- **Right-click** a note or folder (or press Shift+F10 on it) for its menu: open, new note here, duplicate, pin, share, rename or move, delete, and for a folder a topic for its notes. Deleting a folder deletes everything in it, after telling you how much that is. Everything here is also in the row's **⋯** (rest the mouse on the row; on a phone it's always there), and on a phone you can hold the row and let go.

**Only the list of your files scrolls**; the rest stays in place. If there's hardly room for it, the whole menu scrolls. If you pin many notes, the Pinned list shows a few and scrolls.

**Folded to a strip.** On a computer, the button at the top left folds the sidebar to a strip of icons, to give your note more room; click it again, or the Ferrite logo in the strip, to open it. Rest the mouse on an icon to see its name and number. Ferrite remembers it on this device.

**With the keyboard**, ↑ ↓ or `j` `k` move through the menu, → ← or `l` `h` open and close folders, and Esc goes back to the page.

**The path above a note.** Above a note's title are the folders it is in, each followed by "›"; tap a folder to open it.

**Sharing to Ferrite (Android).** In any app's **Share** menu, pick **Ferrite** to save a link, some text or a picture. A sheet shows what will be added (you can change the text first) and where it goes:

- **Add to today's note**: added at the end of today's daily note.
- **Add to a spark**: tap **Change** to choose the spark. Several lines become one item each, or choose **All as one item**.
- **New note**: made in your usual folder for new notes, named after what you shared (you can change the name).

A link shared with its page's title is saved as a link with that title. A picture is saved beside the note, like a pasted picture (large ones can be shrunk first), with what you type shown under it. Pictures can't go into a spark. Ferrite remembers your last choice (and your last spark) and offers it first. After saving, **Open** shows where it went and **Done** takes you back to the app you were in.

Nothing you share is lost: if no vault is open, it waits until you open one. If you close the sheet, a note at the top of the page brings it back, even after Ferrite has been closed. Only **Discard** throws it away. Notes and sparks shared with you read-only aren't offered.

## Sync and sharing

Ferrite works offline, and nothing leaves this device until you turn on sync.

**Your account.** Open **Settings → Account and sync**, or tap the line under your vault's name at the top of the menu (it says "Sync off" until you sign in), and create an account. Once you're signed in, Settings → Account and sync shows who you are signed in as, on which server, whether sync is up to date, and buttons for your devices, your password and signing out. To get your notes on another device, choose "Get my notes from another device" on its list of vaults (**Switch or close vault**, in the menu of the vault's name, gets you there) and sign in with the same account.

**Your vaults.** **Switch or close vault**, in the menu of the vault's name, shows the list of your vaults. Each one's **⋯** shows whether it's personal or shared and when it last changed, and offers **Rename…**, **Remove from this device…**, **Delete for everyone…** (if it's yours) or **Leave…** (if someone shared it with you). Removing a folder of notes from the list leaves the folder and its notes on your computer; a vault kept inside the browser or the phone app is deleted from this device, and Ferrite says first whether it's still in your sync account. When you're signed in, vaults in your account that aren't on this device are listed too.

**Vault names.** A vault that syncs shows the name of the synced vault everywhere in Ferrite. Renaming it (its ⋯ on the vault list, if it's yours) renames it on all your devices and renames its folder too; on a computer you can untick "Also rename the folder". If a vault's folder has a different name from the vault, its ⋯ offers **Rename folder to** the vault's name. "Get my notes from another device" marks vaults that are already on this device, and under "In your sync account" vaults with the same name show when they were created.

**Already have the notes in a folder?** On a computer, **Get my notes from another device → Use a folder that already has these notes** connects that folder to your synced vault. Notes that are the same are kept as they are, ones only in the folder are added to the vault, ones only in the vault are downloaded, and a note that differs is kept both ways. Nothing is deleted and nothing is doubled.

**Bring notes from Notion.** In Notion, export as “Markdown & CSV”. Then **Settings → Import → Import from Notion…** (or `m` in the command menu) and choose the .zip (on a computer, an unzipped folder works too). Pages keep their titles and sub-pages, links become Ferrite links, pictures sit beside their notes, and each database becomes a folder of notes with an overview table. Nothing in your vault is replaced.

**Bring notes from Evernote.** In Evernote, select the notes you want (or a whole notebook), choose **File → Export Notes…** and keep the ENEX format. Then choose **Settings → Import → Import from Evernote…** (or **Ctrl+Shift+P** then `e`) and pick the .enex files (several at once; on a computer also a folder of them). Each file becomes a folder inside **Evernote** (or a folder you choose); pictures and attachments go beside the notes, and tags, dates and a clip's web address go at the top of each note. A link to another note works when its text is that note's title. Nothing in your vault is replaced, and the **Evernote import report** note lists anything that didn't come across.

**Your recovery phrase.** When you create an account you get a **recovery phrase**. Keep it somewhere safe: it's how you get back into your notes if you lose your devices, and nobody else can recover them for you.

**A new emergency kit.** Lost the paper with your recovery phrase? On a device that is still signed in, open **Settings → Account and sync → New emergency kit**. Type your password and you get 24 new words that unlock the same account; print them or download them. Type them wherever Ferrite asks for your recovery phrase. Your old phrase keeps working too, so if you think someone else has it, a new kit doesn't help: start over instead.

**Lost your recovery phrase and every device?** Nobody can recover what's on the server, not even the people who run it. Sign in and choose **I've lost my recovery phrase**. After your password, everything Ferrite keeps on the server for you is deleted for good, and you start again with the same email and password and a new recovery phrase. Notes on your devices stay: a folder that synced with your old account offers **Unlink and sync as a new vault**. While you own vaults shared with other people, their members first need to copy what they want and leave.

**Deleting your account.** **Settings → Account and sync → Delete account**. If you own a vault, shared folder or shared note that other people are members of, it's listed there first: offer it to one of its members (it's theirs once they accept; until then it says "Waiting for … to accept") or delete it for everyone. **Delete my account** works once none of them is yours. Notes on your devices stay. Without the app, the web app's address followed by `/delete-account` explains it all.

**Sharing.** Once you're signed in, choose **Share…** in the ⋯ of a folder or note in the sidebar, or of the open note. Type the email address of the person's Ferrite account, or click their name if you've shared with them before, choose whether they can edit or only read, and press Share. They'll see it the next time they open Ferrite. A note shared on its own takes the pictures and files it shows or links to along, and those you add to it later; one you take out of the note stops being shared after a few minutes, but stays in your vault.

**When someone shares with you.** A note appears at the top of the page saying who shared what. Press **Accept**: it appears in your vault as a new folder with that name, and the sidebar opens on it. Its notes arrive once the other person's Ferrite has shared the keys (usually the next time they have it open). **More…** lets you put it somewhere else or keep it as a separate vault; **Decline** says no; **Later** hides the note for now.

**Sharing a spark.** A spark in a shared folder, or a spark you share on its own, is a list several people can use at once, like a family grocery list. Everyone's ticks and new items show up on the others' devices within about a minute, even with the list open. If two of you change the list at about the same time, Ferrite combines both sets of changes, so nobody's ticks get lost. Only when the changes really can't go together (say, both of you renamed the list differently) do you get a second copy marked "conflict" next to it, as with notes. A spark shared with you read-only says so at the top.

**Links to notes.** **Copy link** (in a note's ⋯ menu, its menu in the sidebar, or the command menu) copies a link to the note. Send it to someone who has the same shared folder: clicking it opens the note in their Ferrite, wherever the folder is in their vault. A link doesn't give anyone access; people without the note just get a message. In the desktop app, use Go → Open Link…, or paste the link into **Find or do anything**.

**If Ferrite asks you to sign in again**, your notes and any changes that haven't uploaded yet are still on the device. This happens when the device was removed under Devices on another device, when the account's password was changed, or after a month without syncing. A lost connection or a server update doesn't sign you out: Ferrite just tries again later.

**Vault names are private.** The names of your vaults and shared folders are encrypted like your notes: the sync server can't read them. Everyone in a shared vault or folder sees its name, and an invitation shows it before you accept. Older versions of Ferrite show every vault as "Vault" (or "Shared vault"); update to see the names.

**Renaming a vault or a share.** **Settings → Account and sync → This vault → Rename…**, or **Rename…** in a share's **Sharing…** window. Only the owner can rename. Everyone in it sees the new name, including people who haven't accepted yet. A folder someone already added to their vault keeps its folder name.

**Who can read what.** Notes, pictures, file names, vault names and tags are encrypted on your device before they're sent. Only you and the people you share with can read them. The server stores them but can't read them; it does see things like how many files you have, their sizes and when they change.

**History.** If you sync, your sync server keeps earlier versions of your notes for a while (at least 30 days, and always the last 10). Choose History… in a note's ⋯ menu to see them, newest first, with when and on which device each was saved. Pick one to read it, or Show changes to see what is different from the note now. Restore this version makes it the note's text again — the text it replaces stays in History, so nothing is lost. Pictures have History… too, on the picture's page. In something shared with you read-only you can look at old versions but not restore them. Old versions are opened on your device; the server can't read them.

**Recently deleted.** While you sync, the sidebar has Recently deleted (under **Tags, topics, attachments**): notes and files deleted in the last while (about 90 days) that can still come back. Restore puts a file back where it was; if that name is taken, it gets a number. A note that was only renamed or moved says where it is now. Clearing version history on the storage page removes what History and Recently deleted can bring back.

**When other programs change your notes folder.** Edits other programs make to your notes sync like your own. If many files disappear without Ferrite deleting them (for example, a folder deleted in your file manager, even while Ferrite was closed), Ferrite pauses syncing instead of deleting them on your other devices too. The line under your vault's name then says "Sync paused — review changes": click it to see what disappeared, then choose "Yes, they're deleted — sync it" or "No, bring them back" (Ferrite downloads them again from your sync server, with any changes made on your other devices). "Later" keeps syncing paused. A few files deleted elsewhere still sync as usual, and Recently deleted can bring them back.

New files another program puts in a synced vault wait for you: a note says how many appeared, and Review lets you pick which to add. The ones you leave out stay on this device only, shown greyed as "not in vault"; right-click one and choose Add to vault to sync it later. Temporary files of other programs are ignored. If a note, picture or other file your notes link to is renamed or moved outside Ferrite, Ferrite tells you which links now point to nothing and offers to point them to the renamed file, restore the old one (if you sync), or leave them. When a whole folder was moved, one button fixes all its links.

**Settings** are saved as you change them; there is no Save button.

**What's new** in each update is under **Settings → Help and about → What's new**.

## Updates

**On a computer,** Ferrite looks for a new version once a day and when it starts. When there is one, a note at the top of the window says so.

- **Linux (AppImage):** choose **Update now**. Ferrite downloads the new version, checks that it really comes from Ferrite and arrived complete, and puts it in place of the old one; then choose **Restart now**. If Ferrite can't replace its own file (for example, you installed it some other way), the note offers **Download** instead.
- **Windows:** choose **Download** and run the installer. It updates Ferrite where it is installed. Windows may say "Windows protected your PC" because the installer isn't signed: choose **More info**, then **Run anyway**.

Updating never signs you out, and your vaults, settings and themes stay as they are.

**Settings → Help and about** shows which version you have and has **Check now**. Turn off **Check for new versions automatically** to stop the daily check. New versions are downloaded from GitHub, which sees your computer's IP address when Ferrite checks; nothing about your account or your notes is sent.

**Ferrite in your applications menu** (Linux AppImage). The first time you start the AppImage, Ferrite asks once whether to add itself to your applications menu, with its icon in the dock. You can add or remove it any time in **Settings → Help and about**. The entry keeps working when Ferrite updates itself, and if you move the AppImage file, Ferrite fixes the entry the next time you start it. If you delete the entry yourself, Ferrite leaves it deleted.

**In a browser,** when the server has a new version of Ferrite, a note says "A new version of Ferrite is ready" with **Reload**. Ferrite never reloads by itself, so you can finish what you're typing first.

**On Android,** install the new version when you get it.

**"This version of Ferrite is too old for your sync server."** A sync server can ask for a newer app. Ferrite then says so, with a link to the new version. Your notes stay on your device and nothing is lost; syncing starts again once you've updated.

## Reporting a problem

If Ferrite closes unexpectedly, it saves a short report on this device, and the next time it starts it says **"Ferrite closed unexpectedly last time."** **Show report** lets you read exactly what it says, **Copy** copies it, **Email it to ferrite@yudjinn.dev** opens your own email app with the report in it, and **Dismiss** puts it away. Each report is shown once, and nothing is ever sent by itself.

A report says what went wrong, where in Ferrite's code, the version, what kind of device, and the last things the app did (such as "opened a note" or "sync failed"). It never has your notes' text, the names of your notes, folders or vaults, tags, email addresses or keys: names are replaced by short codes like `<file#3fa2c1>`.

For problems that aren't crashes (sync seemed stuck, something looks wrong), open **Settings → Help and about → Copy diagnostic log** and paste it into an email to ferrite@yudjinn.dev with a few words about what happened.

## In a terminal or a code editor

**The `ferrite` command (Linux).** If you like working in a terminal, the `ferrite` command (a separate download) shows and changes the notes in a vault folder on your computer; the app picks up its changes and syncs them as usual.

- `ferrite todo` lists your open to-dos, and `ferrite due` shows what's due, like Home.
- `ferrite todo add call the bank @fri` adds a to-do to today's daily note, and `ferrite todo done bank` ticks it off.
- `ferrite spark add Groceries oat milk` adds an item, and `ferrite spark done Groceries oat` ticks it.
- `ferrite note new Plan`, `ferrite note open Plan`, `ferrite note mv Plan "Big plan"` (links are updated), and `ferrite daily` for today's daily note.
- Tab completes note, spark and tag names in bash, zsh and fish. Add `--json` for scripts.

**Sync from the terminal.** `ferrite sync` syncs the vault (and the shared folders in it) with your sync account, then stops; `ferrite sync --watch` keeps syncing until you press Ctrl-C. It uses the Ferrite app's sign-in on the same computer, so first sign in and turn on sync for the vault in the app. It never asks for your password or recovery phrase. While the app has the vault open, the app syncs it and `ferrite sync` steps aside. `--quiet` prints only problems, `--json` is for scripts, and the exit code tells you what happened: 0 synced, 3 fix it in the app (not signed in, or the vault doesn't sync), 4 busy, 5 offline. `ferrite lsp` syncs too while your editor is open (shortly after you save, and every minute), and has a **Sync now** action; you can turn the automatic part off in your editor's settings.

**Neovim, Helix and Emacs.** `ferrite lsp` gives your editor link, heading, tag and date completion, going to a link, backlinks, warnings about broken links, ticking off to-dos and renaming notes. Live lists show their results in the editor too, and `ferrite live Plan` prints them in the terminal. The `ferrite` guide shows how to set it up in each editor.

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
theme: dusk
background: beach.jpg
cover: beach.jpg
card: no-text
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
- `theme`: the note's own theme, by name (a `<name>.toml` theme file in the note's folder or a folder above it, one of your themes, or a preset such as `paper` or `dusk`)
- `background`: a picture in the vault, written like a picture link (next to the note: just its name). Web addresses are ignored
- `cover`: the picture a card of this note shows, written like a picture link. Without it, a card uses the note's first picture
- `card`: how cards of this note show: `no-title`, `no-text`, or both (`card: no-title no-text`). Words on a card itself win, like `![[Note|card text]]`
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
