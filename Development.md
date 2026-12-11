# Development

> Learn how to build, test, translate and release Uncial

```sh
make core-test   # unit tests for the renderer and watcher (swift test)
make test        # core tests + app unit tests via xcodebuild
make build       # Release build into ./build
make highlight   # rebuild the highlight.js bundle (scripts/build-highlight.sh)
make mermaid     # rebuild the beautiful-mermaid bundle (scripts/build-mermaid.sh)
make emoji       # rebuild the emoji table from GitHub's gemoji list (scripts/build-emoji.sh)
make release 1.3.0   # publish version 1.3.0 (maintainers)
make clean
```

`static/demo.md` exercises every rendering and editing feature with an *Expect* note per section; open it in each mode to check a change by eye.

The Makefile exports `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`, so the commands work even when `xcode-select` points at the Command Line Tools. Override it with `make DEVELOPER_DIR=/path/to/Xcode.app/Contents/Developer …`.

## Tests

`make test` runs the package's tests and the app's. The app hosts its own tests and stays out of the way while it does: no Dock icon after the moment a launch takes, no window to see, and it does not take the keyboard. `TEST_RUNNER_UNCIAL_TESTS_VISIBLE=1 make test` shows the windows, to watch a test.

The claims in [SECURITY.md](https://github.com/vflame6/uncial/blob/main/SECURITY.md) each name the tests that prove them, and one test checks that every name there is a test that exists and that the bundled libraries are listed at the versions their notices record. A new claim goes into that table with its test.

## Releases

`make release x.y.z` publishes a version from a clean `main` that is up to date with GitHub, with `gh` logged in. It runs the tests, sets the version, builds and checks the app, zips it, points the Homebrew cask at the zip, then commits, tags and pushes everything at once. Finally it creates the GitHub release and checks the uploaded zip against the cask. A failure before the push leaves the repository as it was. After a later failure, run the same command again to complete the release.

The release's notes on GitHub start with what `CHANGELOG.md` says under `## x.y.z`, followed by GitHub's generated list. Notes written ahead of a release wait under `## Unreleased`; the release refuses to start while that section holds any, so rename the heading to the version and commit first.

## Translations

The interface is in English only so far. Its texts are in a String Catalog, `uncial/Localizable.xcstrings`: open the project in Xcode, select the catalog, add your language with the + button, translate, and open a pull request.

## Project Structure

| Part | What it does |
|---|---|
| `Packages/UncialCore` | Swift package. Turns Markdown into a self-contained HTML page: cmark-gfm parsing, heading ids, front matter, emoji shortcodes, math (KaTeX), diagrams (beautiful-mermaid) and code highlighting (highlight.js) done through JavaScriptCore at render time, image inlining, the pass that keeps a page off the web, and the three themes as CSS. Also the file watcher, what Live Preview needs to lay text out as the page does, the headings of the outline and the block outline the thumbnails draw. |
| `uncial` (app target) | SwiftUI document app. Shows the HTML in a `WKWebView` with page JavaScript disabled and swaps the rendered body in place as you type. An `NSTextView` provides the editor and, in Live Preview, lays the Markdown out as the page; the view model keeps the editor's text, writes it to the file on ⌘S (or as you type, when automatic saving is on) and reconciles changes that arrive from other programs. A hidden web view runs mermaid.js for the diagram types beautiful-mermaid lacks and draws diagrams, formulas and tables to bitmaps for Live Preview. Settings and the first-run Welcome window drive `pluginkit` and `NSWorkspace` for the two system integrations. File ▸ Export prints the page to PDF in a hidden web view (PDFKit numbers the pages) or writes it as one HTML file, and File ▸ Print prints that PDF; `Resources/uncial` is the shell command, and the Shortcuts actions are App Intents. |
| `UncialQuickLook` | Quick Look Preview Extension. Returns the same HTML through `QLPreviewReply`, so Finder renders it. Reads the theme, the appearance, the remote-content choice with the trusted folders, and the diagrams mermaid.js drew in the app, from the App Group container the app writes to (WebKit cannot run inside the extension). |
| `UncialThumbnail` | Quick Look Thumbnail Extension. Draws the document's outline (headings, text, lists, quotes, code, rules, tables) as a small page with AppKit for Finder icons, Open panels and Get Info, in the theme's light colors. |
