<div align="center">

<sub>**English** · [Français](README.fr.md)</sub>

<img src="assets/hero.jpg" alt="Héon, a fast and calm browser for Mac" width="100%">

**A calm, native browser for Mac, with vertical tabs and spaces, and extensions you write with Claude.**<br>
Free. No ads. No account. No telemetry.

<br>

<a href="https://github.com/Andre27aj/heon-versions/releases/latest/download/Heon-arm64.dmg"><img src="https://img.shields.io/badge/Download_for_Mac-8B5CF6?style=for-the-badge&logo=apple&logoColor=white" alt="Download for Mac" height="46"></a>

<br>

<a href="https://github.com/Andre27aj/heon-versions/releases/latest"><img src="https://img.shields.io/github/v/release/Andre27aj/heon-versions?label=version&color=c47cff" alt="Latest version"></a>
<img src="https://img.shields.io/badge/macOS_14+-Apple_silicon-a99cff" alt="macOS 14+, Apple silicon">
<img src="https://img.shields.io/badge/price-free-f58fb6" alt="Free">
<img src="https://img.shields.io/badge/native-Swift_%2B_WebKit-ff8fb1" alt="Native: Swift + WebKit">

<sub>Apple silicon Macs (M1 and later) · macOS 14 or later · automatic, signed updates</sub>

</div>

---

## Coming from Arc?

Héon imports your **spaces, pinned tabs, folders and favorites** from Arc. Until you have done it, ⌘T suggests **Import from Arc**; it is also in the File menu (Import › From Arc…).

> **Import before you uninstall Arc.** Héon reads Arc's own sidebar file (`~/Library/Application Support/Arc/StorableSidebar.json`). If you delete Arc and its data first, there is nothing left to import. After a successful import, Héon keeps a copy of that file in its own data folder.

Bookmarks, history and passwords from **Chrome, Brave, Edge, Vivaldi and Arc**, and bookmarks and history from **Safari**, can be imported too (File › Import › From another browser).

## What makes it different

1. **Write your own extensions with Claude.** Describe what you want ("hide the comments on this site", "make the background green on example.com") and the AI writes the CSS and JavaScript. Use the AI you set up in Héon (Addons & Security › Custom extensions › Create with AI), or connect **Claude Desktop**, which can create and fix extensions for you. A new or changed extension always arrives **paused**: you see its sites and code, and you turn it on yourself. Each one runs on its own, only on the sites it declares, with no access to your passwords, cards, addresses or files, and never in private browsing.
2. **A small catalog instead of a pile of switches.** The built-in extras (DeArrow, Return YouTube Dislike, YouTube without thumbnails or Shorts, .mov playback on Google Drive, link preview, the LanguageTool checker…) are listed in a catalog with the sites they touch and the services they contact. Nothing from the catalog runs until you add it.
3. **Vertical tabs, spaces and ⌘T.** Spaces with their own pinned tabs and folders, today's tabs that archive themselves after 12 hours, a command bar that finds a tab, a page from your history or an action, and a Ctrl+Tab switcher with previews. If the address you type is already open, ⌘T takes you to that tab.
4. **Private by default.** A built-in ad, tracker and cookie-banner blocker, HTTPS only, tracking parameters removed from links (and from links you copy), phishing protection. No account and no statistics: nothing is sent to the developer.
5. **Native and light.** Swift and WebKit (Safari's engine): a 5 MB download, quick to start, easy on memory and battery.

## What doesn't work yet

- **Passkeys**: use your password instead ("Try another method" on the site).
- **Intel Macs** and **Windows**: not supported for now.
- **Web extensions** (the WebExtension format used by most Chrome extensions) need **macOS 15.4** or later. Custom extensions written in Héon work on macOS 14.
- Héon is **not notarized by Apple yet**, so macOS asks for confirmation the first time (see *Install*).

## Privacy: what leaves your Mac

Nothing is ever sent to the developer. Here is every outside service Héon talks to.

**On a fresh install, without you doing anything:**

| Service | What it receives | When |
| --- | --- | --- |
| Google (`www.google.com/s2/favicons`) | The domain names of the sites in your tabs, to show their icons | When a tab needs an icon |
| Your search engine (Google by default) | What you type in ⌘T, without cookies | While you type (suggestions can be turned off; never in a private space) |
| `easylist.to`, `filters.adtidy.org`, `secure.fanboy.co.nz`, `easylist-downloads.adblockplus.org` (regional lists such as the French one) | Nothing personal: the blocker lists are downloaded | When the lists are updated |
| `malware-filter.gitlab.io` | Nothing personal: the phishing list is downloaded | Every 2 days |
| GitHub (`api.github.com`) | Nothing personal | Update check |
| `api.frankfurter.app` | Nothing personal | Currency rates for ⌘T, at most once every 20 hours |
| SponsorBlock (`sponsor.ajay.app`) | The first 4 characters of a hash of the YouTube video ID (not the ID itself) | When you watch a YouTube video |
| Have I Been Pwned (`api.pwnedpasswords.com`) | The first 5 characters of the SHA-1 hash of a password, never the password | When a password is saved or checked |

**Only if you turn it on or use it:**

- **Catalog extras**: DeArrow and Return YouTube Dislike (the YouTube video ID), Google Drive .mov playback (`drive.usercontent.google.com`), LanguageTool (the text you type in fields, sent to `languagetool.org`).
- **AI** (off by default): the AI you choose. A model on your Mac (Ollama or LM Studio), OpenRouter, Codex (ChatGPT), or your Anthropic API key.
- **Claude Desktop** (off by default): see below.
- **Others**: "Search for me" (DuckDuckGo), Duck e-mail addresses, live folders with a GitHub token, installing an extension from the Chrome Web Store, translating a page with Google, encrypted iCloud sync, your calendar feed.

## What Claude can see

Only if you turn on Settings › AI › Claude Desktop (off by default; while it is off, nothing listens). Claude Desktop then reaches Héon through a local connection on your Mac. There is no network port.

- **It can**: list your tabs (title, address, space), open a web address in a new tab, read the text of a page (Héon asks you the first time for each site, and you can remove a site later), and list, read, create and update your custom extensions.
- **It can't**: see private tabs; read passwords, cards, addresses or cookies; run its own JavaScript in your pages; or turn an extension on. Everything it writes arrives paused, and you turn it on yourself.
- Page text is passed to Claude marked as untrusted web content.
- Héon never signs in to a Claude.ai account. Claude Desktop calls Héon, not the other way around.

## Install

1. **[Download Héon](https://github.com/Andre27aj/heon-versions/releases/latest/download/Heon-arm64.dmg)** (Apple silicon Mac: M1, M2, M3, M4…).
2. Open the `.dmg` and drag **Héon** into **Applications**.
3. **First launch**: Héon isn't notarized by Apple yet, so macOS asks for confirmation once.
   - Open Héon (macOS shows a warning), then go to **System Settings › Privacy & Security** and, at the bottom, click **"Open Anyway"**.
   - Or, in Terminal: `xattr -dr com.apple.quarantine /Applications/Heon.app`

After that, Héon **updates itself**. Each update is signed, and Héon checks the signature before installing it.

<details>
<summary><b>Keyboard shortcuts</b></summary>

| Shortcut | Action |
| --- | --- |
| ⌘T | Command bar / new tab |
| ⌘L | Edit the address |
| Ctrl+Tab | Tab switcher with previews |
| ⌘-click · ⇧⌘-click | Open a link in the background · and go to it |
| ⇧-click | Open a link in Peek |
| ⌘N / ⇧⌘N | New window / private window |
| ⌘W / ⇧⌘T | Close / reopen a tab (even after a restart) |
| ⇧⌘] / ⇧⌘[ | Next / previous tab |
| ⌘D | Pin / unpin |
| ⌘S | Show / hide the sidebar |
| ⌃⇧= | Split view |
| ⌥⌘R | Reader mode |
| ⌥⌘T | Translate the page |
| ⌥⌘P | Passwords |
| ⌥⌘L | Downloads |
| ⇧⌘A | Addons & Security |
| ⇧⌘C | Copy the link (without tracking parameters) |
| ⌘F, ⌘G / ⇧⌘G, ⌘E | Find in page, next / previous result, find selection |
| ⌘±, ⌘0 | Zoom |
| ⇧⌘S | Save the page (PDF, image, web archive…) |
| ⇧⌘D / ⌥⌘Y | Add to the reading list / open it |
| ⌃M | Mute the tab |

</details>

## FAQ

<details>
<summary><b>Is it really free?</b></summary>

Yes. No subscription, no ads, no account, no data sold. Héon sends nothing to the developer.

</details>

<details>
<summary><b>Why does macOS show a warning the first time?</b></summary>

Héon isn't notarized by Apple yet. Every update, though, is **signed**: Héon checks the signature before installing and refuses any version that doesn't come from the developer.

</details>

<details>
<summary><b>Is a custom extension safe?</b></summary>

It can read and change the pages of the sites it declares, and send data from them, like any browser extension. That's why it always arrives paused and shows you its sites and code before you turn it on. An extension that runs on all sites asks for a second confirmation. If its files change on disk after you turned it on, it goes back to paused. It has no access to Héon's passwords, cards, addresses or files, and never runs in private browsing.

</details>

<details>
<summary><b>Where is my data? How do I uninstall?</b></summary>

Everything stays on your Mac, in `~/Library/Application Support/Arco` (passwords and cards are in the macOS keychain). To uninstall, move **Héon** from Applications to the Trash; delete that folder to erase everything.

</details>

---

<div align="center">
<img src="assets/icon.png" width="64" alt="">
<br>
<sub>This repository holds Héon's installers and this guide. Source code: <a href="https://github.com/Andre27aj/Heon">Andre27aj/Heon</a> · <a href="LICENSE">MIT license</a> · <a href="CHANGELOG.md">changelog</a> · Héon is not affiliated with The Browser Company or Arc.</sub>
</div>
