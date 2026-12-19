<div align="center">

<img src="img/icon.jpg" width="120" alt="Pratama Next icon">

# Pratama Next

**A Shizuku shell and module runner for Android.**<br>
No root required. Check your device, run shell commands, add a module zip and tap **Run**.

<br>

<a href="https://github.com/4crul/PratamaNext/raw/refs/heads/main/release/pratama-next.apk"><img src="https://img.shields.io/badge/DOWNLOAD-APK-2ea44f?style=for-the-badge&logo=android&logoColor=white" alt="Download APK"></a>
&nbsp;
<a href="https://youtube.com/@fourcrul"><img src="https://img.shields.io/badge/TUTORIAL-NYA-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Subscribe on YouTube @fourcrul"></a>

<br>

![Android](https://img.shields.io/badge/Android-6.0%2B-3DDC84?logo=android&logoColor=white)
![Requires Shizuku](https://img.shields.io/badge/requires-Shizuku-6d4aff)
![Version](https://img.shields.io/badge/version-1.0-blue)
![Package](https://img.shields.io/badge/package-com.fourcrul.pratama.next-lightgrey)

[Overview](#overview) · [Installation](#installation) · [Usage](#usage) · [Architecture](#architecture) · [Writing modules](#writing-modules) · [4script reference](#4script-reference) · [Security](#security-model) · [Troubleshooting](#troubleshooting)

</div>

<br>

<table>
  <tr>
    <td width="33%" align="center"><img src="img/ss1.jpg" width="100%" alt="Info tab"></td>
    <td width="33%" align="center"><img src="img/ss2.jpg" width="100%" alt="Shell tab"></td>
    <td width="33%" align="center"><img src="img/ss3.jpg" width="100%" alt="Module tab"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Info</b></sub></td>
    <td align="center"><sub><b>Shell</b></sub></td>
    <td align="center"><sub><b>Module</b></sub></td>
  </tr>
</table>

## Overview

Pratama Next has three tabs. **Info** shows your device. **Shell** is a terminal that runs through Shizuku. **Module** runs zip packages made by script authors. Everything that touches files goes through a persistent `rish` shell, so Android's storage restrictions (including `Android/data`) don't get in the way.

| | |
| --- | --- |
| **Shizuku-powered** | Commands run through a long-lived `rish` shell. Status shows in the header chip: `Rish ready`, `Mengecek...` or `Rish off`. |
| **Device info** | Chipset, process node, GPU, model, RAM, storage, Android version, API level, architecture and uptime. |
| **Shell tab** | A terminal with command history, a path picker, a stop button for running commands, and a working directory that follows `cd`. |
| **Modules** | A module is a zip with a `config.sh`. Three types: `web-shell` (a web page), `shell` (install and uninstall scripts) and `web-app` (a page pinned to your home screen). |
| **4script** | A small scripting language with 16 file commands: copy, move, edit, extract zip, make zip, search and more. |
| **Runs in the background** | A foreground service keeps the app and the `rish` shell alive. Tap **Keluar** in the notification to stop it. |
| **Online modules** | Module pages can send `http` and `https` requests with `fetch()` or `four.http()`. |
| **Crash report** | If the app crashed last time, the next launch shows the stack trace with **Copy** and **Lanjutkan** (continue) buttons. |
| **Simple management** | Add, run, inspect and delete modules from the Module tab. Delete needs a second tap to confirm. |

## Installation

**Requirements**

- Android 6.0 (API 23) or newer. The APK declares a minimum of Android 5.0, but Shizuku itself needs 6.0.
- [Shizuku](https://shizuku.rikka.app) installed and **running** (via wireless debugging, ADB or root)

**Steps**

1. Download the APK from [`release/`](release) and install it.
2. Start Shizuku.
3. Open Pratama Next and allow it in Shizuku when asked.

## Usage

1. Check the chip in the header. **`Rish ready`** means you're good to go. If it shows `Rish off`, start Shizuku and tap the chip to check again. Returning from the Shizuku app checks automatically. Long-press the chip to open Shizuku.
2. **Info** tab: read your device details.
3. **Shell** tab: type a command and press Enter. The folder button inserts a path, the square button stops a running command, the trash button clears the screen. `clear` also works.
4. **Module** tab: tap **Tambah module**, pick a module zip, then tap **Run**.

To remove a module, tap **Hapus**. The button changes to `Yakin?`. Tap it again within 3 seconds to confirm. The **i** button shows the module's details.

The **i** button in the header shows the app version and links to the WhatsApp channel, YouTube and GitHub.

> [!WARNING]
> Deleting a module only removes it from the app. Files it already placed on your device stay there. Run the module's uninstall action first if it has one.

## Architecture

```mermaid
flowchart TD
    A[Module zip] --> B[App folder]
    B --> C[Popup page]
    C --> D[4script / four API]
    D --> E[Command executor]
    E --> F[Shizuku rish]
    F --> G[(Your device)]
```

1. **Add.** The zip is extracted into the app's private external folder (`Android/data/com.fourcrul.pratama.next/files/modules/mXXXX`). It must contain `config.sh` at its root or inside a single top-level folder. Zips with `..` paths are rejected, and so is a `type` other than `web-shell`, `shell` or `web-app`.
2. **Run.** The page is served from a virtual host, `https://mXXXX.module.local`. `web-shell` opens your page in a popup frame, `shell` opens a built-in terminal page, and `web-app` pins a shortcut to your home screen. `http`/`https` requests to other hosts go to the internet, but external web pages can't be opened inside the app.
3. **Inject.** Before an HTML page is shown, the app extracts every `<4script>...</4script>` block, then injects the built-in engine. The page gets a global `four` object.
4. **Execute.** A page calls `four.script('block')`, a file command such as `four.copy(...)`, or a shell command with `four.sh()` / `four.run()`. The command executor validates paths and runs the real command through the shell. The result returns as a JavaScript Promise.
5. **Shell.** On launch the app copies `rish` and `rish_shizuku.dex` from its assets (the dex is replaced after every app update) and starts them as one shared session. It then runs `id -u`: a result of `2000` (shell) or `0` (root) means **Rish ready**. The check times out after 12 seconds. While ready, a watchdog pings the session every 20 seconds and restarts it if it died.

## Writing modules

A module is a zip. For example:

```
my-module.zip
├── config.sh        required
├── src/
│   ├── index.html   the page (web-shell and web-app)
│   ├── icon.png
│   └── pack.zip
├── install.sh       used by the "shell" type
└── uninstall.sh     used by the "shell" type
```

### config.sh

One `key = {value}` per line. Braces are optional. Lines starting with `#` or `//` are comments.

```
type = {web-shell}
name = {Demo module}
author = {Fourcrul}
version = {1.0}
desk = {One line about what this module does}
icon = {src/icon.png}
html = {src/index.html}
minver = {1.0}
```

| Key | Description | Default |
| --- | --- | --- |
| `type` | `web-shell`, `shell` or `web-app` (required) | none |
| `name` | Name shown in the list | folder name (`mXXXX`) |
| `author` | Author name | empty |
| `version` | Module version | empty |
| `desk` | Description (`desc` also works) | empty |
| `icon` | Path of the icon inside the zip | built-in icon |
| `html` | Path of the page (`web-shell` and `web-app`) | none |
| `app` | Label of the home screen shortcut (`web-app`) | `name` |
| `minver` | Minimum Pratama Next version needed to run the module | `1.0` |

Icon and page paths are looked up as given, then under `src/` and `web/`.

### Module types

| Type | What Run does |
| --- | --- |
| `web-shell` | Opens a popup with the module's icon, name and author, and loads your `html` page inside it. |
| `shell` | Opens a terminal page with **Install** and **Uninstall** buttons. They run `install.sh` and `uninstall.sh` from the module folder, and stream the output live. |
| `web-app` | Pins a shortcut to your home screen (icon and `app` name from `config.sh`). Tapping the shortcut opens the page full screen, outside the main app. |

Running any module needs `Rish ready`. A module whose `minver` is newer than the app is disabled and tells you which version it needs.

Shell scripts run with the module folder as the working directory, and `MODDIR` is set to that folder.

### The page

A `web-shell` or `web-app` page is **a regular web page**. There's no required layout: use as many buttons as you like, show images, add text, build your own design. Anything HTML, CSS and JavaScript can do works, including CDN files, remote images and web APIs. Bundle anything that has to work offline.

Images, CSS and JS files from your zip are served as normal files, so `<img src="/src/photo.png">` and `<script src="/app.js">` work as expected.

<details>
<summary><b>Example: a page with two buttons</b></summary>

```html
<!doctype html><html><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>body{margin:0;padding:14px;color:#fff;font:700 16px monospace;text-align:center}
button{display:block;width:100%;height:48px;margin:10px 0;color:#fff;font:700 18px monospace;border:3px solid #fff;background:rgba(0,0,0,.15)}
#o{margin-top:12px;font-size:14px}</style></head>
<body>
<button id="p">INSTALL</button><button id="c">REMOVE</button><div id="o">Ready.</div>

<4script>
install:
  extractzip /module/src/pack.zip /sdcard/Download/demo timpa
remove:
  delete /sdcard/Download/demo
</4script>

<script>
function go(n){
  var o=document.getElementById('o');
  o.textContent='Running '+n+'...';
  four.script(n).then(
    function(){o.textContent=n+' done';four.toast(n+' done')},
    function(e){o.textContent='Failed: '+e.message}
  )
}
document.getElementById('p').onclick=function(){go('install')};
document.getElementById('c').onclick=function(){go('remove')};
</script></body></html>
```

When INSTALL is pressed, `extractzip` unpacks the zip bundled in the module into `/sdcard/Download/demo`, overwriting old files. REMOVE deletes that folder.

> **Tip:** build the zip so its folder structure matches the folder you want to write into.

</details>

## 4script reference

### Syntax

```
// comment
# also a comment

install:
  extractzip /module/src/pack.zip /sdcard/Download/demo timpa
  addfile /sdcard/Download/demo/note.txt "line 1\nline 2" timpa

remove:
  delete /sdcard/Download/demo
```

- **Blocks** are declared as `name:` on their own line (letters, digits, `_`, `-`). Lines below belong to that block until the next one starts. Lines before any block belong to a block named `main`.
- **Execution order.** Steps run one at a time from the top. If a step fails, the block stops and `four.script()` rejects with the error message.
- **Comments** are lines starting with `//` or `#`.
- **Arguments** are separated by spaces. Wrap an argument containing spaces in double quotes. Inside quotes, `\n` is a newline.
- **`timpa`** (or `overwrite`) at the end of a line allows overwriting existing files. Without it, commands that write to an existing path fail with `sudah ada (pakai timpa)`. `extractzip` is the exception: without `timpa` it skips existing files instead of failing.
- Command names are case-insensitive. Paths and file names are case-sensitive.

### Commands

Every `PATH`, `SRC` and `DST` must start with `/storage`, `/sdcard` or `/module`. (`spawn` takes a command instead.)

| Command | Usage | Description |
| --- | --- | --- |
| `copy` | `copy SRC DST [timpa]` | Copy a file or folder (recursive). If `DST` ends with `/`, the item is placed inside that folder. |
| `move` | `move SRC DST [timpa]` | Move. `DST` behaves like in `copy`. |
| `edit` | `edit FILE FIND REPLACE` | Replace every occurrence of `FIND` in a text file. Fails if `FIND` isn't found. |
| `delete` | `delete PATH` | Delete a file, or a folder with its contents. |
| `addfile` | `addfile PATH [TEXT] [timpa]` | Create a file, optionally with content. Parent folders are created. |
| `adddir` | `adddir PATH` | Create a folder and its parents. |
| `cat` | `cat PATH` | Read a text file. |
| `extractzip` | `extractzip ZIP DSTDIR [timpa]` | Extract a zip. Zips containing `../` are rejected. |
| `makezip` | `makezip DESTZIP SRC... [timpa]` | Pack one or more sources into a zip. |
| `rename` | `rename PATH NEWNAME [timpa]` | Rename. `NEWNAME` is a name only, without `/`. |
| `list` | `list PATH` | List a folder. Folder names end with `/`. |
| `info` | `info PATH` | File info as JSON: `name`, `type` (`file`/`dir`), `size`, `mtime`. |
| `exists` | `exists PATH` | `true` or `false`. |
| `search` | `search NAME [DIR]` | Find files and folders by name (case-insensitive, max 200 results). Searches the module folder if `DIR` is omitted. |
| `getfile` | `getfile PATH` | File contents as base64 (max 20 MB). |
| `getdir` | `getdir PATH` | All files in a folder as JSON `{ "relative/path": "base64" }` (folder max 20 MB). |
| `spawn` | `spawn COMMAND` | *(1.1+)* Run a shell command detached in the background. Returns its pid immediately. Takes a command, not a path. |

Commands that read or write text (`cat`, `edit`, `addfile`) are limited to 4 MB.

### JavaScript API

Every module page has a global `four` object:

```js
four.script('install')    // run a 4script block, returns a Promise
four.blocks()             // block names, e.g. ['install', 'remove']

four.sh('ls /sdcard')     // run a shell command -> Promise({ out, code })
four.sh('ls /module/src')   // 1.1+: /module works in shell too (1.0: use "$MODDIR/src")
four.spawn('sh /module/src/w.sh') // 1.1+: detached background command -> Promise(pid)
four.run('ls /sdcard', function (text) { /* live output */ })
                          // streaming shell -> Promise(exitCode)
four.kill()               // stop streaming commands started by this page

four.toast('Hello')       // native Android toast
four.close()              // close the popup
four.http(url, options)   // http/https request, returns a Promise

four.storage              // "/storage"
four.module               // "/module"
four.version              // "1.0"
four.api                  // 1
```

Every file command in the table is also a function returning a Promise, with the same arguments as in 4script:

```js
four.exists('/sdcard/Download/file.bin').then(function (found) {
  // found: true / false
});

four.list('/sdcard/Download').then(function (lines) {
  // lines: array of names
});

four.info('/sdcard/Download').then(function (i) {
  // i: { name, type, size, mtime }
});

four.copy('/module/src/a.png', '/sdcard/Download/', 'timpa');
```

Result types: `list` and `search` return an array of strings, `info` and `getdir` return an object, `exists` returns a boolean, and everything else returns a string.

### Internet requests

Plain `fetch()` works when the server allows cross-origin (CORS) requests. If it doesn't, use `four.http()`, which sends the request from Java and isn't subject to CORS.

```js
four.http('https://example.com/api', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ a: 1 })
}).then(function (r) {
  // r: { status, headers, body }
}, function (e) {
  four.toast(e.message);
});
```

| Option | Description | Default |
| --- | --- | --- |
| `method` | HTTP method (`PATCH` isn't supported) | `GET` |
| `headers` | Object of request headers | none |
| `body` | Request body as a string | none |
| `base64` | `true` returns the response body as base64, for binary files | `false` |

An HTTP error status such as 404 still resolves, so check `r.status`. Responses are limited to 10 MB. The connect timeout is 15 seconds and the read timeout is 30 seconds.

### Paths and limits

| Alias | Resolves to |
| --- | --- |
| `/storage` | `/storage` |
| `/sdcard` | `/storage/emulated/0` |
| `/module` | The module's own folder |

- Any other path is rejected by the file commands, and so is any path containing `..`.
- `/storage`, `/storage/emulated`, `/storage/emulated/0` and the module folder itself can't be deleted, moved, renamed or overwritten. Their contents can.

### Paths in shell commands

`/module` is an alias for the module's folder. **Since 1.1** it also works inside shell commands (`four.sh()`, `four.run()`, `four.spawn()`): the app replaces it with the real path before the command runs, in any quoting.

```js
four.sh('ls /module/src');
four.sh('unzip -o "/module/src/pack.zip" -d /sdcard/Android/data/com.example.game/files/');
```

**On 1.0** the shell does not know `/module`, so `four.sh('ls /module')` fails. Use `$MODDIR` instead. It is exported by every shell command on all versions and holds the real path, `Android/data/com.fourcrul.pratama.next/files/modules/mXXXX`.

| | File commands (`four.*`, 4script) | Shell (`four.sh`, `four.run`, `install.sh`) |
| --- | --- | --- |
| Module folder | `/module/...` | `$MODDIR/...` (all versions), `/module/...` (1.1+) |
| Internal storage | `/sdcard/...` or `/storage/...` | `/sdcard/...` or any real path |

Notes:

- The replacement only touches `/module` when it stands alone as a path, so `/system/module/x`, `/data/adb/modules` and `$(pwd)/module` are left alone. It is plain text replacement, so a literal `"/module/x"` that you `echo` into a file is replaced too.
- `four.sh()` and `four.run()` start in the module folder, so `src/pack.zip` also works in that first shell. A script you start from it does not inherit that, so pass `$MODDIR` (or `/module/...`) as an argument or environment variable.
- The folder name `mXXXX` is new every time a module is added, and the old folder is deleted. Never hard-code it, and stop anything running from the module folder before you re-add the module.

> [!NOTE]
> `/sdcard/...` shell paths and file-command paths behave the same, so you can mix them freely.

**Background processes.** `four.sh()` waits until the command's output closes, so a plain `cmd &` that keeps the output open makes the call hang, and the shell session may be closed when the call returns. Since 1.1 use `four.spawn()` (or the 4script command `spawn`): it starts the command fully detached (`setsid nohup`, no input, no output) and returns its pid at once.

```js
four.spawn('sh /module/src/worker.sh start').then(function (pid) { /* pid as string */ });
```

On 1.0, detach it yourself:

```sh
setsid nohup sh "$MODDIR/src/worker.sh" </dev/null >/dev/null 2>&1 &
```

Keep a background process's state (pid, status) in a writable folder that is not inside the module folder, for example `/data/local/tmp/<name>`, because adding the module again deletes the folder.

## Security model

- **File commands** can reach `/storage`, `/sdcard` and `/module`, nothing else.
- **Shell commands are not limited.** `four.sh()`, `four.run()`, the `shell` module type and the Shell tab run as the Shizuku user (`shell`, or `root` if Shizuku runs as root), with no path restrictions.
- **Network access.** Module pages can use the internet, including unencrypted `http`. A module can therefore read files and send them to any server.
- **No external pages.** Web pages from other hosts can't be opened in the app, neither as the main page nor in a frame (so embeds such as YouTube won't load). Remote JavaScript that a module includes does run with the same access as the module.
- **Safe extraction.** Zips with `..` path entries are rejected, both when adding a module and in `extractzip`.
- **Permissions.** `INTERNET` for module requests, the Shizuku API permission, `FOREGROUND_SERVICE` and `WAKE_LOCK` to keep the shell alive in the background, and `INSTALL_SHORTCUT` for `web-app` shortcuts on older Android versions.

> [!CAUTION]
> Modules can change files on your device and can go online. Only run modules from authors you trust, and use them at your own risk. Pratama Next is only the bridge. The content of a module is the responsibility of whoever made it.

## Troubleshooting

<details>
<summary><b>The chip shows "Rish off"</b></summary>

Shizuku isn't running, or Pratama Next hasn't been allowed in Shizuku. Start Shizuku, grant the permission, then tap the chip (or just return to the app) to check again. Long-press the chip to open Shizuku.

</details>

<details>
<summary><b>"Shizuku belum ready" when tapping Run</b></summary>

Modules only run while the chip shows `Rish ready`. Fix Shizuku first, then try again.

</details>

<details>
<summary><b>"config.sh tidak ada di zip" when adding a module</b></summary>

The zip needs `config.sh` at its root, or inside exactly one top-level folder.

</details>

<details>
<summary><b>"type di config.sh harus web-shell / shell / web-app"</b></summary>

`config.sh` has no `type`, or an unknown one. Use one of the three types.

</details>

<details>
<summary><b>"html di config.sh tidak ketemu"</b></summary>

The `html` path points to a file that isn't in the zip. Check the spelling. The app also looks under `src/` and `web/`.

</details>

<details>
<summary><b>"Module ini butuh Pratama Next versi lebih baru"</b></summary>

The module's `minver` is higher than your app version. Install the latest APK from the download button above.

</details>

<details>
<summary><b>"sudah ada (pakai timpa)"</b></summary>

The target already exists. Add `timpa` at the end of the line.

</details>

<details>
<summary><b>"teks tidak ketemu"</b></summary>

`edit` couldn't find the text to replace. Check the exact spelling, spaces and line breaks.

</details>

<details>
<summary><b>"path harus diawali /storage, /sdcard atau /module"</b></summary>

Every path in a file command must start with one of those three. Other absolute paths aren't accepted, but `four.sh()` can reach them.

</details>

<details>
<summary><b>"No such file" for /module/... inside four.sh()</b></summary>

You are on version 1.0, where `/module` only exists for file commands. Update to 1.1, or use `$MODDIR` in shell commands, for example `four.sh('ls "$MODDIR/src"')`. See [Paths in shell commands](#paths-in-shell-commands).

</details>

<details>
<summary><b>A background process stops, or "four.sh" never returns</b></summary>

The process kept the shell's output open, or died with the session. Start it with `four.spawn()` (1.1+), or on 1.0 with `setsid nohup ... </dev/null >/dev/null 2>&1 &`. See [Paths in shell commands](#paths-in-shell-commands).

</details>

<details>
<summary><b>The app shows a crash report on launch</b></summary>

If the previous run crashed, the next launch shows the stack trace first. Tap **Copy** to share it, or **Lanjutkan** to open the app normally. A report left over from an older APK is dropped automatically after an update.

</details>

## Repository contents

```
.
├── release/               ready-to-install APK
└── img/                   icon and screenshots used in this README
```

## App info

| | |
| --- | --- |
| Package | `com.fourcrul.pratama.next` |
| Version | 1.0 |
| Min SDK | 21 (Shizuku itself needs Android 6.0+) |
| Target SDK | 29 |

<br>

<div align="center">

<a href="https://youtube.com/@fourcrul"><img src="https://img.shields.io/badge/SUBSCRIBE-YOUTUBE-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Subscribe on YouTube @fourcrul"></a>

**Made By Fourcrul**

</div>
