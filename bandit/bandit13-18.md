# OverTheWire Bandit 13–18

## Bandit 13

**Connect:**

```bash
ssh bandit13@bandit.labs.overthewire.org -p 2220
```

**Password:** `qQYQiHOBPR8zR61qxYqX45quvihF2uzk`

**Session:**

```console
bandit13@bandit:~$ ls
HINT  sshkey.private
bandit13@bandit:~$ cat HINT
If you have trouble with this level, note the following:

1) As for all other levels, this level has a website with information:
   https://overthewire.org/wargames/bandit/bandit14.html
2) No, the level is not broken. To verify, see:
   https://status.overthewire.org/
3) The current version of OverTheWire prevents logging in from one
   level to another via localhost. Log out, and see 1)
4) If you get errors, read the error message on your screen.
   We mean it!
bandit13@bandit:~$ cat sshkey.private
[redacted: SSH private key]
bandit13@bandit:~$ exit
logout
Connection to bandit.labs.overthewire.org closed.
```

**Locally:**

```bash
❯ nvim sshkey.private
chmod 600 sshkey.private
```

Copy and save the private key to a file on your local machine and set permissions to 600.

> **Password for Bandit 14:** `sshkey.private`

## Bandit 14

**Connect:**

```bash
ssh bandit14@bandit.labs.overthewire.org -p 2220 -i sshkey.private
```

**Password:** `sshkey.private`

**Session:**

From the previous level, we know the pass is stored in `/etc/bandit_pass/`

```console
bandit14@bandit:~$ cd /etc/bandit_pass/
bandit14@bandit:/etc/bandit_pass$ ls
bandit0   bandit12  bandit16  bandit2   bandit23  bandit27  bandit30  bandit4  bandit8
bandit1   bandit13  bandit17  bandit20  bandit24  bandit28  bandit31  bandit5  bandit9
bandit10  bandit14  bandit18  bandit21  bandit25  bandit29  bandit32  bandit6
bandit11  bandit15  bandit19  bandit22  bandit26  bandit3   bandit33  bandit7
bandit14@bandit:/etc/bandit_pass$ cat bandit14
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
```

> **Password for Bandit 14 is:** `aaWecNkG4FhxJQxz07uiwzVP6bJiYS65`

```console
bandit14@bandit:/etc/bandit_pass$ nc localhost 30000 -v
Connection to localhost (127.0.0.1) 30000 port [tcp/*] succeeded!
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
Correct!
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7
```

> **Password for Bandit 15:** `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7`

## Bandit 15

**Connect:**

```bash
ssh bandit15@bandit.labs.overthewire.org -p 2220
```

**Password:** `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7`

**Session:**

```console
bandit15@bandit:/etc/bandit_pass$ ncat --ssl localhost 30001
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7
Correct!
kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V
```

> **Password for Bandit 16:** `kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V`
