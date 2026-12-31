<div align="center">

<img src="img/icon.jpg" width="120" alt="Pratama Next icon">

# Pratama Next

**A Shizuku shell and module runner for Android.**<br>
No root required. Check your device, run shell commands, run module zips, keep them working in the background and update in one tap.

<br>

<a href="https://github.com/4crul/PratamaNext/raw/refs/heads/main/release/pratama-next.apk"><img src="https://img.shields.io/badge/DOWNLOAD-APK-2ea44f?style=for-the-badge&logo=android&logoColor=white" alt="Download APK"></a>
&nbsp;
<a href="https://youtu.be/oV7QZfl_b6g?si=18xJjWzP_tWqQxm8"><img src="https://img.shields.io/badge/TUTORIAL-NYA-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Subscribe on YouTube @fourcrul"></a>

<br>

![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)
![Requires Shizuku](https://img.shields.io/badge/requires-Shizuku-6d4aff)
![Version](https://img.shields.io/badge/version-2.1-blue)
![Package](https://img.shields.io/badge/package-com.fourcrul.pratama.next-lightgrey)

[Overview](#overview) · [Installation](#installation) · [Usage](#usage) · [Architecture](#architecture) · [Writing modules](#writing-modules) · [API reference](#api-reference) · [Security](#security-model) · [Troubleshooting](#troubleshooting)

</div>

<br>

<table>
  <tr>
    <td width="25%" align="center"><img src="img/ss1.jpg" width="100%" alt="Start Up tab"></td>
    <td width="25%" align="center"><img src="img/ss2.jpg" width="100%" alt="Info tab"></td>
    <td width="25%" align="center"><img src="img/ss3.jpg" width="100%" alt="Shell tab"></td>
    <td width="25%" align="center"><img src="img/ss4.jpg" width="100%" alt="Module tab"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Start Up</b></sub></td>
    <td align="center"><sub><b>Info</b></sub></td>
    <td align="center"><sub><b>Shell</b></sub></td>
    <td align="center"><sub><b>Module</b></sub></td>
  </tr>
</table>

## Overview

Pratama Next has four tabs. **Start Up** connects Shizuku step by step. **Info** shows your device. **Shell** is a terminal that runs through Shizuku. **Module** runs zip packages made by script authors.

| | |
| --- | --- |
| **Shizuku-powered** | Commands run through `rish`, plus a small local Pratama server. Status shows in the header chip: `Rish Ready` or `Rish off`. |
| **Device info** | Chipset, process node, GPU, model, RAM, storage, Android version, API level, architecture and uptime. |
| **Shell tab** | Multi-line commands, file and folder picker, Clear and Stop buttons, a working directory that follows `cd`, and a log that survives reopening the screen. |
| **Modules** | A zip with a `config.sh`. Three types: `web-shell`, `shell` and `web-app`. |
| **Background** | A notification appears only while something needs to keep running: a command, an open module or an app update. |
| **Detached jobs** | `four.bg()` starts a job that keeps running after the app is closed. |
| **In-app update** | Tap **Update** to check, download and install the newest APK. |
| **Crash report** | After a crash, the next launch shows the stack trace with a copy button. |

## Installation

**Requirements**

- Android 7.0 (API 24) or newer
- [Shizuku](https://shizuku.rikka.app) installed and **running** (wireless debugging, ADB or root)

**Steps**

1. Download the APK from [`release/`](release) and install it.
2. Start Shizuku.
3. Open Pratama Next, go to **Start Up** and tap **Izinkan**, then allow it in Shizuku.
4. Tap **Aktifkan** on **Wake lock** to lower the chance of being killed in the background.
5. On Android 13+, allow notifications when asked.

## Usage

1. **Start Up:** open Shizuku, grant access and enable the wake lock. The header chip shows **`Rish Ready`** when connected. Tap the chip to check again, long-press it to open Shizuku.
2. **Info:** read your device details.
3. **Shell:** type a command and tap the send button. The keyboard's Enter adds a new line, so you can run several commands at once. The folder button picks a file or folder, the trash button clears the log, and Stop appears while a command is running.
4. **Module:** tap **Tambah module**, pick a zip, then tap **Run**. To remove one, tap **Hapus**, then `Yakin?` within 3 seconds.

### Updating the app

Tap the **i** button in the header, then **Update**. The app asks `4crul.vercel.app` for the latest version. If it is newer, the APK is downloaded from this repository and installed through Shizuku. The app may close during installation; open it again when it's done.

> [!WARNING]
> Deleting a module does not remove files it already placed on your device, and does not stop its `four.bg()` jobs. Uninstall and stop them first.

### Running in the background

| Situation | What happens |
| --- | --- |
| Command running, module open or update in progress | A notification is shown and the app holds a wake lock. |
| Nothing running | No notification. |
| Module closed with the close button | Its streaming commands are stopped. `four.bg()` jobs keep running. |
| Job started with `four.bg()` | Runs detached from the app, until it finishes, is stopped, or the phone reboots. |

On Android 15+, the system limits this kind of foreground service to about 6 hours per 24 hours while the app is in the background. Use `four.bg()` for long jobs. Some devices may still kill processes.

## Architecture

```mermaid
flowchart TD
    A[Module zip] --> B[App folder]
    B --> C[Module page]
    C --> D[four API]
    D --> E[Command executor]
    E --> F[Pratama server / Shizuku rish]
    F --> G[(Your device)]
```

1. **Add.** The zip is extracted to `Android/data/com.fourcrul.pratama.next/files/modules/mXXXX`. It needs `config.sh` at its root or inside one top-level folder. Zips with `..` paths or an unknown `type` are rejected.
2. **Run.** The page is served from a virtual host, `https://mXXXX.module.local`.
3. **Inject.** The built-in engine adds a global `four` object to every module page.
4. **Execute.** File commands check their paths, then run through the shell. Results return as JavaScript Promises.
5. **Shell.** The app starts `rish` and checks `id -u` (`2000` or `0` means ready). A watchdog checks the session every 5 seconds. A local server on `127.0.0.1`, protected by a private token, runs module commands as the Shizuku user.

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
| `shell` | Opens a terminal popup with **Install** and **Uninstall** buttons. They run `install.sh` and `uninstall.sh` from the module folder, and stream the output live. |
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

<script>
function go(n){
  var o=document.getElementById('o');
  o.textContent='Running '+n+'...';
  var job=n=='install'
    ? four.extractzip('/module/src/pack.zip','/sdcard/Download/demo','timpa')
    : four.delete('/sdcard/Download/demo');
  job.then(
    function(){o.textContent=n+' done';four.toast(n+' done')},
    function(e){o.textContent='Failed: '+e.message}
  )
}
document.getElementById('p').onclick=function(){go('install')};
document.getElementById('c').onclick=function(){go('remove')};
</script></body></html>
```

When INSTALL is pressed, `four.extractzip()` unpacks the zip bundled in the module into `/sdcard/Download/demo`, overwriting old files. REMOVE deletes that folder.

> **Tip:** build the zip so its folder structure matches the folder you want to write into.

</details>

## API reference

Every module page has a global `four` object. All file commands return a Promise.

```js
four.copy('/module/src/a.png', '/sdcard/Download/', 'timpa')
  .then(function () { four.toast('Done'); });
```

Add `timpa` (or `overwrite`) as the last argument to replace existing files.

### Commands

Every `PATH`, `SRC` and `DST` must start with `/storage`, `/sdcard` or `/module`.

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

Result types: `list` and `search` return an array, `info` and `getdir` return an object, `exists` returns a boolean, and the rest return a string.

Commands that read or write text (`cat`, `edit`, `addfile`) are limited to 4 MB.

### JavaScript API

```js
four.sh('ls /sdcard')                 // Promise({ out, code })
four.run('ping -c 4 1.1.1.1', function (t) {})  // live output -> Promise(exitCode)
four.kill()                           // stop this page's streaming commands

four.bg('job1', 'sh ./worker.sh')     // detached background job
four.bgrunning('job1')                // Promise(true / false)
four.bgstop('job1')                   // stop the job

four.dex('com.example.Main', 'arg')   // run a class from src/*.dex via app_process

four.toast('Hello')
four.close()
four.http(url, options)               // Promise({ status, headers, body })
four.storage                          // "/storage"
four.module                           // "/module" (file commands only)
four.version                          // "1.0"
four.api                              // 1
```

### Background jobs

`four.bg(name, command)` copies the module to `/data/local/tmp/pnext/<name>` and runs the command from that copy, with `MODDIR` pointing to it. Output goes to `out.log`. Names may use letters, numbers, `_` and `-`. Starting a name again restarts it.

To stop every job from the Shell tab:

```sh
sh /data/local/tmp/pnext/stop.sh
```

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

`/module` is an alias that only the **file commands** understand (`four.copy`, `four.cat`, `extractzip` and the rest). It is not a real folder, so `four.sh('ls /module')` fails. Shell commands (`four.sh()`, `four.run()`, the `shell` module type and the Shell tab) see real paths instead.

| | File commands (`four.*`) | Shell (`four.sh`, `four.run`, `install.sh`) |
| --- | --- | --- |
| Module folder | `/module/...` | `$MODDIR/...` |
| Internal storage | `/sdcard/...` or `/storage/...` | `/sdcard/...` or any real path |

`four.sh()` and `four.run()` start in the module folder and export `MODDIR` as its real path, which is `Android/data/com.fourcrul.pratama.next/files/modules/mXXXX`. Relative paths such as `src/pack.zip` work in that first shell, but not inside a script that you start from it, so pass `$MODDIR` to scripts as an argument or environment variable:

```js
four.sh('unzip -o "$MODDIR/src/pack.zip" -d /sdcard/Android/data/com.example.game/files/');
four.sh('PACK="$MODDIR/src" sh "$MODDIR/src/worker.sh" start');
```

> [!NOTE]
> The folder name `mXXXX` is new every time a module is added, and the old folder is deleted. Never hard-code it, and stop anything running from `$MODDIR` before you re-add a module.

For long-running work, use [`four.bg()`](#background-jobs).

## Security model

- **File commands** can reach `/storage`, `/sdcard` and `/module`, nothing else.
- **Shell commands are not limited.** `four.sh()`, `four.run()`, the `shell` module type and the Shell tab run as the Shizuku user (`shell`, or `root` if Shizuku runs as root), with no path restrictions.
- **Background jobs.** `four.bg()` jobs keep running after the app is closed or removed, until stopped or rebooted.
- **Network access.** Module pages can use the internet, including unencrypted `http`. A module can therefore read files and send them to any server.
- **No external pages.** Web pages from other hosts can't be opened in the app, neither as the main page nor in a frame (so embeds such as YouTube won't load). Remote JavaScript that a module includes does run with the same access as the module.
- **Safe extraction.** Zips with `..` path entries are rejected, both when adding a module and in `extractzip`.
- **Permissions.** `INTERNET` for module requests, the Shizuku API permission, foreground service, notification, wake lock and battery optimization permissions for background work, package visibility and network state, and `INSTALL_SHORTCUT` for `web-app` shortcuts.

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

`/module` only exists for file commands. In shell commands use `$MODDIR`, for example `four.sh('ls "$MODDIR/src"')`. See [Paths in shell commands](#paths-in-shell-commands).

</details>

<details>
<summary><b>A process stops in the background</b></summary>

Enable **Wake lock** in Start Up and allow notifications. For long jobs use `four.bg()` and check `/data/local/tmp/pnext/<name>/out.log`.

</details>

<details>
<summary><b>"Gagal update"</b></summary>

Check your internet connection and make sure the chip shows `Rish Ready`, then try again. You can also download the APK manually.

</details>

<details>
<summary><b>The app shows a crash report on launch</b></summary>

If the previous run crashed, the next launch shows the stack trace first. Tap **Copy** to share it, or **Lanjutkan** to open the app normally. A report left over from an older APK is dropped automatically after an update.

</details>

## Repository contents

```
.
├── release/               APK and VERSION file
└── img/                   icon and screenshots used in this README
```

## App info

| | |
| --- | --- |
| Package | `com.fourcrul.pratama.next` |
| Version | 2.1 |
| Min SDK | 24 (Android 7.0) |
| Target SDK | 37 |

<br>

<div align="center">

<a href="https://youtube.com/@fourcrul"><img src="https://img.shields.io/badge/SUBSCRIBE-YOUTUBE-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Subscribe on YouTube @fourcrul"></a>

**Made By Fourcrul**

</div>
