<h1 align="center">ExoCommander</h1>

<p align="center"><b>A native two-panel file manager for macOS, in the spirit of Far Manager and Total Commander.</b><br>
Keyboard first. Fast. Archives and SFTP servers open like folders. A command line under the panels.</p>

<p align="center">
  <a href="https://github.com/jandiradmin/ExoCommander/releases/latest"><img src="https://img.shields.io/github/v/release/jandiradmin/ExoCommander?label=version" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/macOS-13%2B-blue" alt="macOS 13+">
  <img src="https://img.shields.io/badge/Apple%20silicon%20%2B%20Intel-universal-blue" alt="Universal">
  <img src="https://img.shields.io/badge/notarized-by%20Apple-brightgreen" alt="Notarized by Apple">
  <a href="https://github.com/jandiradmin/ExoCommander/releases"><img src="https://img.shields.io/github/downloads/jandiradmin/ExoCommander/total?label=downloads" alt="Downloads"></a>
</p>

<p align="center"><b><a href="#install">Install</a> · <a href="https://exocommander.top">Website</a> · <a href="https://github.com/jandiradmin/ExoCommander/wiki">Guide</a> · <a href="#українська">Українська</a> · <a href="#русский">Русский</a></b></p>

<p align="center"><img src="media/panels.png" width="860" alt="ExoCommander: two panels"></p>

## Why

Finder is built for the mouse. If your hands remember **F5 / F6 / F8**, **Tab** between panels and **Insert** to select, ExoCommander gives you that on the Mac — written in Swift and AppKit, not a web page in a wrapper: it starts at once and stays light.

## Install

**Homebrew**

```sh
brew tap jandiradmin/tap
brew trust jandiradmin/tap
brew install --cask exocommander
```

**Or download** the [latest release](https://github.com/jandiradmin/ExoCommander/releases/latest), unzip it and move ExoCommander to Applications.
Signed with Developer ID and notarized by Apple: it opens without warnings. Universal (Apple silicon + Intel), macOS 13 Ventura or later.

## What it does

**Panels and keyboard**
- Two panels, Far Manager keys: `Tab`, `Enter`, `F3` view, `F4` edit, `F5` copy, `F6` move, `F7` new folder, `F8` delete, `⇧F5` copy under a new name, `⇧F6` rename
- Filter by typing — in any keyboard layout (`ghbdtn` finds `привет`), masks like `*.jpg;*.png`
- Select with `Insert`, `⇧↑↓`, by mask (`Num +` / `Num −`); favorites, recent folders, back / forward history per panel
- Sorting as in Far Manager, folders on top; every command also in the macOS menu, `F1` lists all keys

**Files**
- Copy, move and delete in the background with two progress bars and a queue; on a name conflict: replace, if newer, keep both, skip, **merge** folders, **append** text files
- Quick Look on `Space`, a built-in viewer for any file as text or HEX (`⌥F3`)
- Drag & drop and the clipboard work with Finder both ways
- Permissions, group and dates (`⌃P`), also for many files at once and on servers
- Thumbnails of pictures, videos and PDFs in the other panel

**Archives and servers**
- zip, rar, 7z, tar, tgz, iso open **like folders**: look inside, preview, extract only what you need with `F5`
- **SFTP**: `⌘K` or type `user@host:/path`; uses your `~/.ssh/config`, keys, agent and ProxyJump, as in Terminal. Upload and download with `F5` / `F6`

**Command line and tools**
- A real zsh one line under the panels (`` ⌃` ``), `⌃O` shows the whole terminal as in Far Manager; `cd` moves the panel, the panel's folder follows into the shell
- `F2` user commands with Far-style placeholders (`!.!`, `%f`, `!?Question?default!`)
- Multi-Rename (masks, counter, find & replace, regex, transliteration, preview, undo)
- Find Files (`⇧F7`): masks, depth, text inside files, regular expressions, Spotlight

**Looks**
- 14 themes (Solarized, Nord, Gruvbox, Monokai, Zenburn, Tomorrow, pastels…), transparency and blur, your font and size
- English, Українська, Русский

<p align="center">
  <img src="media/archive.png" width="860" alt="An archive opened like a folder">
</p>

<table>
  <tr>
    <td><img src="media/theme-far-pastel.png" alt="Far pastel theme"></td>
    <td><img src="media/theme-nord-transparent.png" alt="Nord, transparent"></td>
  </tr>
  <tr>
    <td><img src="media/theme-light.png" alt="Light theme"></td>
    <td><img src="media/theme-monokai.png" alt="Monokai theme"></td>
  </tr>
</table>

## FAQ

**Is there a Total Commander or Far Manager for Mac?** ExoCommander is a native dual-pane (orthodox) file manager for macOS built on the same ideas: two panels, F-keys, `Insert` to select, a command line. It is not a port, and it is an alternative to Finder, Midnight Commander and Double Commander as well.

**How do I open rar or 7z on a Mac?** Press `Enter` on the archive: it opens like a folder, and `F5` copies out only the files you need.

**How do I batch rename files on a Mac?** Select them and open File → Multi-Rename: masks, a counter, find & replace, regular expressions, with a preview.

**Is there an SFTP client?** Yes, built in: `⌘K`, with your SSH keys and `~/.ssh/config`.

**Does it run on Intel Macs?** The app is universal and the Intel version passes the same automatic tests, but it has not been tried on a real Intel Mac yet. If you have one, please [tell me how it works](https://github.com/jandiradmin/ExoCommander/issues).

## Feedback

Found a bug or missing a Far Manager habit? Open an [issue](https://github.com/jandiradmin/ExoCommander/issues).
If ExoCommander is useful to you, a ⭐ helps other people find it.

This repository holds the releases; the source code is not public.

---

## Українська

**Рідний двопанельний файловий менеджер для macOS у дусі Far Manager і Total Commander.** Усе з клавіатури (F5, F6, F8, Tab, Insert), архіви й SFTP-сервери відкриваються як теки, командний рядок під панелями, власні команди на F2, групове перейменування, пошук файлів, 14 тем.

- **Homebrew:** `brew tap jandiradmin/tap && brew trust jandiradmin/tap && brew install --cask exocommander`
- **Або завантажте** [останню версію](https://github.com/jandiradmin/ExoCommander/releases/latest), розпакуйте й перенесіть у «Програми». Підписаний і завірений Apple — відкривається без попереджень.
- **Сайт і документація:** [exocommander.top/uk](https://exocommander.top/uk/) · **Помилки та ідеї:** [Issues](https://github.com/jandiradmin/ExoCommander/issues)
- macOS 13 Ventura або новіша, Apple silicon чи Intel.

## Русский

**Родной двухпанельный файловый менеджер для macOS в духе Far Manager и Total Commander.** Всё с клавиатуры (F5, F6, F8, Tab, Insert), архивы и SFTP-серверы открываются как папки, командная строка под панелями, свои команды на F2, групповое переименование, поиск файлов, 14 тем.

- **Homebrew:** `brew tap jandiradmin/tap && brew trust jandiradmin/tap && brew install --cask exocommander`
- **Или скачайте** [последнюю версию](https://github.com/jandiradmin/ExoCommander/releases/latest), распакуйте и перенесите в «Программы». Подписано и заверено Apple — открывается без предупреждений.
- **Сайт и документация:** [exocommander.top/ru](https://exocommander.top/ru/) · **Ошибки и идеи:** [Issues](https://github.com/jandiradmin/ExoCommander/issues)
- macOS 13 Ventura или новее, Apple silicon или Intel.

---

Also by the same author: [ExoKey](https://exokey.top) — keyboard layout auto-switcher · [ExoCalc](https://github.com/jandiradmin/ExoCalc) — notepad calculator.
