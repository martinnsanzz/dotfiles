# Learning guide

How this workspace works and why it was built this way. The README says *what* each thing does and which keys to press; this guide explains *how* and *why*. So far it covers the overall setup, the arduino tab and the notes tab in detail. Other parts get their own sections as they change.

## 1. Big picture

When you open Ghostty, it doesn't start a normal shell. It runs `bin/workspace`, which starts **tmux** with a fixed set of tabs. Each pane in those tabs runs either a shell or a small program from `bin/`. Most of those programs are Python scripts that draw in the terminal with **curses**.

The arduino tab is one of those tabs. It shows your Arduino projects and learning videos. It doesn't keep its own database: it reads and writes the same Markdown files that Obsidian shows. The terminal tab and Obsidian are two windows onto one folder.

The notes tab (`Option+o`) works the same way for everything else you write. It lists the folders in the vault's `Personal-Project/` folder as projects and lets you open, create or delete notes. The writing itself always happens in Obsidian: the tab is a quick way to get to the right note.

## 2. Tech used

| Tech | What it is | What it does here | Why this one | Alternatives, and why not |
|---|---|---|---|---|
| **tmux** | A program that splits one terminal window into tabs ("windows") and panes. | Builds the arduino tab's three panes (`bin/arduino-tab`) and the notes tab's one pane (`bin/notes-tab`). | Already the base of the whole workspace. | Ghostty's own splits can't be scripted the same way. |
| **Python + curses** | Python's built-in library for drawing text interfaces in a terminal. | Draws the projects and resources lists, the forms and the key box (`bin/arduino`), and the notes tab's two lists (`bin/notes`). | Comes with macOS (no installs), and `todo` and `calendar` already use it, so everything looks and behaves the same. | Textual or Rich (prettier, but need `pip install`); Go or Rust (faster, but a build step and a new language). |
| **Obsidian** | A notes app that shows a folder of Markdown files (a "vault") with links, previews and plugins. | Where you write project notes, `Resources.md`, and everything in `Personal-Project/`. | Notes stay plain files you own; any program can read them. | Notion (online database, which a script can't simply read); plain files without Obsidian (no nice editor). |
| **Markdown** | A plain-text format where `# ` makes a heading and `- [ ] ` a checkbox. | The format of every note and of the resources list. | Readable as text by the script, and pretty in Obsidian. | JSON or CSV (easy for programs but unpleasant to write notes in). |
| **Arduino IDE** | The official app for writing code for Arduino boards, compiling it, uploading it and watching what the board prints. | Opened on a project's `.ino` file with `Enter`. | Every beginner tutorial uses it, and uploading is one button. | `arduino-cli` in the terminal (more setup, and it would fight the IDE over the USB port). |
| **macOS `open`** | A command that opens a file, folder or link the way double-clicking would. | Opens sketches in the IDE (`open -a "Arduino IDE"`), notes in Obsidian, videos in the browser, folders in Finder. | One command for every kind of "open". | Calling each app's own command line (most don't have one). |
| **`obsidian://` links** | Links that Obsidian registers with macOS, like `obsidian://open?path=/full/path/note.md`. | `n` opens a note in Obsidian from the arduino tab; `Enter` does it from the notes tab. | The `path=` form finds the right vault by itself, so the vault's name never has to be in the code. | `vault=…&file=…` (needs the vault's name, which breaks if you rename it). |
| **YouTube oEmbed** | A free public web address that returns a video's title as JSON when you give it the video's link. | Fills in the title when you add a video and leave Title empty. | No API key or account needed. | The YouTube Data API (needs a Google key); scraping the page (fragile). |
| **curl** | macOS's built-in command for downloading from the web. | Fetches the oEmbed JSON. | It trusts the Mac's certificates. The Python from python.org often has none installed, so Python's own `urllib` failed with `CERTIFICATE_VERIFY_FAILED` on this Mac. | `urllib` (the failure above); the `requests` library (needs installing). |

## 3. How the pieces connect

```
          Option+a
             │
             ▼
     bin/arduino-tab ──── tmux: new tab, 3 panes
             │
   ┌─────────┴───────────┐
   ▼                     ▼
arduino projects    arduino resources          (bin/arduino)
   │   ▲                 │   ▲
   │   │ scan every 2s   │   │ re-read when the file changes
   ▼   │                 ▼   │
 Martin Vault/Arduino/Projects/   Martin Vault/Arduino/Resources.md
            ▲                              ▲
            └──────── Obsidian edits ──────┘
   │                     │
   │ open -a             │ open <url>
   ▼                     ▼
 Arduino IDE           browser (YouTube)
   │
   ▼ USB
 Arduino board
```

The notes tab is simpler, since it has a single pane and never edits a note:

```
   Option+o
      │
      ▼
 bin/notes-tab ──── tmux: new tab, 1 pane
      │
      ▼
  bin/notes  ◄── scan every 2s ──  Martin Vault/Personal-Project/
      │                                 Inbox/, Trip to Japan/, …
      │ creates new notes ───────────────►        ▲
      │                                           │ you write here
      ▼ open obsidian://open?path=…               │
   Obsidian ──────────────────────────────────────┘
```

The files in the vault are the only shared "database". Obsidian and the two panes all read and write them, and each pane notices changes by checking the files again and again (**polling**). The board is only ever touched by the Arduino IDE.

## 4. Step by step

### Opening the arduino tab (`Option+a`)
1. tmux sees `Option+a` and runs `bin/arduino-tab` (the `bind -n M-a` line in `tmux/tmux.conf`).
2. The script asks tmux for a tab called `arduino`. If one exists, it switches to it and stops.
3. Otherwise it runs `arduino dir`. That finds the vault, creates `Arduino/`, `Projects/`, `Concepts/` and `Resources.md` if they're missing (`setup()`), and prints the folder.
4. It creates the tab and splits it into three panes, all starting in that folder.
5. It types `arduino projects` and `arduino resources` into the top panes (`tmux send-keys`). Typing the commands, rather than making them the pane's program, means quitting with `q` leaves a shell instead of closing the pane.

### Making a new project (`a` in projects)
1. `Projects.action()` opens the form (`Pane.open_form`).
2. As you type, `Projects.form_note()` shows the folder name the title becomes, using `sketch_name()`: spaces turn into `-` and characters the Arduino IDE rejects are dropped.
3. `Enter` calls `Projects.save_form()`. It refuses an empty name or one that already exists, then creates the folder, the note (from `NOTE_START`) and the sketch (from `SKETCH_START`, the same template the IDE uses).
4. It rescans and selects the new project, so the next `Enter` opens it.

### Writing a general note (`Tab`, then `a`)
1. `Tab` calls `Projects.switch()`, which remembers where you were in Projects (`self.places`), changes `self.view` to `"notes"` and swaps the key box (`VIEW_KEYS`).
2. The list now comes from `scan_notes()`: the `.md` files in `Arduino/Concepts/` (the `CONCEPTS` constant), newest first. Keeping them in their own folder stops them mixing with `Resources.md` and `Projects/` in Obsidian's sidebar. `Resources.md` is added to the list so it can be opened in Obsidian from here, but `x` on it only shows a message, because deleting it would empty the resources pane. Each is a `Note`, which has the same `name`, `mtime` and `preview()` as a `Project`, so the drawing code doesn't need to know which one it's showing.
3. `a` opens the form with two fields, Name and Tags; Tags starts filled with `arduino electronics ` because almost every note there is about both. `note_name()` drops the characters Obsidian refuses in a note's name, and `note_tags()` turns `Arduino, #IDE software` into `['arduino', 'ide', 'software']`: split on spaces or commas, `#` and other characters a tag can't have removed, lowercased, duplicates dropped. With no tag left, the form shows an error instead of saving.
4. `Projects.save_note()` writes the note's *properties* (`note_properties()`: `title`, `started` with today's date, and `tags`) into `Concepts/<name>.md` and opens it in Obsidian, because a new note is meant for writing right away.

### Deleting a note or project (`x`)
1. `x` sets `self.confirm` to the selected note or project; the status line asks "move … to the Trash? y/n" (`Projects.confirm_text()`, which says "notes and code" for a project so you know the whole folder goes).
2. Any key ends the question (`Pane.key()`); only `y` calls `Projects.confirmed()`.
3. `move_to_trash()` runs macOS's `/usr/bin/trash` (macOS 15+), which puts the file in the Trash the way Finder does, so Put Back works. On older macOS it moves the file into `~/.Trash` itself.
4. A project is moved as its whole folder (`it.path`), since note and sketch belong together. Both lists are rescanned and the selection stays at the same position.

### Opening a sketch (`Enter` in projects)
1. `Projects.open_sketch()` checks for `<folder>/<folder>.ino`.
2. If the only sketch has a different name, it explains why the IDE won't like it and stops, rather than letting the IDE move files around.
3. If there's no sketch at all, it writes an empty one.
4. It runs `open -a "Arduino IDE" <sketch>` and returns at once. The IDE is a separate app, so the pane stays usable.

### Ticking a video as watched (`Space` in resources)
1. `Resources.toggle()` works out the new line with `toggled()`, which swaps only the character inside `[ ]`.
2. `edit_resource()` reads the file **again** and checks that the line is still exactly what the pane showed. If you edited it in Obsidian meanwhile, it does nothing and says "changed meanwhile".
3. It replaces just that line and saves with `write_text()`: write to a temporary file, then rename it over the old one.
4. The pane reloads and keeps the same video selected (`follow()`).

### Adding a video (`a` in resources)
1. The form asks for Link, Title, Topic and Section. Section is filled in already with the heading of the selected resource (`Resources.section_of()`), because you usually add something next to what you were just looking at.
2. `Resources.save_form()` checks that the link starts with `http(s)://`.
3. If Title is empty, it shows "getting the title…", then `youtube_title()` asks YouTube's oEmbed address through `curl` (4-second limit; an empty title on failure).
4. While Section is focused, `Resources.form_key()` catches `←`/`→` and swaps in the previous or next heading from `self.sections` (every `##` heading in the file, collected in `load()`). Any other key goes to the shared `Pane.form_key()`, which handles typing. This is *overriding*: a subclass replaces one method and calls the parent's version (`super().form_key(k)`) for everything it doesn't handle itself.
5. It builds `- [ ] [Title](link) #topic`, and `clean_section()` tidies the section name (so `## Sensors ` becomes `Sensors`).
6. `add_resource()` re-reads the file and looks for a heading with that name, ignoring capitals (`casefold()`). If it finds one, the section runs until the next heading of the same or a bigger level (`##` ends a `##` section, a `###` inside it doesn't). The new line goes after the section's last non-blank line, so the blank line before the next heading stays. If there's no such heading it adds `## <name>` at the end of the file first. An empty name just means the end of the file.
7. `add_resource()` returns the new line's number, and `follow()` selects it in the reloaded list.

### Opening the notes tab (`Option+o`)
1. tmux runs `bin/notes-tab` (the `bind -n M-o` line in `tmux/tmux.conf`).
2. Like `arduino-tab`, it switches to an existing tab called `notes` if there is one.
3. Otherwise `notes dir` creates `Personal-Project/` and `Personal-Project/Inbox/` if needed (`setup()`) and prints the folder.
4. It creates a tab with one pane in that folder and types `notes` into it.
5. `run()` in `bin/notes` loops forever: `Notes.load()` rescans the folder if 2 seconds have passed, `Notes.draw()` paints the screen, and `read_key()` waits up to a second for a key.

### Picking a project and opening a note
1. `scan_projects()` makes a `Project` for each folder. Each `Project` lists its `.md` files as `Note`s, puts the main note (same name as the folder) first, and remembers the newest change time (`mtime`).
2. Inbox is put first; the other projects are sorted newest first.
3. `j`/`k` call `Notes.move()`. Moving in the projects list resets the notes list to its first row, because it now shows a different project.
4. `Tab` or `→` changes `self.side` to `"notes"`. `self.side` decides which list the keys act on, which one gets the bright highlight and which keys the key box shows (`KEYS[self.side]`).
5. `Enter` calls `Notes.open_selected()`, which runs `open_in_obsidian()` on the note (or, in the projects list, on the project's main note, creating it first if the folder has none).

### Writing a quick note (`n`)
1. `n` calls `Notes.open_form("quick", INBOX)`; the form remembers *what* it's making (`kind`) and *where* (`folder`).
2. While you type, `Notes.form_note()` shows the file name you'll get. `note_name()` drops the characters Obsidian refuses.
3. `Enter` calls `Notes.save_form()`. An empty name becomes the date and time from `stamp()`, and `free_name()` adds ` 2`, ` 3`… if two quick notes land in the same minute.
4. `new_note()` creates the file in mode `"x"` ("exclusive create"): Python refuses if the file already exists, so a note can never be overwritten, even if one appeared between the check and the write.
5. It rescans, selects the new note (`Notes.select()`, which finds things by name) and opens it in Obsidian.

## 5. Key decisions

- **The vault is the database.** There's no hidden list of projects: a project *is* a folder, and a resource *is* a checkbox line. Alternative: a JSON file kept by the tab. That would mean two copies of the truth that can disagree, and you couldn't add things from Obsidian or your phone.
- **Never break hand-written notes.** The resources pane only ever changes or inserts one exact line and re-reads the file before each write. Lines it doesn't understand are ignored, never deleted. Alternative: rewrite the whole file from what the pane has in memory. Simpler, but it would erase anything typed in Obsidian since the last read.
- **Saving in one step (temp file + rename).** If the program crashed halfway through saving, a direct write could leave half a file. A rename is all-or-nothing. The file's permissions are copied over so Obsidian and iCloud see a normal file.
- **Folder name = sketch name.** The Arduino IDE demands it, so the tab enforces it when creating projects and explains it when opening one that doesn't follow it.
- **No uploading from the tab.** Only one program can use the board's USB port at a time. Leaving all board work to the IDE avoids "port busy" errors.
- **Polling instead of file-watching.** The panes check every 1–2 seconds. macOS can notify programs of file changes (FSEvents), but that needs extra libraries. For a handful of small files, checking is instant and simple.
- **Most recently touched first.** There's no status field (you chose to keep it simple), so the list puts what you worked on last at the top. That works as an informal "in progress".
- **Delete means Trash, not gone.** `x` never erases a note or project: one wrong key shouldn't cost you your notes. Python's `os.remove` deletes for good; the Trash gives you a way back.
- **Notes as a second view, not a third pane.** General notes share the projects pane and switch with `Tab`. A third pane would squeeze the projects and resources lists, and both views do the same thing anyway: show a list of notes and preview one. `Project` and `Note` share an interface (same attribute names), a simple form of *duck typing*: code works with anything that has the right attributes, whatever its class.
- **Sections are just headings.** A section has no ID or settings anywhere; it *is* a `##` line in `Resources.md`. Picking one in the form means finding that line, and making one means writing it. Alternative: a fixed list of categories in the script. That would stop you from organising the file your own way in Obsidian, and the two could disagree.
- **Picking with arrows, typing to create.** The Section field is a normal text field plus `←`/`→`. A separate pop-up menu for choosing would need new drawing and key code, and creating a section would still need typing. One field does both, and the note under it says whether the name is new or existing.
- **The notes tab is one pane drawing two lists.** In the arduino tab the two panes don't need to talk to each other. Here the right list depends on what's selected on the left, and separate panes are separate programs, so they'd need a way to send messages (a shared file, for example). One program with two columns keeps that in one variable (`self.sel`).
- **The notes tab copies helpers instead of sharing them.** `bin/notes` has its own copies of `clip()`, `move_to_trash()`, `note_name()`, the key box and so on from `bin/arduino`. The alternative is a shared module (a Python file that both `import`). That avoids repeating code, but `install.sh` links everything in `bin/` as a command, and a module would need its own place and path setup. Each `bin/` program stays a single file you can read top to bottom, as the others in this repo already are. The cost: a fix to one copy has to be made in the other too.
- **Inbox for notes without a project.** Quick ideas need somewhere to go without first deciding on a project. A fixed `Inbox/` folder, always at the top, means `n` never has to ask where. Loose notes directly in `Personal-Project/` would have worked too, but then a "project" would sometimes be a file and sometimes a folder.
- **The tab creates notes but never edits them.** Unlike `Resources.md` in the arduino tab, there's nothing to tick or change here. So there's no risk of overwriting what you write in Obsidian, and no need for the re-read-before-write care that the resources pane takes.
- **One script with two modes.** `arduino projects` and `arduino resources` share their drawing code (the `Pane` class), so one file keeps them consistent. The calendar uses two files instead, because its panes share little.

## 6. File map

| File | What it's for |
|---|---|
| `bin/arduino` | Both panes. `Pane` holds shared drawing, forms and keys; `Projects` (with its notes view) and `Resources` are the two panes; the functions above them (`scan_projects`, `scan_notes`, `read_resources`…) read and write the vault. |
| `bin/arduino-tab` | Builds the tab, or jumps to it. |
| `bin/notes` | The notes tab's pane. `Project` and `Note` read the folders; `Notes` holds the two lists, the form, the keys and the drawing. |
| `bin/notes-tab` | Builds the notes tab, or jumps to it. |
| `tmux/tmux.conf` | Binds `Option+a` and `Option+o`. |
| `tmux/keys.txt` | The `Option+?` cheat sheet, including the arduino and notes keys. |
| `install.sh` | Installs the Arduino IDE and Obsidian if missing, and links `bin/*` into `~/.local/bin`. |
| `~/Documents/Martin Vault/Arduino/` | Your data: `Resources.md`, `Concepts/<name>.md`, `Projects/<name>/<name>.md` and `.ino`. Not in this repo. |
| `~/Documents/Martin Vault/Personal-Project/` | Your writing: `Inbox/` and one folder per project. Not in this repo. |

## 7. Glossary

- **Vault:** the folder Obsidian treats as one collection of notes.
- **Markdown:** plain text with light symbols for formatting (`#` heading, `- [ ]` checkbox, `[text](link)` link).
- **Sketch:** an Arduino program, saved as a `.ino` file.
- **Serial monitor:** the IDE window that shows text the board sends back over USB.
- **tmux pane / window:** a pane is one box in the terminal; a tmux "window" is what the tab bar calls a tab.
- **curses:** a library for drawing text interfaces that redraw in place, instead of printing line after line.
- **Polling:** checking something again and again on a timer to notice changes.
- **Atomic write:** saving so the file is either fully old or fully new, never half-written.
- **oEmbed:** a standard web address that returns information (like a title) about a link.
- **Symlink:** a file that points to another file. `install.sh` uses them, so editing this repo changes the live config.
- **Duck typing:** using objects by what they have (a `name`, a `preview()`), not by what class they are.
- **Overriding:** a subclass defining a method its parent already has, to change what it does (like `Resources.form_key()`).
- **casefold():** a Python string method that makes text comparable without caring about capitals (`"Videos".casefold() == "videos".casefold()`).
- **Regular expression (regex):** a pattern for matching text, like `CHECK` in `bin/arduino`, which recognises `- [ ] …` lines.
- **Exclusive create (`open(path, "x")`):** opening a file for writing only if it doesn't exist yet; Python raises `FileExistsError` otherwise.
- **Inbox:** a catch-all place for things you haven't sorted yet (here, `Personal-Project/Inbox/`).
- **Properties (front matter):** the block between two `---` lines at the top of a note, written in YAML, that Obsidian shows as fields (title, date, tags) above the text.
- **YAML:** a plain-text format for data, like `started: 2026-12-05` or a list of `  - item` lines. Text with symbols such as `&` is put in quotes so YAML reads it as text (`note_properties()` does this with `json.dumps`).
- **Module:** a Python file other Python files can `import` to reuse its functions.
