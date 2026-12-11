# OverTheWire Bandit 25–30

## Bandit 25

**Connect:**

```bash
ssh bandit25@bandit.labs.overthewire.org -p 2220
```

**Password:** `SoHfqMOEqIX2IYKVciZxvgpR9a2Djx4P`

**Session:**

```console
bandit25@bandit:~$ ls
bandit26.sshkey
bandit25@bandit:~$ cat bandit26.sshkey
[redacted: SSH private key]
```

> **Password for Bandit 26:** `bandit26.sshkey`

## Bandit 26

**Connect:**

```bash
ssh bandit26@bandit.labs.overthewire.org -p 2220 -i bandit26.sshkey
```

**Password:** `bandit26.sshkey`

**Session:**

On loggin in, my connection was immediately interrupted, so I returned back to bandit25 to look at it's login shell

```bash
bandit25@bandit:~$ grep bandit26 /etc/passwd
bandit26:x:11026:11026:bandit level 26:/home/bandit26:/usr/bin/showtext
bandit25@bandit:~$ cat /usr/bin/showtext
#!/bin/sh

export TERM=linux

exec more ~/text.txt
exit 0
```

It's not the usual `/bin/bash`
What I'd do next is to shrink the HEIGHT only of my terminal to be very small, when on the page I'd enter `v` to open vim and use it's common mode. Run `:set shell=/bin/bash` followed by `shell`

```console
--More--(33%)
 _                     _ _ _   ___   __
 | |                   | (_) | |__ \ / /
:set shell=/bin/bash
  _                     _ _ _   ___   __
 | |                   | (_) | |__ \ / /
:shell

bandit26@bandit:~$
bandit26@bandit:~$ ls
bandit27-do  text.txt
bandit26@bandit:~$ ./bandit27-do cat /etc/bandit_pass/bandit27
STJLJBRRphMxKB392CT4iOr5CbzPU9ER
```

> **Password for Bandit 27:** `STJLJBRRphMxKB392CT4iOr5CbzPU9ER`
