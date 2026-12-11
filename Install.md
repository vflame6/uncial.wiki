# Installing Uncial

> Learn how to install Uncial and turn on its Quick Look extensions

## Requirements

- macOS 14 Sonoma or later.
- Xcode 26 to build from source.

## Homebrew

With [Homebrew](https://brew.sh):

```sh
brew tap vflame6/uncial https://github.com/vflame6/uncial
brew trust vflame6/uncial
brew install --cask uncial
```

The cask also puts the `uncial` command on your PATH.

## Build from Source

```sh
git clone https://github.com/vflame6/uncial.git
cd uncial
make install
```

`make install` builds a Release `Uncial.app`, copies it to `/Applications`, launches it once so macOS registers the Quick Look extensions, and clears the Quick Look cache. You can also open `uncial.xcodeproj` in Xcode, pick the `uncial` scheme, and run.

The project signs with the maintainer's development team, whose certificate only the maintainer has. Without it, sign the build ad hoc:

```sh
make install SIGN_IDENTITY=-
```

## The `uncial` Command

Without Homebrew, open Settings ▸ General ▸ Command Line and click Install to put the `uncial` command in `/usr/local/bin` (macOS asks for an administrator password when that folder is not yours). The command opens the copy of Uncial it belongs to, so keep the app in `/Applications`. [Usage](https://github.com/vflame6/uncial/wiki/Usage#command-line) lists what the command does.

## Enabling the Quick Look extensions

1. Select any `.md` file in Finder and press Space. You should see the rendered document, and the file's icon should show a small page of it.
2. If you still see plain text, open System Settings ▸ General ▸ Login Items & Extensions ▸ Quick Look and enable **Uncial Quick Look** (previews) and **Uncial Thumbnails** (icons and Open panels). (On macOS 14 the switches live under Privacy & Security ▸ Extensions ▸ Quick Look.)
3. Reset Quick Look if needed; the cache reset also throws away old thumbnails:

   ```sh
   qlmanage -r && qlmanage -r cache
   ```

Only one Quick Look extension can preview a file type, and one can draw its thumbnails. If another Markdown previewer is installed (QLMarkdown, Peek, Marked, …), disable it in the same settings pane or macOS may keep using it.
