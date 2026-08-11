<h1 align="center">InCracker</h1>

<p align="center">
  <strong>A password and hash recovery tool for Windows that never guesses on your behalf.</strong>
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-0.0.1-c1443f">
  <img alt="platform" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4">
  <img alt="dependencies" src="https://img.shields.io/badge/dependencies-none-brightgreen">
  <img alt="gpu" src="https://img.shields.io/badge/GPU-optional-4D0000">
  <img alt="offline" src="https://img.shields.io/badge/works-offline-555">
</p>

---

## What it is

InCracker recovers passwords from encrypted files and cracks password hashes. It
does both halves of that job in one place: open a locked archive or document and
try passwords against it directly, or paste a hash and work on that instead. One
button carries a file from one tab to the other, and on to the GPU when you want
the extra speed.

It is deliberately careful about what it tells you. Some hashes look identical
whatever produced them, so instead of picking one for you and reporting a result
that may be based on the wrong assumption, InCracker asks which one it is and
remembers your answer for that hash only. When it says a password is correct, it
has verified it rather than assumed it.

Everything is in the installer. There is no runtime to set up, no libraries to
add and nothing to configure before the first run.

InCracker was split out of [InCyter](https://github.com/FadyAzzi/InCyter) so that
tool could stay focused on defensive investigation, and so this one could be
installed on its own.

---

## Authorised use only

Recovering a password is lawful in some circumstances and a criminal offence in
others, and the difference is authorisation.

Use InCracker **only** on files, archives, documents, hashes, systems and accounts
that you own, or that you have explicit, current permission from the owner to
test. Being able to recover a password does not entitle you to it. Unauthorised
access to a computer system or to data is a criminal offence in most
jurisdictions.

Typical legitimate uses: recovering your own forgotten archive or document
passwords, authorised penetration testing and red-team engagements,
password-strength assessment on systems you administer, security research,
education, and CTF competitions.

You are responsible for establishing that you have the right to test anything you
load into it. InCracker shows these terms on first run and will not start until
they are accepted.

---

## Download

Grab the latest **`InCrackerInstaller.exe`** from the
[Releases page](https://github.com/FadyAzzi/InCracker/releases) or
[Direct Link](https://github.com/FadyAzzi/InCracker/releases/latest/download/InCrackerInstaller.exe).

Run it and follow the wizard.

**Requirements:** Windows 10 or 11, 64-bit. Nothing else.

There is no Python to install, no libraries, no cracking engine to set up. The
installer carries everything InCracker needs and it works with no internet
connection. Hashcat is optional and only matters if you want GPU speed; InCracker
can fetch and unpack it for you in one click.

---

## Features

### Password Cracker

Drop a file on the window, or browse for it. InCracker works out what it is,
confirms it is actually encrypted, and tells you what it found.

**Supported files**

| Type | Extensions |
| --- | --- |
| Archives | `.zip`, `.7z` |
| Word | `.docx`, `.docm`, `.doc` |
| Excel | `.xlsx`, `.xlsm`, `.xls` |
| PowerPoint | `.pptx`, `.pptm`, `.ppt` |
| PDF | `.pdf` — RC4-40, RC4-128, AES-128, AES-256 |

**Three ways to attack**

- **Offline Mode** — 1,374 common passwords built in, no wordlist needed. Covers
  keyboard patterns, seasons and years, corporate defaults, leet-speak
  substitutions and the usual suspects.
- **Use Wordlist** — load any `.txt`, or browse the online wordlist repository
  without leaving the app. Downloaded lists are cached, counted, and one click
  reloads the last one you used. Multi-part `rockyou` files are stitched back
  into a single list automatically.
- **Mask Attack** — build the password shape position by position. Each slot can
  be digits, uppercase, lowercase, space, specials, anything, or a fixed
  character you already know. The combination count updates as you build it, so
  you see the size of the job before you commit to it.

**Also**

- **Quick test** — try one specific password without starting a full run
- Live progress with rate, elapsed time and estimated time remaining
- Cancel at any point
- Found passwords are shown in a card you can copy from with one click

### Hash Cracker

Paste a hash. InCracker identifies it, and where more than one algorithm produces
that exact shape, it asks you which one it is instead of choosing for you.

**Algorithms:** MD5, SHA-1, SHA-224, SHA-256, SHA-384, SHA-512, SHA3-256, NTLM,
bcrypt.

**Recognised on sight:** bcrypt (`$2a$`, `$2b$`, `$2y$`), MD5 Crypt (`$1$`),
SHA-256 Crypt (`$5$`, `$y$`), SHA-512 Crypt (`$6$`), NTLM (`$NT$`), plus the
Hashcat formats for PDF (`$pdf$`), Office (`$office$`), 7-Zip (`$7z$`) and ZIP
(`$zip2$`).

**Modes:** Quick Local against the built-in list, Quick Online which copies the
hash ready to paste into a lookup site, Use Wordlist, and Mask Attack.

**Options:** salt with prepend or append placement, and UTF-8, UTF-16 LE or
Latin-1 encoding for the candidate passwords.

### Handing work to the GPU

For the big jobs, **Export Hash** turns a file into a Hashcat hash so a GPU can
take over.

| Format | Hashcat mode |
| --- | --- |
| 7-Zip | `11600` |
| Office 2013+ | `9600` |
| Office 2010 | `9500` |
| Office 2007 | `9400` |
| PDF AES-256 | `10700` |
| PDF AES/RC4-128 | `10500` |
| PDF RC4-40 | `10400` |

You get the hash, the exact command to run, a Copy button and a Save to File
button. **Crack in Hash Cracker** carries it straight into the other tab, and
**Import from Password Cracker** does the same in reverse.

Do not have Hashcat? **Get Hashcat** downloads and unpacks it into InCracker's own
data folder. Nothing to configure, nothing to add to `PATH`.

### Everything else

- **Encrypted activity log** — records what was run against what, never the
  contents of your files. Sealed with a key only your Windows account can unseal,
  keeps 30 days, readable from Settings.
- **Update checker** — verifies the installer against the SHA-256 digest GitHub
  published before it runs anything. No digest, no install.
- **Desktop shortcut** management
- Dark maroon interface throughout, including the title bars

---

## Privacy

InCracker runs entirely on your machine. The files you test, the hashes you paste
and any password it recovers stay local.

It reaches the network only when you ask it to: browsing or downloading from the
wordlist repository, downloading Hashcat, checking for updates, or using Quick
Online — which copies your hash to the clipboard for you to paste somewhere
yourself, and never uploads it for you.

Be aware that submitting a hash to a third-party lookup site tells that site you
hold it. Never paste a hash from a live production system into a public database.

There is no telemetry. Settings, wordlists and the activity log live in
`%LOCALAPPDATA%\InCracker`.

---

## Built with

[py7zr](https://github.com/miurahr/py7zr) for 7-Zip,
[pypdf](https://github.com/py-pdf/pypdf) for PDF,
[msoffcrypto-tool](https://github.com/nolze/msoffcrypto-tool) and
[olefile](https://github.com/decalage2/olefile) for Office,
[bcrypt](https://github.com/pyca/bcrypt) and
[cryptography](https://github.com/pyca/cryptography) for hashing and log
encryption, [PyCryptodome](https://github.com/Legrandin/pycryptodome),
[Requests](https://github.com/psf/requests), and Tkinter for the interface.
GPU cracking is handled by [Hashcat](https://hashcat.net/hashcat/), which is
optional and separately licensed. Packaged with
[Inno Setup](https://jrsoftware.org/isinfo.php).

---

## Author

**Fady Azzi**

Copyright © 2026 Fady Azzi. All rights reserved.

---

NOTE:
==
Some Anti-Viruses or EDRs might block the download of the exe file due to the packaging and not having an Signed Authority certificate. You can Download the zip file as a workaround.

Please download the latest exe or zip version from the right side section "Releases", or use below direct links.

Direct link to the exe is:
https://github.com/FadyAzzi/InCracker/releases/latest/download/InCrackerInstaller.exe

Direct link to the zip is:
https://github.com/FadyAzzi/InCracker/releases/latest/download/InCrackerInstaller.zip
