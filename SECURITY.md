# Security

**Found a security problem?** Email [security@fieldex.app](mailto:security@fieldex.app) instead of opening an issue, so
it can be fixed before it's public. Say what you found, which FielDex version and system, and how to see it happen.

**Which versions get fixes:** the [latest release](../../releases/latest) only. There's no automatic update, so please
check that you have it.

## How FielDex is built to be safe

- **It never goes online.** The Android app doesn't have Android's internet permission. On a PC or Mac, the page can't
  make network requests.
- **It only reads the game files you choose**, and never writes to them.
- **Scan only looks at the screen.** It doesn't read PokeMMO's memory, press buttons or change its files.
- **Downloads can be checked.** Each release lists the SHA-256 checksum of every file. Get FielDex only from
  [fieldex.app](https://fieldex.app) or this page.

The Windows, Mac and Linux files aren't code-signed, so your system may warn you the first time.
