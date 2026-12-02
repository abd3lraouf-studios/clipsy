<p align="center">
    <img src="art/readme/banner.png" alt="Clipsy" width="100%">
</p>

<!-- BEGIN abd3lraouf-studios:hero -->
<h1 align="center">Clipsy — your clipboard history, a key away</h1>

<p align="center">
    <strong>Everything you copy, kept, searched as you type, and pasted back where you were.</strong><br>
    macOS 13+ · Windows 10+ · Free
</p>

<p align="center">
    <a href="https://github.com/abd3lraouf-studios/clipsy/releases/latest"><strong>Download — macOS, Windows →</strong></a>
</p>

<p align="center">
    <a href="https://abd3lraouf.dev/projects/clipsy/">abd3lraouf.dev/projects/clipsy/</a>
</p>
<!-- END abd3lraouf-studios:hero -->

Clipsy keeps what you copy: text, links, images and files, with the app
each came from. Press **Ctrl+Alt+V** on Windows or **⇧⌘C** on a Mac, and
your history opens where you are. Type to find something, press Enter, and
it is pasted into the app you were in.

<p align="center">
    <img src="art/readme/screenshot-history.png" alt="Clipsy's history: two pinned items, then the newest copies, each with its app and how long ago" width="420">
</p>

It follows [Maccy](https://github.com/p0deje/Maccy)'s way of working: fast,
keyboard first, and out of the way. It is written in Go with
[MyGo](https://github.com/egoist/mygo)'s native UI. This repository holds
its releases, the feed the app updates itself from, and its changelog.

## What it does

- **Everything you copy, kept.** Text, links, images and files, each with
  the real icon of the app it came from, the newest first.
- **Search as you type.** Fuzzy, exact, regular expression or mixed, chosen
  from the search field's menu, with what matched marked in each row.
  **Tab** cycles the kinds: text, links, images, files, pinned.
- **Pins.** Pin what you use often and give it a letter: press Ctrl and the
  letter (⌘ on a Mac) and it is pasted. Pins stay when you clear the history.
- **Quick Look and details.** **Space** shows the chosen item large. Rest on
  a row and a card beside the list tells you where it came from, when, how
  often you copied it and its size.
- **Undo.** Removed something by mistake? **Ctrl+Z** (⌘Z) brings it back.
- **Private by design.** Your history stays on your computer: Clipsy has no
  account and sends it nowhere. Copies that password managers mark as
  private are never recorded, and you can ignore apps by name and text by
  pattern.
- **Notifications that look the part.** A glass card tells you what you
  copied and from where. Choose its corner, how long it stays, how many
  show and how much they say, or use the system's notifications, or none.
- **Your look.** Light, dark or glass, and motion set to Cinematic, Snappy
  or Off.

<p align="center">
    <img src="art/readme/screenshot-cards.png" alt="Clipsy's notification cards: a copy, a paste that needs permission, and an update ready to restart" width="380">
</p>

<p align="center">
    <img src="art/readme/screenshot-settings.png" alt="Clipsy Settings: the Notifications page with a live preview and the corner picker" width="80%">
</p>

## Keys

| | Windows | macOS |
|---|---|---|
| Open the history | Ctrl+Alt+V | ⇧⌘C |
| Paste the chosen item | Enter | Return |
| Paste item 1 to 9 | Ctrl+1 … Ctrl+9 | ⌘1 … ⌘9 |
| Paste a pinned item | Ctrl+its letter | ⌘+its letter |
| Quick Look | Space | Space |
| Next kind (text, links, images, files, pinned) | Tab | Tab |
| Pin or unpin | Alt+P | ⌥P |
| Undo a removal | Ctrl+Z | ⌘Z |
| Settings | Ctrl+, | ⌘, |

The key that opens the history can be changed in Settings › General.

## Install

Download the file for your system from the
**[latest release](https://github.com/abd3lraouf-studios/clipsy/releases/latest)**.

| System | Runs on | File | Notes |
|---|---|---|---|
| **macOS** | macOS 13 or later, Apple silicon and Intel | `clipsy-<version>.dmg` | Signed and notarized by Apple. Open the disk image and drag Clipsy to Applications. To paste for you, Clipsy asks for Accessibility access the first time. |
| **Windows** | Windows 10 or later, x64 or ARM64 | `clipsy-setup-<version>-amd64.exe`, `-arm64.exe` | Installs for you alone, in `%LOCALAPPDATA%\Programs\Clipsy`, with no administrator prompt. Remove it in Settings › Apps. Its icon starts under **^** in the taskbar, as every new app's does: drag it beside the clock to keep it in view. **Not code-signed yet**, so SmartScreen warns: see below. |

### One-line install

Windows, in PowerShell:

```powershell
irm https://github.com/abd3lraouf-studios/clipsy/releases/latest/download/install.ps1 | iex
```

macOS:

```sh
curl -fsSL https://github.com/abd3lraouf-studios/clipsy/releases/latest/download/install.sh | sh
```

Both scripts pick the build for your computer, check it against the
release's `SHA256SUMS` (and on a Mac its signature), and install it.

### "Windows protected your PC"

The Windows installer is not code-signed yet, so Microsoft Defender
SmartScreen stops it the first time. Choose **More info**, then
**Run anyway**. To check the file first, compare its SHA-256 with its line
in the release's `SHA256SUMS`:

```powershell
Get-FileHash .\clipsy-setup-<version>-amd64.exe
```

## Updates

Clipsy updates itself from this repository's releases. Updates are signed
with an Ed25519 key that only the maintainer holds, and the app installs
only an update carrying that signature. It checks every few hours; to check
now, choose **Check for Updates…** in the history's **⋯** menu or in
Settings › Updates. What each version changed is in
[CHANGELOG.md](CHANGELOG.md) and on its
[release](https://github.com/abd3lraouf-studios/clipsy/releases).

## Reporting issues

Bugs and ideas are welcome as [issues](https://github.com/abd3lraouf-studios/clipsy/issues),
or through the studio's contact form at
[abd3lraouf.dev/#contact](https://abd3lraouf.dev/#contact). Report a security
problem privately, through the contact form or
[GitHub's private vulnerability reporting](https://github.com/abd3lraouf-studios/clipsy/security/advisories/new),
not in a public issue.

Clipsy's source is not public, so this repository takes issues, not pull
requests.

<!-- BEGIN abd3lraouf-studios:press -->
## Press & marketing assets

Clipsy is a clipboard manager for macOS and Windows. It keeps what you copy, text, links, images and files, each with the app it came from; opens at Ctrl+Alt+V on Windows or ⇧⌘C on a Mac; finds anything as you type; and pastes it into the app you were in. Your history stays on your computer. It is free.

**Naming.** Written "Clipsy": one word, capital C. Clipsy follows the way of working of Maccy, by Alex Rodionov, and is not affiliated with it.

The press kit — icons, screen art, boilerplate, the fact sheet and a downloadable
archive — is at **[abd3lraouf.dev/press/clipsy/](https://abd3lraouf.dev/press/clipsy/)**.
<!-- END abd3lraouf-studios:press -->

## Credits

- **[Maccy](https://github.com/p0deje/Maccy)**, by Alex Rodionov, MIT
  License, whose way of working Clipsy follows. Clipsy has no Maccy code
  and is not affiliated with it.
- **[MyGo](https://github.com/egoist/mygo)**, by EGOIST, MIT License: the UI,
  the installers and the updates.
- **[Font Awesome Pro](https://fontawesome.com)** icons, under their own
  license.

## License

Clipsy is © 2026 abd3lraouf, LLC. See [LICENSE](LICENSE) and
[NOTICE.md](NOTICE.md).
