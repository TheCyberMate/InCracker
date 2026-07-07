InCracker is a standalone password and hash recovery tool,
split out of InCyter's former Password Cracker and Hash Cracker features
into their own dedicated app (separate install, data folder, and
versioning from InCyter).

Password Cracker
- Dictionary and mask-based password attacks
- Offline wordlist support, online wordlist repository browser with local cache
- Encrypted ZIP/7z detection and cracking

Hash Cracker
- Hashcat integration (auto-download and manage hashcat installs)
- Common hash type identification and cracking

UI fixes (2026-07-07)
- Window title bar now uses the dark maroon theme instead of the default
  white Windows title bar
- Scrollbars re-themed to match the dark maroon palette instead of the
  default white/light native Windows scrollbar
- Fixed leftover "InCyter Repo" button label (wordlist repo browser) that
  should have read "InCracker Repo" after the split from InCyter

Settings, Logging, and About (2026-07-07)
- Added a Settings tab with General, Security & Logs, and About sections
- General: desktop shortcut status check on startup, plus a manual
  "Create Desktop Shortcut Now" button
- Security & Logs: activity log encryption status, and a log viewer
  (Refresh / Copy All) showing the decrypted .crkr activity log
- About: app description, creator credit, version, "Check for Updates"
  and "What's New" (fetches release notes from GitHub), plus Support
  (contact email) and Donate (PayPal) sub-tabs
- Update checker runs once on startup and checks
  github.com/TheCyberMate/InCracker for new releases; installs are
  verified against GitHub's published SHA-256 digest before running
