# OverTheWire — Bandit

> **Wargame:** [overthewire.org/wargames/bandit](https://overthewire.org/wargames/bandit/)  
> **Host:** `bandit.labs.overthewire.org` (Port `2220`)

Solutions and session logs for **Bandit**, focused on Linux CLI fundamentals, data extraction, and basic network/TLS interaction.

---

## Level Index

| Level | Technique / Command Used | Writeup |
| :---: | :--- | :--- |
| **0** | Read `readme` in home directory (`cat`) | [bandit0-6.md](./bandit0-6.md#bandit-0) |
| **1** | Read dashed filename (`cat ./-`) | [bandit0-6.md](./bandit0-6.md#bandit-1) |
| **2** | Quote spaces in filename (`cat "./--spaces in this filename--"`) | [bandit0-6.md](./bandit0-6.md#bandit-2) |
| **3** | List hidden files (`ls -a`, `cat ./...Hiding-From-You`) | [bandit0-6.md](./bandit0-6.md#bandit-3) |
| **4** | Identify human-readable file with `file ./-file0*` | [bandit0-6.md](./bandit0-6.md#bandit-4) |
| **5** | Locate 1033-byte file across directories (`find . -size 1033c`) | [bandit0-6.md](./bandit0-6.md#bandit-5) |
| **6** | Search filesystem by owner/group/size (`find / -user bandit7 -group bandit6 -size 33c 2>/dev/null`) | [bandit0-6.md](./bandit0-6.md#bandit-6) |
| **7** | Filter line next to keyword (`grep millionth data.txt`) | [bandit7-12.md](./bandit7-12.md#bandit-7) |
| **8** | Find unique line (`sort \| uniq -c`) | [bandit7-12.md](./bandit7-12.md#bandit-8) |
| **9** | Extract ASCII strings preceded by `===` (`strings`) | [bandit7-12.md](./bandit7-12.md#bandit-9) |
| **10** | Decode Base64 (`base64 -d`) | [bandit7-12.md](./bandit7-12.md#bandit-10) |
| **11** | Decode ROT13 (`tr 'A-Za-z' 'N-ZA-Mn-za-m'`) | [bandit7-12.md](./bandit7-12.md#bandit-11) |
| **12** | Reverse hexdump (`xxd -r`) + unwrap nested `gzip`, `bzip2`, and `tar` archives | [bandit7-12.md](./bandit7-12.md#bandit-12) |
| **13** | Save `sshkey.private` locally with `chmod 600` to log into `bandit14` | [bandit13-18.md](./bandit13-18.md#bandit-13) |
| **14** | Submit current password to `nc localhost 30000` | [bandit13-18.md](./bandit13-18.md#bandit-14) |
| **15** | Submit current password over TLS (`ncat --ssl localhost 30001`) | [bandit13-18.md](./bandit13-18.md#bandit-15) |
| **16** | Scan ports `31000–32000` (`nmap -sV`), submit password via `openssl s_client` to retrieve `bandit17` SSH key | [bandit13-18.md](./bandit13-18.md#bandit-16) |

---

- Use [TEMPLATE.md](./TEMPLATE.md) when documenting Bandit 17+ levels.
