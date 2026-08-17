# Gangzta Client

A Minecraft 1.8.9 client written from scratch in C++ — no Java, no Forge, no mod loader.
Native renderer, native networking, native everything. Windows x64.

---

## Download

**Not yet.** The first release is still being built. This page is where it will land.

When it ships, the whole install is one file:

1. Download `GangztaInstaller.exe`
2. Run it

It fetches the launcher and the client, unpacks them to
`%LOCALAPPDATA%\Gangzta`, and puts a shortcut on your desktop. Re-running it
updates in place.

Game assets (textures, sounds — about 1.2 GB) are downloaded by the launcher
straight from Mojang on first run, not bundled here.

## What's in a release

| File | What it is |
| --- | --- |
| `GangztaInstaller.exe` | The bootstrap. Downloads and installs everything else. |
| `Gangzta-<version>-win64.zip` | The full payload: client, launcher, assets. |
| `manifest.json` | Version and SHA-256 of every file in the zip. |

## Requirements

- Windows 10 or 11, 64-bit
- A GPU that does Direct3D 11 (there is a software renderer as a fallback)
- A Microsoft account that owns Minecraft

## Notes

This repository holds release binaries only. The source is private.

Not affiliated with, endorsed by, or associated with Mojang Studios or Microsoft.
Minecraft is a trademark of Mojang Studios.
