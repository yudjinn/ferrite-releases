# The `ferrite` command-line tool

`ferrite` lets you see and change your notes from a terminal: your todos,
what's due, your sparks, and your notes themselves. It works well with
Neovim, Helix and Emacs, and has a language server for them (`ferrite lsp`,
see below).

It works on a vault folder on your computer — the same folder the Ferrite
app opens. When the desktop app is open it notices the changes and shows
them (and syncs them, if the vault syncs), just like changes you make in
the app. Only `ferrite sync` goes online (see [Syncing](#syncing)); every
other command, and the language server, works on the folder alone.

## Getting it

`ferrite` is a separate download for Linux (64-bit) on each release page,
next to the app: `ferrite-cli-<version>-linux-x86_64.tar.gz`. Unpack it and
put `ferrite` somewhere on your `PATH`, for example:

    tar -xzf ferrite-cli-*-linux-x86_64.tar.gz -C ~/.local/bin

then run `ferrite --help`. It runs on any 64-bit Linux (it needs nothing
else installed).

## Which vault it uses

1. `--vault PATH`, if you give it;
2. otherwise `$FERRITE_VAULT`;
3. otherwise the vault the current folder is in (a folder the app has opened
   has a hidden `.ferrite` folder at its top);
4. otherwise the vault in the settings file `~/.config/ferrite/cli.toml`,
   with one line: `vault = "/home/me/Notes"`;
5. otherwise the vault the desktop app opened last.

`ferrite vault` shows which one it found, and why.

## Naming notes and todos

- A note is named as in a `[[link]]`: `Groceries`, or `Lists/Groceries` when
  two notes share a name. Capital letters don't matter, and for anything
  except moving and deleting a part of the name is enough (`groc`). A path
  to the file works too, so editors can pass the file they have open.
- Every todo has an id: the note and the line, like `Groceries:7`. Listings
  show it at the start. Instead of an id you can give a part of the todo's
  text; if that matches more than one todo, you're shown their ids.

## What it can do

```sh
ferrite todo                         # open todos, grouped like the Todos page
ferrite todo --due today             # also: overdue, week, none; --tag work; --note Plan; --done
ferrite todo add call the bank @fri  # into your Inbox spark (else today's daily note)
ferrite todo add --today stretch     # into today's daily note
ferrite todo add --note Plan fix the intro @tomorrow
ferrite todo done call the bank      # or: ferrite todo done Plan:7
ferrite todo undo                    # puts back the todo you ticked last

ferrite due                          # overdue, today and the next days, like Home

ferrite spark                        # your sparks with their counts
ferrite spark show Groceries         # its items by section (--all: with the done ones)
ferrite spark add Groceries oat milk @sat --section Dairy
ferrite spark done Groceries oat     # moves to Done, as in the app
ferrite spark undo Groceries oat     # back on the list

ferrite note new Plan                # prints the new file; --type spark|topic, --folder Work, --open
ferrite note open Plan               # in $VISUAL / $EDITOR; Plan:12 opens at line 12
ferrite note path Plan               # prints the file:  nvim "$(ferrite note path Plan)"
ferrite note show Plan               # prints the text (--lists: with what its live lists show)
ferrite note mv Plan "Big plan"      # renames; "Archive/" moves into a folder; links are updated
ferrite note rm Plan                 # asks first (--yes to skip)

ferrite daily                        # today's daily note (made if needed); prints its file
ferrite daily yesterday --open       # also: tomorrow, fri, dec 24, 2026-12-24
ferrite ls Work                      # folders, notes and files (-r: everything below)
ferrite search train tickets         # titles and text, same search as the app
ferrite tags                         # your tags; ferrite tags work: the notes with #work
ferrite links Plan                   # the links in a note (broken ones are marked)
ferrite backlinks Plan               # the notes that link to it
ferrite live Plan                    # what the live lists in a note show
```

Dates work as in the app: `@today`, `@tomorrow`, `@fri`, `@next fri`,
`@dec 3`, `@+2w` at the end of a todo become a due date.

Deleting works like the app's Delete: the file is gone. If your vault syncs,
the server keeps the last version, so it shows under **Recently deleted** in
the app.

Every listing takes `--json`, for scripts and editor plugins. Each todo has
`id`, `note`, `path`, `file` (on disk), `line` (as your editor counts),
`text`, `title` (without the date), `done`, `due` (`YYYY-MM-DD`) and `tags`.

A **live list** is a ```` ```list ```` block in a note (`tag: work`,
`topic: Gardening`, `folder: Projects`, and `show: notes`, `todos` or
`all`). The app shows its results under the block; the note itself only
keeps the lines you typed. `ferrite live Plan` prints what each of Plan's
lists shows, with each to-do's id (`Alpha:3`) for `ferrite todo done`;
`ferrite note show Plan --lists` prints the note with the results under each
block, marked with `│` because they aren't in the file. With `--json`, each
list has `title`, `summary`, `problem` (when the block isn't right) and
`lines`, each with `kind` (`note`, `todo`, `more`, `empty`, `problem`),
`text`, `indent`, `due`, `overdue`, a `target` (`path`, and for a to-do
`line`, `text`, `done`) and a to-do's `id`.

Colours are only used in a terminal, and never when `NO_COLOR` is set.

## Syncing

```sh
ferrite sync             # syncs the vault (and the shared folders in it), then stops
ferrite sync --watch     # keeps syncing until you press Ctrl-C
ferrite sync --quiet     # prints nothing unless something goes wrong
ferrite sync --json      # what happened, for scripts
```

`ferrite sync` syncs a vault with your sync account without opening the
app — handy on a computer where you mostly work in a terminal, or from a
script.

**It uses the desktop app's sign-in on this computer.** There's no
signing in in the terminal, and it never asks for your password or
recovery phrase. So first, in the Ferrite app on the same computer: sign
in (Settings → Account), and turn on sync for the vault. That's all: from
then on `ferrite sync` syncs that vault folder. If the app isn't signed in,
or the vault doesn't sync with the account the app is signed in to,
`ferrite sync` says so and changes nothing. (Without the desktop app on the
computer, `ferrite sync` can't sync.)

Your sign-in stays where the app keeps it: in your system's keychain, or —
if your system has no keychain and you agreed to it in the app — in the
app's file. `ferrite sync` reads it from there, so run it in the same
desktop session as the app (a terminal opened over SSH may not reach your
keychain; `ferrite sync` tells you if so).

**Next to the app.** While the app has the vault open, the app syncs it,
and `ferrite sync` steps aside and says the vault is busy. `ferrite sync
--watch` tries again every minute and takes over once the app is closed;
if you open the app while it runs, the app takes over at the next sync.
You never get two syncs of one vault at once.

**What it shows.** What was sent, what came in, files changed in two places
(your version is kept as a copy next to the other, as in the app), and
anything skipped. Files another program put into the vault wait for you to
review them in the app, as usual; notes made with `ferrite` itself sync
right away. `--watch` sends your changes about 10 seconds after you stop
changing things (at most every 30 seconds while you keep going), fetches
other devices' changes every minute, and prints a line when something
moved.

**Exit codes**, for scripts:

| code | meaning |
|---|---|
| 0 | synced (or nothing to do) |
| 3 | not signed in, signed out, or the vault isn't set to sync with your account: fix it in the app |
| 4 | busy: the app (or another `ferrite sync`) is syncing this vault right now |
| 5 | offline, or a problem on your sync account's side: try again later |
| 1 | anything else (no vault found, …) |
| 2 | a mistake on the command line |

With `--json`, `ferrite sync` prints one object (with `--watch`, one per
line after each sync): `status` (`synced`, `busy`, `offline`,
`not-signed-in`, `signed-out`, `not-set-up`, `other-account`), `vault`,
`at`, `synced` (how many of the vault and its shared folders), the files
in `sent`, `sent_deletions`, `received`, `received_deletions` and
`conflict_copies`, `busy` (what was skipped), `waiting_for_review`,
`paused`, `problems` and a `message` when something went wrong. It never
contains your sign-in or keys.

The language server (`ferrite lsp`, below) syncs too, while your editor is
open: you don't need `ferrite sync --watch` beside it.

## Neovim

In `init.lua`:

```lua
-- Today's daily note
vim.keymap.set('n', '<leader>fd', function()
  vim.cmd.edit(vim.fn.trim(vim.fn.system({ 'ferrite', 'daily' })))
end)

-- Tick off the todo under the cursor
vim.keymap.set('n', '<leader>fx', function()
  vim.cmd.write()
  vim.fn.system({ 'ferrite', 'todo', 'done', vim.fn.expand('%:p') .. ':' .. vim.fn.line('.') })
  vim.cmd.checktime()
end)

-- Open todos in the quickfix list
vim.keymap.set('n', '<leader>ft', function()
  local todos = vim.json.decode(vim.fn.system({ 'ferrite', 'todo', '--json' }))
  local items = {}
  for _, t in ipairs(todos) do
    table.insert(items, { filename = t.file, lnum = t.line, text = t.title .. (t.due and ('  ' .. t.due) or '') })
  end
  vim.fn.setqflist(items)
  vim.cmd.copen()
end)
```

## Helix

In `~/.config/helix/config.toml` (Helix 25.01 or newer):

```toml
[keys.normal.space.F]
d = ":open %sh{ferrite daily}"
t = ":sh ferrite todo"
u = ":sh ferrite due"
x = [":write", ":sh ferrite todo done %{buffer_name}:%{cursor_line}", ":reload"]
```

`Space F d` opens today's daily note, `Space F t` shows your todos,
`Space F u` what's due, and `Space F x` ticks off the todo under the cursor.

## Emacs

In `init.el`:

```elisp
(defun ferrite-daily ()
  "Open today's daily note."
  (interactive)
  (find-file (string-trim (shell-command-to-string "ferrite daily"))))

(defun ferrite-todo-done-here ()
  "Tick off the todo on this line."
  (interactive)
  (save-buffer)
  (call-process "ferrite" nil nil nil "todo" "done"
                (format "%s:%d" (buffer-file-name) (line-number-at-pos)))
  (revert-buffer t t t))

(defun ferrite-find-todo ()
  "Pick an open todo and go to it."
  (interactive)
  (let* ((todos (json-parse-string (shell-command-to-string "ferrite todo --json")
                                   :object-type 'alist :array-type 'list))
         (choices (mapcar (lambda (td)
                            (cons (format "%s  %s" (alist-get 'id td) (alist-get 'title td)) td))
                          todos))
         (td (cdr (assoc (completing-read "Todo: " choices) choices))))
    (find-file (alist-get 'file td))
    (goto-char (point-min))
    (forward-line (1- (alist-get 'line td)))))
```

## Language server

`ferrite lsp` is a language server: an editor that speaks the Language
Server Protocol (Neovim, Helix, Emacs and many more) runs it in the
background while you edit notes in a vault, and gets:

- **Completion.** After `[[`: your notes, named as the app writes links
  (`Groceries`, or `Lists/Groceries` when two notes share the name). After
  `![[`: pictures and other files too. After `[[Note#`: that note's
  headings; after `[[Note#^`: its block ids. After `#`: your tags. After
  `@` in a todo: dates (`@today`, `@tomorrow`, `@fri`, `@next fri`,
  `@dec 20`, `@2026-12-20`), written as `@due(2026-12-20)` like the app.
- **Go to definition** on a `[[link]]`, a `[[link#heading]]` or a Markdown
  link to a note: opens it at the heading.
- **References**: the links to this note, or to the heading under the
  cursor, from every note.
- **Hover** on a link: the note's title and first lines. On a due date:
  `Fri, Dec 18 — in 6 days`, or `3 days overdue`.
- **Warnings** on broken links (no such note, or no such heading), and a
  note when a link's name fits more than one note.
- **Code actions**: tick off (or untick) the todo on the line — in a spark
  it moves to Done, as in the app — and **Create note** on a broken link
  (beside the note, made like `ferrite note new`).
- **Rename** on a link or on the note's title (`# Title`): renames the
  note and updates every link to it, as `ferrite note mv` does. Your editor
  makes the changes, so they can be undone there.
- **Outline** of a note's headings, and finding notes by name.
- **Live lists**: what each ```` ```list ```` block shows (see below).
- **Syncing**: by itself while the editor is open, and **Sync now** (see
  below).

It works on what you see in the editor, saved or not, and on the vault the
note is in (the folder with `.ferrite` in it). Other Markdown files are left
alone.

### Syncing from the editor

When the vault is set to sync in the Ferrite app on this computer, the
language server syncs it the way `ferrite sync --watch` does, with the
app's sign-in:

- shortly after your editor starts it, so changes from your other devices
  arrive;
- about 10 seconds after you save (at most 30 seconds after the first
  unsaved-to-the-server change), as the app does;
- and every minute, for changes from your other devices.

**Sync now** is a code action on any note (and the `ferrite.sync`
command): it syncs at once, shows progress where your editor shows it, and
then says what happened (`Synced “Notes”: sent 2 changes, received 1
change.`), or what to do (`… isn't signed in to your sync account …`,
offline, or the app is syncing the vault right now). Notes you haven't saved
aren't sent; Sync now names them.

It never gets in the way of the app or of `ferrite sync --watch`: whoever
is syncing the vault at the moment holds its lock and the other steps aside
and tries again later. With no sign-in on this computer, or a vault that
doesn't sync, the editor isn't bothered: at most one line goes to its log,
and Sync now explains what to do.

**A note open in your editor that changed on another device.** The new
version is written to the file and your editor is told (“changed on another
device: reload it”); your editor keeps showing what it had. Reload it to
see the new version (`:e` in Neovim, `:reload` in Helix, `M-x revert-buffer`
in Emacs; the Neovim and Emacs setups below reload notes you haven't changed
by themselves). If you save what's open instead, nothing is lost: the
version from the other device is kept next to the note as
`Note (conflict … another device).md` and syncs too. A note you start in the
editor syncs like one made in the app.

**Turning automatic syncing off** (Sync now still works): give the server
the setting `autoSync = false` (below, for each editor). The other settings:
`syncInterval` (seconds between looks for other devices' changes; 60, at
least 10), `notifications` (Ferrite's own messages for the Neovim and Emacs
live-list setups) and `liveListDiagnostics` (Helix's inline results).

### Live lists in the editor

The app shows a live list's results under its block; editors can't put
lines into a note that aren't in its file, so the server offers them in
several ways, and nothing is ever written into your note:

- **Summary** at the end of the ```` ```list ```` line (`3 notes, 5
  to-dos`) as an inlay hint, and as a code lens in editors that show them.
- **Hover** anywhere in the block: its results.
- **Code actions** on the block: tick or untick its to-dos (in their own
  notes, as the app does: in a spark the item moves to Done) and go to its
  notes; **Show live list results**; **Update live lists**.
- **Show live list results** opens the results of every list in the note
  as a Markdown file, `.ferrite/live-lists/<note>.md` in the vault
  (Ferrite's own folder: never synced and not one of your notes). It works
  in every editor: go to definition on a line opens its note at the to-do,
  and the code action on a to-do ticks it in its note. It follows changes
  while it's open, and goes away when you close it; you never need to save
  it.
- **Inline**, under each block: Neovim and Emacs with the setups below,
  Helix with its inline diagnostics.

A to-do ticked from a list stays in it, ticked, until you open the note
again, as in the app. **Update live lists** looks at the vault on disk
again (for changes your editor didn't tell the server about).

### Neovim

This setup hasn't been tried in Neovim yet (Helix's has). If something doesn't work, please tell us.

Neovim 0.11 or newer, in `init.lua`:

```lua
vim.lsp.config('ferrite', {
  cmd = { 'ferrite', 'lsp' },
  filetypes = { 'markdown' },
  -- Only for notes inside a vault.
  root_dir = function(bufnr, on_dir)
    local root = vim.fs.root(bufnr, '.ferrite')
    if root then on_dir(root) end
  end,
})
vim.lsp.enable('ferrite')
```

With Neovim 0.10:

```lua
vim.api.nvim_create_autocmd('FileType', {
  pattern = 'markdown',
  callback = function(args)
    local root = vim.fs.root(args.buf, '.ferrite')
    if root then
      vim.lsp.start({ name = 'ferrite', cmd = { 'ferrite', 'lsp' }, root_dir = root })
    end
  end,
})
```

`gd` goes to a link, `K` shows what it points to, `grn` renames, `gra`
offers the code actions, and `<C-x><C-o>` completes (or your completion
plugin does).

**Live lists as lines under each block, and syncing** (Neovim 0.11 or
newer). Use this instead of the first `vim.lsp.config` above:

```lua
local ns = vim.api.nvim_create_namespace('ferrite-live-lists')
local lists = {} -- what each buffer's lists show, as the server last sent it

local function draw(bufnr)
  vim.api.nvim_buf_clear_namespace(bufnr, ns, 0, -1)
  for _, list in ipairs(lists[bufnr] or {}) do
    local lines = { { { list.title .. ' — ' .. list.summary, 'Title' } } }
    for _, l in ipairs(list.lines) do
      local hl = 'Normal'
      if l.kind == 'more' or l.kind == 'empty' or (l.target and l.target.done) then hl = 'Comment'
      elseif l.kind == 'problem' then hl = 'DiagnosticWarn'
      elseif l.overdue then hl = 'DiagnosticError' end
      table.insert(lines, { { '  ' .. string.rep('  ', l.indent) .. l.text, hl } })
    end
    local last = list.range['end'].line
    if last < vim.api.nvim_buf_line_count(bufnr) then
      vim.api.nvim_buf_set_extmark(bufnr, ns, last, 0, { virt_lines = lines })
    end
  end
end

-- Runs one of the server's commands (`ferrite.toggleTodo`, `ferrite.open`,
-- `ferrite.sync`, `ferrite.showLiveLists`, `ferrite.updateLiveLists`).
local function ferrite(command, args)
  local client = vim.lsp.get_clients({ bufnr = 0, name = 'ferrite' })[1]
  if not client then return vim.notify('Not a note of a Ferrite vault') end
  client:request('workspace/executeCommand', { command = command, arguments = args or {} }, nil, 0)
end

-- Picks a line of the list under the cursor and runs `command` on it.
local function pick(prompt, kinds, command)
  local bufnr, row = vim.api.nvim_get_current_buf(), vim.api.nvim_win_get_cursor(0)[1] - 1
  local items = {}
  for _, list in ipairs(lists[bufnr] or {}) do
    if row >= list.range.start.line and row <= list.range['end'].line then
      for _, l in ipairs(list.lines) do
        if l.target and kinds[l.kind] then table.insert(items, l) end
      end
    end
  end
  if #items == 0 then return vim.notify('Put the cursor on a ```list block') end
  vim.ui.select(items, { prompt = prompt, format_item = function(l) return l.text end }, function(l)
    if l then ferrite(command, { l.target }) end
  end)
end

vim.lsp.config('ferrite', {
  cmd = { 'ferrite', 'lsp' },
  filetypes = { 'markdown' },
  root_dir = function(bufnr, on_dir)
    local root = vim.fs.root(bufnr, '.ferrite')
    if root then on_dir(root) end
  end,
  -- autoSync = false turns automatic syncing off.
  init_options = { ferrite = { notifications = true, autoSync = true } },
  handlers = {
    ['ferrite/liveLists'] = function(_, result)
      local bufnr = vim.uri_to_bufnr(result.uri)
      if vim.api.nvim_buf_is_loaded(bufnr) then
        lists[bufnr] = result.lists
        draw(bufnr)
      end
    end,
    -- A sync changed these notes: reload the ones you haven't changed.
    ['ferrite/filesChanged'] = function(_, result)
      for _, uri in ipairs(result.uris) do
        local bufnr = vim.uri_to_bufnr(uri)
        if vim.api.nvim_buf_is_loaded(bufnr) then vim.cmd.checktime(bufnr) end
      end
    end,
  },
})
vim.lsp.enable('ferrite')

vim.keymap.set('n', '<leader>lt', function() pick('Tick or untick', { todo = true }, 'ferrite.toggleTodo') end)
vim.keymap.set('n', '<leader>lo', function() pick('Open', { todo = true, note = true }, 'ferrite.open') end)
vim.keymap.set('n', '<leader>lr', function() ferrite('ferrite.showLiveLists', { vim.uri_from_bufnr(0) }) end)
vim.keymap.set('n', '<leader>lu', function() ferrite('ferrite.updateLiveLists') end)
vim.keymap.set('n', '<leader>ls', function() ferrite('ferrite.sync') end)
```

The results show as lines under each ```` ```list ```` block (they aren't in
the file and can't be edited). With the cursor on a block, `<leader>lt`
picks one of its to-dos and ticks or unticks it in its own note,
`<leader>lo` opens a note or to-do from it, `<leader>lr` opens the results
file, `<leader>lu` updates the lists and `<leader>ls` syncs now. Notes a
sync changed reload by themselves when you haven't changed them (Neovim's
`autoread`, on by default).

### Helix

In `~/.config/helix/languages.toml`:

```toml
[language-server.ferrite]
command = "ferrite"
args = ["lsp"]

[[language]]
name = "markdown"
language-servers = ["marksman", "ferrite"]
```

Leave out `"marksman"` if you don't use it. `gd` goes to a link, `gr`
lists references, `Space k` shows what a link points to, `Space r` renames,
`Space a` offers the code actions (Sync now, ticking a list's to-dos, Show
live list results). `hx --health markdown` shows whether Helix found
`ferrite`.

**Live lists under each block.** Helix can show a language server's hints
between the lines ("inline diagnostics", Helix 25.01 or newer). Ask the
server for the results as hints, and Helix to show hints inline:

```toml
# ~/.config/helix/languages.toml
[language-server.ferrite]
command = "ferrite"
args = ["lsp"]
# autoSync = false turns automatic syncing off.
config = { ferrite = { liveListDiagnostics = true, autoSync = true } }
```

```toml
# ~/.config/helix/config.toml
[editor.inline-diagnostics]
cursor-line = "hint"
other-lines = "hint"
```

Each list's results then show under its closing ```` ``` ```` (the first 12
lines; **Show live list results** has them all). They also count as hints:
a dot in the gutter, and an entry in `Space d`. To tick one, use `Space a`
on the block, or the results file. `other-lines = "hint"` shows other
servers' hints inline too.

Without `liveListDiagnostics`, turn on inlay hints to see each list's
summary at the end of its ```` ```list ```` line (`[editor]
lsp.display-inlay-hints = true`); Helix updates them when you edit the
note.

Helix doesn't reload a note a sync changed; `:reload` does, and Helix
won't save over the new version without `:w!` (if you do, the other
version is kept as a copy).

### Emacs

This setup hasn't been tried in Emacs yet (Helix's has). If something doesn't work, please tell us.

With Eglot (built into Emacs 29 and newer), in `init.el`:

```elisp
(with-eval-after-load 'eglot
  (add-to-list 'eglot-server-programs
               '((markdown-mode gfm-mode markdown-ts-mode) . ("ferrite" "lsp"))))
(add-hook 'markdown-mode-hook #'eglot-ensure)
```

Eglot runs one server per kind of file, so this takes the place of another
Markdown server. If your Eglot can't rename files for a server, renaming
tells you to use `ferrite note mv` instead.

With lsp-mode instead:

```elisp
(with-eval-after-load 'lsp-mode
  (lsp-register-client
   (make-lsp-client :new-connection (lsp-stdio-connection '("ferrite" "lsp"))
                    :activation-fn (lsp-activate-on "markdown")
                    :server-id 'ferrite
                    :add-on? t)))
(add-hook 'markdown-mode-hook #'lsp-deferred)
```

**Live lists under each block, and syncing.** This shows each list's
results under its block (an overlay: not in the file), reloads notes a
sync changed that you haven't changed, and adds commands. With Eglot, use
it instead of the `eglot-server-programs` line above:

```elisp
(require 'seq)
(defvar-local ferrite--lists nil "What this buffer's live lists show.")

(defun ferrite--path (uri)
  (if (fboundp 'eglot-uri-to-path) (eglot-uri-to-path uri)
    (url-unhex-string (url-filename (url-generic-parse-url uri)))))

(defun ferrite--draw (lists)
  (remove-overlays (point-min) (point-max) 'ferrite-live t)
  (setq ferrite--lists lists)
  (seq-doseq (list lists)
    (let ((last (plist-get (plist-get (plist-get list :range) :end) :line))
          (text (propertize (format "%s — %s" (plist-get list :title) (plist-get list :summary))
                            'face 'bold)))
      (seq-doseq (l (plist-get list :lines))
        (setq text (concat text "\n  " (make-string (* 2 (plist-get l :indent)) ?\s)
                           (propertize (plist-get l :text) 'face
                                       (cond ((plist-get l :overdue) 'error)
                                             ((member (plist-get l :kind) '("more" "empty")) 'shadow)
                                             (t 'default))))))
      (save-excursion
        (goto-char (point-min))
        (forward-line last)
        (let ((ov (make-overlay (line-end-position) (line-end-position))))
          (overlay-put ov 'ferrite-live t)
          (overlay-put ov 'after-string (concat "\n" text)))))))

(defun ferrite--on-lists (uri lists)
  (when-let ((buf (find-buffer-visiting (ferrite--path uri))))
    (with-current-buffer buf (ferrite--draw lists))))

(defun ferrite--on-files-changed (uris)
  (seq-doseq (uri uris)
    (when-let ((buf (find-buffer-visiting (ferrite--path uri))))
      (with-current-buffer buf
        (unless (buffer-modified-p) (revert-buffer t t t))))))

(defun ferrite--command (command &rest args)
  (let ((params (list :command command :arguments (vconcat args))))
    (if (bound-and-true-p eglot--managed-mode)
        (jsonrpc-request (eglot-current-server) :workspace/executeCommand params)
      (lsp-request "workspace/executeCommand" params))))

(defun ferrite--pick (prompt kinds command)
  (let ((row (1- (line-number-at-pos))) items)
    (seq-doseq (list ferrite--lists)
      (let ((r (plist-get list :range)))
        (when (<= (plist-get (plist-get r :start) :line) row (plist-get (plist-get r :end) :line))
          (seq-doseq (l (plist-get list :lines))
            (when (and (plist-get l :target) (member (plist-get l :kind) kinds))
              (push (cons (plist-get l :text) (plist-get l :target)) items))))))
    (if (null items)
        (message "Put the cursor on a ```list block")
      (setq items (nreverse items))
      (ferrite--command command (cdr (assoc (completing-read prompt items nil t) items))))))

(defun ferrite-list-tick () "Tick or untick a to-do of the list here." (interactive)
  (ferrite--pick "Tick or untick: " '("todo") "ferrite.toggleTodo"))
(defun ferrite-list-open () "Open a note or to-do of the list here." (interactive)
  (ferrite--pick "Open: " '("todo" "note") "ferrite.open"))
(defun ferrite-list-results () "Open the results of this note's lists." (interactive)
  (ferrite--command "ferrite.showLiveLists" (concat "file://" (buffer-file-name))))
(defun ferrite-sync-now () "Sync the vault now." (interactive)
  (ferrite--command "ferrite.sync"))

;; Eglot. (:autoSync :json-false) turns automatic syncing off.
(with-eval-after-load 'eglot
  (add-to-list 'eglot-server-programs
               '((markdown-mode gfm-mode markdown-ts-mode)
                 . ("ferrite" "lsp" :initializationOptions (:ferrite (:notifications t)))))
  (cl-defmethod eglot-handle-notification
    (_server (_method (eql ferrite/liveLists)) &key uri lists &allow-other-keys)
    (ferrite--on-lists uri lists))
  (cl-defmethod eglot-handle-notification
    (_server (_method (eql ferrite/filesChanged)) &key uris &allow-other-keys)
    (ferrite--on-files-changed uris)))
```

With lsp-mode, add these to the `make-lsp-client` above:

```elisp
:initialization-options (lambda () '(:ferrite (:notifications t)))
:notification-handlers
(ht ("ferrite/liveLists"
     (lambda (_ params)
       (let ((p (json-parse-string (json-serialize params) :object-type 'plist)))
         (ferrite--on-lists (plist-get p :uri) (plist-get p :lists)))))
    ("ferrite/filesChanged"
     (lambda (_ params) (ferrite--on-files-changed (gethash "uris" params)))))
```

`M-x ferrite-list-tick` (with the point on a block) ticks or unticks one of
its to-dos in its own note, `ferrite-list-open` opens one of its notes or
to-dos, `ferrite-list-results` opens the results file and
`ferrite-sync-now` syncs now. Bind them to keys you like.

## Tab completion

Completes commands, options, and names from your vault: notes, sparks, a
spark's items, tags and folders. Add one line to your shell's startup file:

- **bash** (`~/.bashrc`): `source <(ferrite completions bash)`
- **zsh** (`~/.zshrc`, after `compinit`): `source <(ferrite completions zsh)`
- **fish** (`~/.config/fish/config.fish`): `ferrite completions fish | source`

Then open a new terminal.
