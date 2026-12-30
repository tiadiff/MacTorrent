# MacTorrent: a native BitTorrent client for macOS in SwiftUI

[![Latest release](https://img.shields.io/github/v/release/tiadiff/MacTorrent)](https://github.com/tiadiff/MacTorrent/releases/latest)
[![Build](https://github.com/tiadiff/MacTorrent/actions/workflows/build.yml/badge.svg)](https://github.com/tiadiff/MacTorrent/actions/workflows/build.yml)
![macOS 15 or later](https://img.shields.io/badge/macOS-15%2B-000000)
![SwiftUI](https://img.shields.io/badge/Swift-SwiftUI-F05138)
[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A minimal torrent app for the Mac. One small window written in SwiftUI shows your downloads, and [Transmission](https://transmissionbt.com) does the work behind it.

<img src="docs/images/mactorrent-swiftui-bittorrent-client.png" width="507" alt="MacTorrent, a BitTorrent client for macOS: a torrent being downloaded, with its speed, its peers and its progress">

**[Download](https://github.com/tiadiff/MacTorrent/releases/latest)** · [Requirements](#requirements) · [Good to know](#good-to-know) · [Build from source](#build-from-source)

## Features

- **Drag and drop.** Drop `.torrent` files on the window, or open them with **+**.
- **Live figures** for every torrent and for all of them together: speed, peers, progress.
- **The essential controls:** pause, resume and remove, with or without the downloaded files. Also for all torrents at once.
- **Search** in the list.
- **Light and dark mode,** like the rest of macOS.
- **A proven engine.** `transmission-daemon` handles DHT, peer exchange, encryption and port forwarding.

## Requirements

- macOS 15 Sequoia or later.
- The Transmission engine and its libraries, from [Homebrew](https://brew.sh):

  ```sh
  brew install transmission-cli
  ```

On a Mac with Intel, Homebrew no longer has a ready Transmission and compiles it, which can take more than half an hour.

## Install

1. From the [latest release](https://github.com/tiadiff/MacTorrent/releases/latest) download `MacTorrent-Apple-Silicon.app.zip` for a Mac with an M1 or later, or `MacTorrent.app.zip` for one with Intel, and extract it.
2. Move `MacTorrent.app` to *Applications* and open it.
3. macOS blocks it the first time, because it is not signed by an identified developer. Allow it in *System Settings > Privacy & Security*, with *Open Anyway*.

To see it at work, *Add Big Buck Bunny (Test)* in the menu with the three dots downloads a free film.

## Good to know

- **macOS asks for an administrator password when the app starts.** Transmission is started with administrator rights.
- **Transmission keeps running after you close the window.** The next start uses it again. To stop it, type `sudo pkill transmission-daemon` in the Terminal.
- Files go to your *Downloads* folder. Torrent files that you save there are added automatically.
- If the window says *Failed*, look at `/tmp/transmission-daemon.log`. A line with *Library not loaded* means that the libraries of Homebrew are missing or have another version: in that case, build the app from source.
- The app controls Transmission through its local address, `127.0.0.1:9091`. If another copy of Transmission is already running there, MacTorrent uses that one.

## Build from source

You need Xcode 16 or later and Homebrew.

```sh
brew install transmission-cli
git clone https://github.com/tiadiff/MacTorrent.git
cd MacTorrent
./build_app.sh
```

The script compiles the app, adds the `transmission-daemon` of your Homebrew, creates the icon and signs the result for your Mac. `MacTorrent.app` is in the same folder. GitHub does the same at every change, and opens the app with a torrent.

| Folder | Contents |
| :--- | :--- |
| `Sources/MacTorrent` | The app: window, control of the daemon, calls to its RPC interface |
| `Sources/SwiftTorrentLocal` | A BitTorrent engine in pure Swift by [Chad Paulson](https://github.com/warppipe/swift-torrent), with some changes. It is not part of the app yet |

## Contributing

Pull requests are welcome. The most useful one would start Transmission without administrator rights and stop it with the app.

## License

MacTorrent is released under the [MIT license](LICENSE). Two parts come from other projects and keep their own license:

- `transmission-daemon`, inside the apps of the release, is distributed under the [GNU GPL](https://github.com/transmission/transmission/blob/main/COPYING), version 2 or 3. Its source code is in the Transmission repository: [4.1.5](https://github.com/transmission/transmission/tree/4.1.5) for Apple Silicon and [4.1.0](https://github.com/transmission/transmission/tree/4.1.0) for Intel.
- `Sources/SwiftTorrentLocal` is a copy, with some changes, of [SwiftTorrent](https://github.com/warppipe/swift-torrent) by Chad Paulson, under the [MIT license](Sources/SwiftTorrentLocal/LICENSE).

MacTorrent is an independent project, not affiliated with Transmission. Use it to download and share what you have the right to.
