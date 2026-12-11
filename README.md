# OverTheWire Wargames

<p align="center">
  <img src="./assets/overthewire-banner.png" alt="OverTheWire Wargames" width="600" />
</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![OverTheWire](https://img.shields.io/badge/Platform-OverTheWire-22c55e.svg)](https://overthewire.org/wargames/)
![Bandit](https://img.shields.io/badge/Bandit-0%E2%80%9333%20Complete-4ade80.svg)
[![Website](https://img.shields.io/badge/Web%20Writeups-imagitech.online-0ea5e9.svg)](https://imagitech.online/writeups)

> **Disclaimer:** These walkthroughs and command logs are for educational reference only. Per [OverTheWire's rules](https://overthewire.org/rules/), use hints to learn the underlying Linux and networking concepts rather than skipping straight to passwords.

---

## About

Personal archive of **OverTheWire** wargame solutions, terminal session logs, and notes maintained by [**DDreamer01**](https://github.com/DDreamer01) (`†hε drεαmεr`).

- **Wargames Portal:** [overthewire.org/wargames](https://overthewire.org/wargames/)
- **Writeups Showcase:** [imagitech.online/writeups](https://imagitech.online/writeups)
- **GitHub Profile:** [github.com/DDreamer01](https://github.com/DDreamer01)

---

## Wargames Progress

| Wargame | Focus | Progress | Index |
| :--- | :--- | :--- | :--- |
| **[Bandit](https://overthewire.org/wargames/bandit/)** | Linux CLI, file inspection, compression chains, SSH keys, `nc`, `nmap`, `openssl`, cron, git | Levels 0–33 Solved (Complete) | [bandit/README.md](./bandit/README.md) |
| **[Leviathan](https://overthewire.org/wargames/leviathan/)** | Permissions, SUID binaries, basic binary analysis | Upcoming | — |
| **[Natas](https://overthewire.org/wargames/natas/)** | Server-side web security (HTTP, SQLi, auth, injection) | Upcoming | — |
| **[Krypton](https://overthewire.org/wargames/krypton/)** | Classical & modern cryptography | Upcoming | — |

---

## Bandit Writeups

| Levels | Core Techniques Covered | File |
| :---: | :--- | :--- |
| **Bandit 0–6** | Dashed/spaced/hidden files, `file`, `find` by size/user/group | [bandit0-6.md](./bandit/bandit0-6.md) |
| **Bandit 7–12** | `grep`, `sort \| uniq -c`, `strings`, `base64`, `tr` (ROT13), `xxd -r` + `gzip`/`bzip2`/`tar` | [bandit7-12.md](./bandit/bandit7-12.md) |
| **Bandit 13–18** | Private SSH keys (`-i`, `chmod 600`), `nc`, `ncat --ssl`, `nmap -sV`, `openssl s_client` | [bandit13-18.md](./bandit/bandit13-18.md) |
| **Bandit 19–24** | Setuid helpers (`bandit20-do`), `nc` listener + `suconnect`, cron jobs (`/etc/cron.d`, `/tmp` drops), brute-forcing a PIN with `awk` + `nc` | [bandit19-24.md](./bandit/bandit19-24.md) |
| **Bandit 25–30** | SSH key login (`bandit26.sshkey`), escaping `showtext`/`more` via vim `:shell`, git history (`git log`/`git show`, branches, tags) | [bandit25-30.md](./bandit/bandit25-30.md) |
| **Bandit 31–33** | Pushing to a git remote (`git add -f`, `git push`), escaping the uppercase shell (`$0`) | [bandit31-33.md](./bandit/bandit31-33.md) |

---

## Repository Structure

```text
overthewire/
├── assets/
│   └── overthewire-banner.png
└── bandit/
    ├── README.md
    ├── TEMPLATE.md
    ├── bandit0-6.md
    ├── bandit7-12.md
    ├── bandit13-18.md
    ├── bandit19-24.md
    ├── bandit25-30.md
    └── bandit31-33.md
```
