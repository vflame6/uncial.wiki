# Using Uncial

> Learn how to open, edit, save and export Markdown files with Uncial

## Basics

- Right-click a Markdown file ▸ Open With ▸ Uncial, drop it on the Dock icon, or run `uncial README.md` (see below) or `open -a Uncial README.md`. Uncial and its Quick Look extensions handle `.md` and `.markdown` files as well as `.mdown`, `.mkd`, `.mkdn`, `.mkdown`, `.mdwn`, `.mdtxt` and `.mdtext`.
- File ▸ Open (⌘O) and Open Recent work as in any document app. File ▸ New… (⌘N) asks where to create an empty Markdown file and opens it.
- File ▸ Export… (⌘P) saves what the window shows, edits not yet saved included, as a PDF or an HTML file (Format, in the save panel; Uncial remembers the last one). The PDF is light, on the paper size macOS uses by default (A4 or US Letter), with page numbers, and folded callouts print open. The HTML page follows the reader's light or dark setting and keeps any script in the document from running.
- In Terminal, `uncial` opens Uncial, `uncial notes.md` opens a note (created empty when it does not exist yet and its name ends in `.md` or another Markdown extension), and `uncial *.md` opens several.
- View ▸ Reload (⌘R) re-reads the file if you ever need to force it.
- Settings (⌘,) opens on General (appearance, theme, Quick Look, default app, attachments, loading from the web); the other tabs are Editor, Shortcuts and About. The General controls are offered once in a Welcome window on first launch.

## Modes

Every document window has a mode, chosen with the segmented control in the toolbar, the View menu, or the keyboard:

| Mode | Shows | Shortcut |
|---|---|---|
| Read Only | The rendered document | ⌥⌘1 |
| Live Preview | One editor with the Markdown rendered in place; the line with the cursor shows its source | ⌥⌘2 |
| Split View | Markdown source on the left, rendered document on the right | ⌥⌘3 |
| Raw Editor | Markdown source only | ⌥⌘4 |

⇧⌘E cycles through the four. New windows start in the mode chosen in Settings ▸ Editor (Split View by default). A document's window opens where it was when you last closed it, at the size it had; a document you have not opened before opens where the last window was.

## Saving and Changes from Other Programs

Edits stay in the window until you save with ⌘S: a window with unsaved changes shows *Edited* under its title and the dot in its close button, and closing it, quitting or reloading asks whether to save. Turn on *Save changes automatically* in Settings ▸ Editor to have Uncial write the file half a second after you stop typing instead, without asking. If another program changes the file while you have no unsaved edits, the window picks up the new contents. With unsaved edits, Uncial asks whether to keep them or reload the file (Settings ▸ Editor can make it keep or reload without asking), and before every save it re-reads the file, so a change made by Git, a sync service or another editor in the meantime is never overwritten blindly. When saving automatically fails (a locked file, a folder you cannot write to, a full disk), closing and quitting ask as they do for manual saving. A file renamed or moved while it is open is saved where it is now. Files in an older text encoding (Latin-1, Windows-1252, Shift-JIS, …) are saved back in it; UTF-8 and UTF-16 files are saved as UTF-8.

## Live Preview and Editor Options

Live Preview renders Markdown where it stands, in the theme's page fonts and sizes: headings, emphasis, code, links, lists, task boxes, quotes, tables, images, diagrams and math. The line under the cursor (or the fenced block it is in) shows its source instead, in the Raw Editor's monospace look with every marker, on a tinted band with room above and below, and returns to the rendered look when the cursor leaves; a picture stays under its line meanwhile. In Split View the source and the rendered page scroll together. Settings ▸ Editor holds the editor options: line numbers, auto-closing of brackets and Markdown markers, list and quote continuation, text size, the readable column in Live Preview, scroll sync and the split ratio. Edit ▸ Find (⌘F) and Find and Replace… (⌥⌘F) search the source, or the rendered page in Read Only.
