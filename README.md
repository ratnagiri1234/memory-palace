# Memory Palace

A tiny, private, text-mode memory palace trainer. Walk through a retro ASCII world of 64 rooms, write short notes on its numbered walls and lettered objects, and practise recalling them. It is the method of loci in one small HTML file.

- **One small page, no install.** Open it in any modern browser on Windows, Mac, Linux, Android or iPhone.
- **No accounts.** The page needs internet only to open; after that the app itself makes no network requests.
- **No ads, no tracking, no analytics, no in-app purchases.**
- **Secret notes are encrypted on your device** with a 12-word passphrase.

## Quick start

- **Use it now, nothing to install:** https://ratnagiri1234.github.io/memory-palace/
- **Source code:** https://github.com/ratnagiri1234/memory-palace
- **Community and help:** https://t.me/+cPjhlZaztLM3YjJl

Your palace is saved inside your own browser. Use **Backup** (key B) now and then to keep a copy of your notes.

## What it is (and isn't)

This is a memory-training tool. Store **hints** that help you remember things (for example "first pet + the year I moved"), not the real passwords or secrets themselves. The encryption exists so that sensitive hints are not readable by anyone who gets a copy of your browser data.

It is **not** a password manager.

## How to play

| Key | Action |
|---|---|
| Arrow keys / WASD | Walk (on a phone, use the on-screen pad) |
| E | Write on the wall or object you are facing |
| M | Map of all 64 rooms (columns A-H, rows 1-8) |
| Q | Recall drill: it gives you an address and asks what you wrote there |
| V | Vault (unlock or lock secret notes) |
| B | Backup (copy or restore your palace as text) |
| Esc | Close a panel |

- Walls are numbered 1-56, clockwise from the top-left corner of each room. Objects have letters.
- Every spot has an **address**, such as `C5-23` (room C5, wall 23) or `C5-K` (room C5, object K). Write addresses down: they are how you find a memory again.
- Each note holds up to 280 characters and can be coloured. You are the purple `@`.

## Secret notes and the vault

1. Press **V**, then **Generate 12 words**. **Write the 12 words down.** They are not stored anywhere and cannot be recovered.
2. Press **Unlock** to create the vault.
3. Close the panel, walk up to a wall or object, press **E**, and tick **Secret** (it is pre-ticked while the vault is unlocked). Save.
4. Secret notes can only be read while the vault is unlocked. Reloading the page or pressing **Lock** locks it again.

There is a single vault for the whole palace. There is no password reset: if you lose the 12 words, secret notes are gone.

## Backup and restore

Nothing is saved to a file automatically. Your palace lives in your browser's saved data for this page. Clearing site data, switching browsers or moving the file can make it look empty.

- **Back up:** press **B**, then **Show backup**, copy the text and save it somewhere private (for example a text file).
- **Restore:** press **B**, paste the text, then **Import (replaces all)**.

Normal notes appear as readable text in the backup. Only secret notes are encrypted. The 12 words are never in the backup.

## Security model

- Secret notes use **AES-256-GCM** with a random 256-bit master key.
- The master key is wrapped with a key derived from your passphrase using **PBKDF2-SHA-256 (600,000 iterations)** through the browser's built-in Web Crypto API. There is no custom cryptography.
- The generated passphrase is 12 random words from a 2048-word list, about 132 bits of entropy. Passphrases you type yourself are only roughly estimated and are usually much weaker.
- Symmetric encryption of this kind is considered resistant to known quantum attacks (Grover's algorithm roughly halves the effective key length). No cipher can be proven secure, so this is a statement about current knowledge, not a guarantee.
- A strict Content Security Policy stops the page from making network requests.
- When you use the hosted page, GitHub serves the file to you like any web page; the app itself sends nothing. A hosted page can be changed by whoever controls the repository, so if you store sensitive hints, you can save a copy of `index.html` from the repository and check its hash.

**What it cannot protect against:** malware or keyloggers on your device, malicious browser extensions, someone using your unlocked device, and a tampered copy of the app. Only run copies whose hash matches the release.

## Verify the file

Save `index.html` from the repository, then check it:

```
sha256sum index.html          # Linux
shasum -a 256 index.html      # Mac
Get-FileHash index.html       # Windows PowerShell
```

SHA-256 of `index.html` v1.5:

```
8a3ccc2f4fdee161abf9163521bcc0e7350eb3809b92ed9b27a568fa80c4ca96
```

(Update this line with every version.)

## Platform notes

- **Windows, Mac, Linux:** open the page in Chrome, Edge, Firefox or Safari.
- **Android:** open the hosted page in Chrome.
- **iPhone / iPad:** open the hosted page in Safari or Chrome. Safari may clear saved site data for pages you do not visit for a while, so keep a backup. Adding the page to your Home Screen can help.
- Saved data is stored separately in each browser on each device. Use Backup to move your palace between devices.

## About

Designed and directed by Ameya, built with the help of Claude (Anthropic). The code has not had an independent security audit. Reviews and bug reports are welcome.

## Support

This app is free and has no ads. If you would like to support it, ask in the Telegram group and I will share a way to do that.

## License

Code: **GPL-3.0-or-later**. See `LICENSE`.

Word list: a 2048-word subset of the [EFF Long Wordlist](https://www.eff.org/dice), licensed **CC BY 3.0 US**.

Copyright (c) 2026 Ameya.

## Contributing

Bug reports and ideas are welcome as GitHub issues or in the Telegram group. Please do not paste real passphrases or notes anywhere public.
