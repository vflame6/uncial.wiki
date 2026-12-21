# Using Uncial

> Learn how to open, edit, format, save and export Markdown files with Uncial

## Basics

- Right-click a Markdown file ▸ Open With ▸ Uncial, drop it on the Dock icon, or run `uncial README.md` (see [Command Line](#command-line)) or `open -a Uncial README.md`. Uncial and its Quick Look extensions handle `.md` and `.markdown` files as well as `.mdown`, `.mkd`, `.mkdn`, `.mkdown`, `.mdwn`, `.mdtxt` and `.mdtext`; the app also opens `.mdx`, `.qmd` and `.rmd` as Markdown.
- File ▸ Open (⌘O) and Open Recent work as in any document app. File ▸ New (⌘N) opens an untitled document; its first save asks where it goes.
- File ▸ Export… (⌥⌘E) saves what the window shows, edits not yet saved included, as a PDF or an HTML file (Format, in the save panel; Uncial remembers the last one). The PDF is light, on the paper size macOS uses by default (A4 or US Letter), with page numbers, and folded callouts print open. The HTML page follows the reader's light or dark setting and keeps any script in the document from running. An export embeds the pictures in the document's folder and its attachments folders; pictures from anywhere else are listed in the panel and stay out unless you include them (see [Security](https://github.com/vflame6/uncial/wiki/Security#exports)).
- File ▸ Print… (⌘P) prints the pages the PDF has.
- View ▸ Show Outline (⇧⌘O, or the button in the toolbar) shows the document's headings in a column beside the panes, in every mode. A click on a heading scrolls the panes to it, and the heading you are reading is marked.
- View ▸ Reload (⌘R) re-reads the file if you ever need to force it.
- Settings (⌘,) opens on General (appearance, theme, custom CSS, Quick Look, default app, command line, attachments, privacy); the other tabs are Editor, Shortcuts and About. The General controls are offered once in a Welcome window on first launch.

## Modes

Every document window has a mode, chosen with the segmented control in the toolbar, the View menu, or the keyboard:

| Mode | Shows | Shortcut |
|---|---|---|
| Read Only | The rendered document | ⌥⌘1 |
| Live Preview | One editor with the Markdown rendered in place; the line with the caret shows its source | ⌥⌘2 |
| Split View | Markdown source on the left, rendered document on the right | ⌥⌘3 |
| Raw Editor | Markdown source only | ⌥⌘4 |

⇧⌘E cycles through the four. New windows start in the mode chosen in Settings ▸ Editor (Split View by default). A document's window opens where it was when you last closed it, at the size it had; a document you have not opened before opens where the last window was.

## Saving and Changes from Other Programs

Edits stay in the window until you save with ⌘S: a window with unsaved changes shows *Edited* under its title and the dot in its close button, and closing it, quitting or reloading asks whether to save. Turn on *Save changes automatically* in Settings ▸ Editor to have Uncial write the file half a second after you stop typing instead, without asking. An untitled document is never written on its own: its first save asks where it goes. If another program changes the file while you have no unsaved edits, the window picks up the new contents. With unsaved edits, Uncial asks whether to keep them or reload the file (Settings ▸ Editor can make it keep or reload without asking), and before every save it re-reads the file, so a change made by Git, a sync service or another editor in the meantime is never overwritten blindly. When saving automatically fails (a locked file, a folder you cannot write to, a full disk), closing and quitting ask as they do for manual saving. A file renamed or moved while it is open is saved where it is now. Files in an older text encoding (Latin-1, Windows-1252, Shift-JIS, …) are saved back in it; UTF-8 and UTF-16 files are saved as UTF-8.

## Live Preview

Live Preview is the rendered page with a caret in it. Away from the caret the text is set as the page sets it: the same column, fonts, sizes, spacing and colors, so a paragraph wraps at the same words in both and stays where it is when you switch modes (Settings ▸ Editor ▸ *Limit line width to a readable column*, on by default). The caret's line shows its Markdown, and so does the whole block when the caret is in a table, a code block, a callout or the front matter.

- Images, tables, formulas, Mermaid diagrams and the folded front matter are drawn in place, and so are emoji (`:tada:`) and the numbers of footnotes.
- A bare URL is a link. A click on a rendered link follows it, and a link into the document (`#heading`, a footnote's number) scrolls there. ⌥-click puts the caret into the link's text instead. While the pointer is over a link, the window names where it leads.
- Pictures from the web are fetched only when the document may load remote content (see [Security](https://github.com/vflame6/uncial/wiki/Security#web-content)). Until then such a picture shows as its Markdown.
- Footnotes written at the end of the document, where the page sets them, look as they do there: numbered, small, under a rule. A footnote written anywhere else is hidden where it stands, as are link reference definitions and footnotes nothing refers to, until the caret is on its line; a click on its number in the text takes the caret there.
- With *Show line numbers*, the numbers stand in the page's own gutter.
- A line of code longer than the column is cut at the edge of its box, as on the page; with the caret in the block it wraps and shows whole.
- A click on a task's box checks or unchecks it.

What the page does on a click or a scroll is not there: nothing folds open, and code does not scroll sideways. A table too wide for the column does: swipe sideways over it with two fingers, or turn the wheel with Shift held. Raw HTML blocks beyond inline tags and alignment show as their text, and Live Preview does not read custom CSS.

## Editor Options

In Split View the source and the rendered page scroll together. Settings ▸ Editor holds the editor options: line numbers, auto-closing of brackets and Markdown markers, list and quote continuation, text size, the readable column in Live Preview, scroll sync and the split ratio. Edit ▸ Find (⌘F) and Find and Replace… (⌥⌘F) search the source, or the rendered page in Read Only. Settings ▸ Editor ▸ *Show status bar* adds a footer with the mode and the line, word and character counts.

## Formatting

The Format menu works on the selection, or on the caret's word or line, in every mode that has an editor:

| Command | Shortcut |
|---|---|
| Bold | ⌘B |
| Italic | ⌘I |
| Strikethrough | ⇧⌘X |
| Inline Code | ⇧⌘C |
| Link | ⌘K |
| Increase / Decrease Heading Level | ⌥⌘] / ⌥⌘[ |
| Bulleted List | ⇧⌘7 |
| Numbered List | ⇧⌘9 |
| Task List | ⇧⌘L |
| Mark as Done | ⇧⌘U |
| Indent / Outdent | ⌘] / ⌘[ |
| Move Line Up / Down | ⌃⌘↑ / ⌃⌘↓ |

The styles, the link and the list commands are toggles: the same command takes its markers off again. Every command is one undo step. Pasting a URL over selected text makes the text a link to it. Settings ▸ Shortcuts lists every shortcut of the app.

## The Rendered Page

- YAML front matter folds into a **Front Matter** block above the text: a table of its keys, or the text as written when it is no list of keys.
- GitHub's emoji shortcodes become emoji: `:tada:` is 🎉. Code and formulas are left alone.
- A code block in the app has a copy button, which shows when the pointer is over the block.
- Settings ▸ General ▸ *Custom CSS* adds your own rules after the theme's, in windows, exports and Quick Look.
- While the pointer is over a link, the status bar names its destination (Settings ▸ Editor ▸ *Show status bar*), or the window's lower left corner when the bar is hidden. A link's text can say anything; this is where a click goes.
- With *Show line numbers*, the page shows the source line of every block in its left margin.

## Command Line

The `uncial` command lives inside the app. Homebrew links it; for a copy built from source, Settings ▸ General ▸ Command Line installs it (see [Install](https://github.com/vflame6/uncial/wiki/Install#the-uncial-command)).

```sh
uncial                                      # open Uncial
uncial notes.md                             # open the note, creating it if it does not exist
uncial *.md                                 # open several
pbpaste | uncial -                          # open standard input as a temporary note
uncial --mode split --line 42 notes.md      # open in a mode (read, live, split or raw), at a line
uncial --wait notes.md                      # return when the note's window is closed
uncial --export pdf notes.md                # write notes.pdf next to the note, without a window
uncial --export html -o page.html notes.md  # or to a file of your choice
uncial --export pdf --outside-images notes.md  # embed pictures from outside the note's folder too
```

A note that does not exist yet is created empty when its name ends in `.md` or another Markdown extension. Without `--outside-images` an export leaves out pictures that lie outside the note's folder and its attachments folders, and names them on standard error.

With `--wait` (`-w`) Uncial is an editor for other tools:

```sh
git config --global core.editor "uncial --wait"
export EDITOR="uncial --wait"
```

## Shortcuts

The Shortcuts app has two Uncial actions. **Convert Markdown** turns a Markdown file into a PDF with page numbers or a single HTML page, in the theme chosen in Settings and without opening a window; pictures from outside the file's folder go along only when the action's switch says so. **Open in Uncial** opens files in the app, each in its own window.
