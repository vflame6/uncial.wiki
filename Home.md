# Uncial Overview

> A small native macOS Markdown reader and editor

## What is Uncial?

Uncial renders Markdown files and edits them in place. It supports GitHub-flavored Markdown with math and diagrams, previews files in Finder with Quick Look, and never runs a script from the document.

Created by Maksim Radaev/[[@vflame6](https://github.com/vflame6)](https://github.com/vflame6).

## Features

- GitHub-flavored Markdown: tables, task lists, strikethrough, autolinks, footnotes, fenced code, raw HTML, LaTeX math and Mermaid diagrams, rendered without running any script in the page.
- Syntax highlighting in fenced code for about 50 languages, from Python, JavaScript, TypeScript, Java, C, C++, C#, Go, Rust, Swift, Kotlin, Ruby, PHP, SQL and shell to Fortran, COBOL, Prolog, MATLAB, Pascal and Scratch, plus JSON, YAML, HTML, CSS, diff and more, with colors that follow the theme in the rendered page, in Quick Look and in the editor.
- Four modes per window: Read Only, Live Preview (Markdown rendered in place), Split View and Raw Editor.
- Three themes, each with a light and a dark variant: macOS, GitHub and Solarized.
- A Markdown-aware source editor: syntax coloring, auto-closing pairs, list and quote continuation, find and replace, optional line numbers, and scroll sync in Split View.
- Save with ⌘S, or let Uncial save as you type.
- Export to PDF or HTML with File ▸ Export… (⌘P): a PDF on your paper size with page numbers, or a single HTML file that carries its pictures, diagrams and styles and looks the same in any browser.
- An `uncial` command for the terminal: `uncial notes.md` opens the note in Uncial, and creates it first if it does not exist yet.
- Re-rendering when the file changes on disk, scroll position kept.
- Local images, heading anchors, YAML front matter, and links that open in the browser or, for local Markdown files, in a new window. A link to any other file or kind of address asks first, naming the app that would open it, and a link to a program, script or installer never opens it (Uncial offers to show it in Finder instead). Images and other files from the web load by default (in Live Preview, pictures only, up to 20 MB and 30 seconds each); turn off *Load images and other files from the web* in Settings ▸ General and they stay unloaded in the window, in Live Preview, in the diagrams and in Quick Look, so opening a file tells no server about it.
- Attachments found where you keep them: an image or linked file that is not next to the document is looked for in its `attachments` folder and then, folder by folder, above the document. Settings ▸ General sets the folder name, whether the folders above are searched, and whether the search stops at your home folder or at the root of the disk.
- Paste or drop files and pictures into the editor: the Markdown for them, an image or a link, is inserted at the cursor. A file the document already reaches (in its folder, in an attachments folder, or another note) is linked where it is, and so is a folder that holds the document; anything else is copied where new attachments go (Settings ▸ General chooses the folder, created as needed).
- Obsidian-style callouts: a quote that starts with `[!note]`, `[!tip]`, `[!warning]` or any other of Obsidian's default types (aliases included) becomes a tinted box with the type's icon and a title, in the page, in Quick Look and in Live Preview; `[!type]-` and `[!type]+` fold in the page.
- Quick Look preview and thumbnails for Markdown files. The preview takes the app's theme and its Appearance setting: set to Light or Dark, previews stay light or dark whatever the system uses; System follows the system.
- Optional status bar with line, word and character counts. Pinch to zoom.

## Quick Start

```bash
# Install (macOS 14 Sonoma or later)
brew tap vflame6/uncial https://github.com/vflame6/uncial
brew trust vflame6/uncial
brew install --cask uncial

# Open a note; it is created first if it does not exist yet
uncial notes.md

# Open several
uncial *.md
```

See [[Install](https://github.com/vflame6/uncial/wiki/Install)](https://github.com/vflame6/uncial/wiki/Install) for building from source and enabling the Quick Look extensions.

## Pages

- **[[Install](https://github.com/vflame6/uncial/wiki/Install)](https://github.com/vflame6/uncial/wiki/Install)** - requirements, Homebrew, building from source, the `uncial` command, the Quick Look extensions
- **[[Usage](https://github.com/vflame6/uncial/wiki/Usage)](https://github.com/vflame6/uncial/wiki/Usage)** - opening and exporting files, the four modes, saving, Live Preview and editor options
- **[[Development](https://github.com/vflame6/uncial/wiki/Development)](https://github.com/vflame6/uncial/wiki/Development)** - make targets, releases, project structure

## Support

Questions, issues, or feature requests? Open an issue on [[GitHub](https://github.com/vflame6/uncial/issues)](https://github.com/vflame6/uncial/issues).

Follow development updates on [[Telegram](https://t.me/vflame6)](https://t.me/vflame6).

## Links

- **GitHub:** [[github.com/vflame6/uncial](https://github.com/vflame6/uncial)](https://github.com/vflame6/uncial)
- **Releases:** [[github.com/vflame6/uncial/releases](https://github.com/vflame6/uncial/releases)](https://github.com/vflame6/uncial/releases)
- **Issues:** [[github.com/vflame6/uncial/issues](https://github.com/vflame6/uncial/issues)](https://github.com/vflame6/uncial/issues)
- **Author:** Maksim Radaev/[[@vflame6](https://github.com/vflame6)](https://github.com/vflame6)