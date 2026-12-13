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
ferrite note show Plan               # prints the text
ferrite note mv Plan "Big plan"      # renames; "Archive/" moves into a folder; links are updated
ferrite note rm Plan                 # asks first (--yes to skip)

ferrite daily                        # today's daily note (made if needed); prints its file
ferrite daily yesterday --open       # also: tomorrow, fri, dec 24, 2026-12-24
ferrite ls Work                      # folders, notes and files (-r: everything below)
ferrite search train tickets         # titles and text, same search as the app
ferrite tags                         # your tags; ferrite tags work: the notes with #work
ferrite links Plan                   # the links in a note (broken ones are marked)
ferrite backlinks Plan               # the notes that link to it
```

Dates work as in the app: `@today`, `@tomorrow`, `@fri`, `@next fri`,
`@dec 3`, `@+2w` at the end of a todo become a due date.

Deleting works like the app's Delete: the file is gone. If your vault syncs,
the server keeps the last version, so it shows under **Recently deleted** in
the app.

Every listing takes `--json`, for scripts and editor plugins. Each todo has
`id`, `note`, `path`, `file` (on disk), `line` (as your editor counts),
`text`, `title` (without the date), `done`, `due` (`YYYY-MM-DD`) and `tags`.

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

`ferrite lsp` never syncs by itself; run `ferrite sync --watch` beside your
editor if you want your notes to sync while you write.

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

It works on what you see in the editor, saved or not, and on the vault the
note is in (the folder with `.ferrite` in it). Other Markdown files are left
alone.

### Neovim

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
`Space a` offers the code actions. `hx --health markdown` shows whether
Helix found `ferrite`.

### Emacs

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

## Tab completion

Completes commands, options, and names from your vault: notes, sparks, a
spark's items, tags and folders. Add one line to your shell's startup file:

- **bash** (`~/.bashrc`): `source <(ferrite completions bash)`
- **zsh** (`~/.zshrc`, after `compinit`): `source <(ferrite completions zsh)`
- **fish** (`~/.config/fish/config.fish`): `ferrite completions fish | source`

Then open a new terminal.
