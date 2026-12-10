<div align="center">

# ComfyBox

**English** · [日本語](README.ja.md)

**Send files directly between browsers, in a single HTML file.**

Share a 6-character box code, approve the connection, approve each file,
and the data travels peer to peer over WebRTC. No account and no upload
server holding your files.

[![Version](https://img.shields.io/badge/version-v1.0-blue)](https://github.com/TheComfyProject/ComfyBox/releases/tag/v1.0)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/ComfyBox/)

### **[TRY IT ONLINE](https://thecomfyproject.github.io/ComfyBox/) · [DOWNLOAD THE RELEASE](https://github.com/TheComfyProject/ComfyBox/releases/latest)**

![ComfyBox](docs/screenshots/comfybox.png)

</div>

## Highlights

- **Single file**: the whole app is one self-contained HTML file (about 154 KB) with no CDN dependencies; fonts and icons are built in, and PeerJS is inlined
- **Approval first**: knowing your code only lets someone ask to connect. Nothing is received until you accept the connection, and then accept each individual file
- **Direct transfer**: files are split into 160 KB chunks and sent browser to browser over an encrypted WebRTC data channel, with progress, speed, and a live throughput graph
- **Received files vault**: received files are saved in the browser's IndexedDB storage, so they are still downloadable after a reload, with per-file delete and clear-all
- **Guard rails**: 2 GB maximum per file, limits on simultaneous peers and transfers, strict packet validation, and sanitized file names
- **Invite links**: copy a link with your code in it; opening it only fills in the code, it never connects automatically

## Getting Started

### Option 1: Use it online

Open the [live demo](https://thecomfyproject.github.io/ComfyBox/) on both devices.

### Option 2: Download and run locally

Download `ComfyBox.html` from the [latest release](https://github.com/TheComfyProject/ComfyBox/releases/latest) and open it in a modern browser. The page itself works from a local file, but connecting to a peer still needs internet access for signaling (see below).

### Sending a file

1. One side shares its 6-character box code or invite link.
2. The other side enters the code and requests a connection.
3. The first side accepts the connection request.
4. Drop files onto the page. The receiving side accepts each file, and the transfer starts.
5. Received files land in the vault, ready to download.

Both sides must keep the page open until the transfer finishes.

## How It Works and Privacy

File data goes directly between the two browsers and is not uploaded to or stored on a server. Two pieces of outside infrastructure are still involved in setting up the connection:

- The **public PeerJS signaling server** (`0.peerjs.com`) introduces the two browsers to each other. It sees connection metadata such as box codes and IP addresses, not file contents.
- **Google STUN servers** help each browser discover how it appears on the network.

As with any peer-to-peer connection, the other peer can see your IP address. There is no TURN relay, so connections can fail on strict networks, some corporate or school networks, and some mobile carriers.

Received files are stored only in your browser's IndexedDB storage on your device. Anyone with access to that browser profile can download them, and clearing site data deletes them. If saving fails, for example because the vault cap or the browser quota is reached, ComfyBox says so and keeps the file for the current session only.

## Updates

On startup, the app checks `version.json` in this repository. If a newer version is available, a notice appears with a link to the release. When offline or the check fails, it shows that updates could not be checked. Apart from PeerJS signaling and STUN, that version file is the only external request the app makes, and no user data is sent with it.

## Known Limitations

- Maximum 2 GB per file; at most 3 incoming and 4 outgoing transfers at once, and 8 peers
- The saved vault is capped at 4 GB and 200 files, and the browser's own storage quota may be lower
- Incoming chunks are held in memory until a file completes, so very large files need enough free RAM on the receiving device
- No TURN relay, so some networks cannot connect at all; there is no fallback upload server
- Both sides must be online with the page open at the same time; there is no offline delivery or resume after an interruption
- A box code is a way to ask, not a password: anyone who has it can send you a connection request, which is why approval is required. Codes are generated with cryptographic randomness and change on every reload
- Downloading a received file is still your responsibility: only accept files from people you trust, and be careful with executables

## Third-Party Software

PeerJS 1.5.4 (MIT License, Copyright (c) the PeerJS authors) is inlined into `ComfyBox.html`.

## License

MIT: see [LICENSE](LICENSE).
