# Gangzta Client

A Minecraft 1.8.9 client written from scratch in C++ — no Java, no Forge, no mod loader.
Native renderer, native networking, native everything. Windows x64.

---

## Download

**[⬇ GangztaInstaller.exe](https://github.com/flo-1000/Gangzta/releases/latest/download/GangztaInstaller.exe)**

Run it. That's the whole install.

It fetches the client and launcher, verifies them against a published checksum, unpacks to
`%LOCALAPPDATA%\Gangzta`, and puts a shortcut on your desktop. Run it again later and it
updates in place.

The launcher downloads the Minecraft assets (textures and sounds, from Mojang) the first time
you play. Those are not bundled here.

## The launcher

| | |
| --- | --- |
| **Play** | Your account, and whether your files are ready |
| **Video** | GPU (Direct3D 11) or software renderer, resolution, fullscreen |
| **Performance** | Memory ceiling and process priority, applied to the game process directly |
| **Server** | Connect straight to a server on launch |
| **Assets** | Downloads and SHA-1 verifies the Mojang assets — resumable if interrupted |
| **Advanced** | Client path, extra arguments, live command line, multiple instances |

Accounts are shared with the client: the launcher reads and writes the same `accounts.txt`
the game does, so you sign in once. You can also import accounts from Lunar, Badlion, Feather
or the vanilla launcher.

Multiple instances are off by default. Turn them on in Advanced — each one needs its own
account. An account already playing on a server won't be taken from you; one sitting idle on a
menu is handed over automatically.

## Requirements

- Windows 10 or 11, 64-bit
- A Microsoft account that owns Minecraft
- Direct3D 11 for the GPU renderer (there's a software fallback)
- Microsoft Edge WebView2 Runtime — ships with Windows 11 and current Windows 10. If it's
  missing, the launcher says so and links you to it.

## Notes

Refresh tokens are stored in `accounts.txt` as plain text. Treat that file like a password.

This repository holds release binaries only. The source is private.

Not affiliated with, endorsed by, or associated with Mojang Studios or Microsoft.
Minecraft is a trademark of Mojang Studios.
