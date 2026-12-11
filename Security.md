# Security

> Learn what Uncial does with a file you did not write, and the settings that decide it

Uncial treats every Markdown file as untrusted: a download, a cloned repository, an attachment. Opening or previewing one runs no code from it, sends nothing to the web without your word, and opens nothing you did not click.

[SECURITY.md](https://github.com/vflame6/uncial/blob/main/SECURITY.md) in the repository has the promises in full, how each is kept, where they end, the tests that prove each claim, the bundled libraries, and how to report a vulnerability privately. This page is the short guide to what you see in the app.

## Scripts

Nothing a document brings runs. The rendered page is shown with JavaScript off, `<script>` and its kind are shown as text, and math, syntax highlighting and diagrams are drawn by the app before the page exists. An exported HTML page carries a policy that keeps browsers from running anything in it either.

## Web Content

A document can name images, media and style sheets on the web, and loading one tells its server that the file was opened, when, and from which address. Uncial does not load them until you say so:

- A window that held something back says *Remote content blocked* above the text. **Load for This Document** loads it for that window alone, until the window closes.
- Settings ▸ General ▸ Privacy has the switch for every document, *Load images and other files from the web* (off unless you turned it on), and **Trusted folders**, whose documents load without asking. Add a folder with Add…, remove one with the button beside it. Trust a folder only you write to; Downloads is not one.
- Quick Look cannot show a button: a preview loads from the web only with the switch on, or for a file in a trusted folder.
- Live Preview follows the same answer. When it may fetch a picture, it takes pictures only, up to 20 MB and 30 seconds each.
- The diagrams are always drawn without the web.

If you used a version before 1.3.0 and never touched the switch, it is off after the update. A choice you made there stays as it is.

## Links

Links are yours to follow, and you see where one goes before you do.

- While the pointer is over a link, in the rendered page or in Live Preview, the status bar names its destination (Settings ▸ Editor ▸ *Show status bar*), or the window's lower left corner when the bar is hidden. A web address is shown with its host in plain ASCII, so a look-alike name shows as `xn--…`; a file is shown by its path.
- A click on a web or mail link opens your browser or mail app. A link to a Markdown file opens it in Uncial.
- A link to any other file or kind of address asks first, naming the app that would open it.
- A link to a program, script, app or installer never opens it. Uncial offers to show it in Finder instead.
- A document cannot send its window elsewhere or open another one by itself.

## Exports

A document can name any picture on the disk and show it one pixel wide. In a window that harms nothing, since the page can send it nowhere. An export is handed to other people, so it carries only the document's own pictures: those in its folder and in its attachments folders.

- File ▸ Export… lists the pictures a document shows from anywhere else and asks. They stay out unless you check *Include these pictures*.
- File ▸ Print… asks the same question first.
- `uncial --export` leaves such pictures out and names them on standard error; `--outside-images` includes them.
- The Convert Markdown action in Shortcuts has a switch for it, off.

## Limits

- Uncial is not sandboxed: it reads what you can read, so that a document's pictures work wherever the document lies. Its two Quick Look extensions are sandboxed.
- It relies on the system's WebKit and JavaScriptCore, which are updated with macOS.
- Once a document may load from the web, everything it names loads, and each server sees your address.

The full list is in [SECURITY.md](https://github.com/vflame6/uncial/blob/main/SECURITY.md#limits).

## Reporting a Vulnerability

Report it privately through GitHub: [Report a vulnerability](https://github.com/vflame6/uncial/security/advisories/new). Please do not open a public issue for something that lets a document break one of the promises.
