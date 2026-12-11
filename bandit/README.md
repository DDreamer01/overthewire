# OverTheWire — Bandit

> **Wargame:** [overthewire.org/wargames/bandit](https://overthewire.org/wargames/bandit/)  
> **Host:** `bandit.labs.overthewire.org` (Port `2220`)

Solutions and session logs for **Bandit** — all levels (0–33) complete — focused on Linux CLI fundamentals, data extraction, cron and git workflows, and basic network/TLS interaction.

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
| **17** | Find the changed line between two password files (`diff passwords.new passwords.old`) | [bandit13-18.md](./bandit13-18.md#bandit-17) |
| **18** | Force a shell on login (`ssh … "/bin/bash --noprofile --norc"`) | [bandit13-18.md](./bandit13-18.md#bandit-18) |
| **19** | Read next password via setuid helper (`./bandit20-do cat /etc/bandit_pass/bandit20`) | [bandit19-24.md](./bandit19-24.md#bandit-19) |
| **20** | Feed password to `suconnect` through a listener (`echo "<pass>" \| nc -l -p 4444 &`, `./suconnect 4444`) | [bandit19-24.md](./bandit19-24.md#bandit-20) |
| **21** | Read the cron job's `/tmp` output file (`cat /etc/cron.d/cronjob_bandit22`, its script, then the drop file) | [bandit19-24.md](./bandit19-24.md#bandit-21) |
| **22** | Derive the cron-copied filename from its MD5 (`echo I am user bandit23 \| md5sum \| cut -d ' ' -f 1`) | [bandit19-24.md](./bandit19-24.md#bandit-22) |
| **23** | Plant an executable script in the cron-watched directory (`/var/spool/bandit24/foo/script.sh`), read `/tmp/pass_bandit23_out` | [bandit19-24.md](./bandit19-24.md#bandit-23) |
| **24** | Brute-force the 0000–9999 PIN (`awk … \| nc localhost 30002 \| grep -v -i wrong`) | [bandit19-24.md](./bandit19-24.md#bandit-24) |
| **25** | Save `bandit26.sshkey` locally (`chmod 600`) and log in with `ssh -i` | [bandit25-30.md](./bandit25-30.md#bandit-25) |
| **26** | Escape the `showtext`/`more` pager via vim (`:set shell=/bin/bash`, `:shell`), then use `./bandit27-do` | [bandit25-30.md](./bandit25-30.md#bandit-26) |
| **27** | Clone the level's git repo over SSH; password in its `README` | [bandit25-30.md](./bandit25-30.md#bandit-27) |
| **28** | Mine git history for the leaked password (`git log`, `git show` — redacted in HEAD, present in an earlier diff) | [bandit25-30.md](./bandit25-30.md#bandit-28) |
| **29** | Search all branches for the password (`git log --all -p`, found on `origin/dev`) | [bandit25-30.md](./bandit25-30.md#bandit-29) |
| **30** | Find the hidden tag (`git show-ref` → `refs/tags/secret`), read it with `git show` | [bandit25-30.md](./bandit25-30.md#bandit-30) |
| **31** | Push a gitignored file to the remote (`echo "May I come in?" > key.txt`, `git add -f key.txt`, `git push origin master`) | [bandit31-33.md](./bandit31-33.md#bandit-31) |
| **32** | Escape the uppercase-only shell (`$0` spawns a shell), read `/etc/bandit_pass/bandit33` | [bandit31-33.md](./bandit31-33.md#bandit-32) |
| **33** | Read `README.txt` — final level, game complete | [bandit31-33.md](./bandit31-33.md#bandit-33) |

---

- All levels are complete — Bandit 33 is the final level. Use [TEMPLATE.md](./TEMPLATE.md) when documenting any future levels.
