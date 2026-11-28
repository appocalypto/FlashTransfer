# ⚡ Flash Transfer

**Fast, simple SFTP client for your Mac.**

Flash Transfer is a free, native macOS app for working with files on your servers. Browse, transfer, and edit them in a clean two-pane window, with no accounts, no tracking, and no ads.

Support: questions or problems? Email appocalypto.apps@gmail.com.

The Privacy Policy can be found [here](https://github.com/appocalypto/FlashTransfer/blob/main/privacy-policy.md).

---

## Features

### Two panes, one glance
Your Mac's files on the left, your server's on the right. Sort, browse, and jump between folders with a double-click.

### Drag-and-drop transfers
Drag files between the panes to upload or download. A live transfer queue shows each file's progress, and downloads are only finalized once complete, so an interrupted transfer never looks finished.

### Edit files right on the server
Double-click a server file to edit it. The built-in editor saves automatically after you pause typing, or you can use your favorite text editor (like Sublime Text) and every save is uploaded instantly. Each save is written safely, so the server never holds a half-written file.

### Conflict protection
If someone else changes a file while you're editing it, Flash Transfer stops and asks: keep yours, use theirs, or save yours as a copy. Nobody's work gets silently overwritten.

### Everything in the right-click menu
Rename, duplicate, move, delete, create folders and text files, copy paths, and change permissions, on both your Mac and the server.

### Saved servers, secure passwords
Save your servers in Site Manager, reconnect to the last one in a click, and keep your passwords encrypted in the macOS Keychain.

### Server identity checks
Like Terminal, Flash Transfer remembers each server's fingerprint and warns you before sending your password if it ever changes.

### Private by design
Flash Transfer connects only to the servers you choose. Nothing you do is ever sent to us. It runs in Apple's App Sandbox and only opens the folders on your Mac that you allow.

---

## Requirements

- macOS [14 Sonoma] or later
- An SFTP server you can log in to with a username and password

## Built with

- [SwiftUI](https://developer.apple.com/xcode/swiftui/)
- [Citadel](https://github.com/orlandos-nl/Citadel) and Apple's [SwiftNIO](https://github.com/apple/swift-nio) for SSH and SFTP

Full open-source acknowledgements are available in the app under **Legal → Acknowledgements**.

## Terms of Use

Flash Transfer is free to use and provided "as is", without warranty. You're responsible for your own servers, files, and backups, and should only connect to servers you're authorized to access. Note that files deleted on a server are deleted permanently. The full [Terms of Use](#) are available on our website and in the app under **Legal → Terms of Use**.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/appocalypto/FlashTransfer/issues).

## License
©️ 2026 Appocalypto. All rights reserved.
