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

## Bandit 27

**Connect:**

```bash
$ cd /tmp
$ mkdir -p overthewire/bandit
$ cd overthewire/bandit

git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
```

**Password:** `STJLJBRRphMxKB392CT4iOr5CbzPU9ER`

**Session:**

```console
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.
❯ ls -la
total 0
drwxrwxr-x 3 dreamer dreamer 60 Dec 11 13:09 .
drwxrwxr-x 3 dreamer dreamer 60 Dec 11 13:06 ..
drwxrwxr-x 3 dreamer dreamer 80 Dec 11 13:10 repo
❯ cd repo
❯ ls -la
total 4
drwxrwxr-x 3 dreamer dreamer  80 Dec 11 13:10 .
drwxrwxr-x 3 dreamer dreamer  60 Dec 11 13:09 ..
drwxrwxr-x 7 dreamer dreamer 240 Dec 11 13:10 .git
-rw-rw-r-- 1 dreamer dreamer  68 Dec 11 13:10 README
❯ cat README
The password to the next level is: y8Yd2ssKcpHpud7UvOSOxwamRMzIGIeQ
```

> **Password for Bandit 28:** `y8Yd2ssKcpHpud7UvOSOxwamRMzIGIeQ`

## Bandit 28

**Connect:**

```bash
git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo
```

**Password:** `y8Yd2ssKcpHpud7UvOSOxwamRMzIGIeQ`

**Session:**

```console
remote: Enumerating objects: 9, done.
remote: Counting objects: 100% (9/9), done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 9 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (9/9), done.
Resolving deltas: 100% (2/2), done.
❯ ls -l
total 0
drwxrwxr-x 3 dreamer dreamer 80 Dec 11 13:19 repo
❯ cd repo
❯ ls -l
total 4
-rw-rw-r-- 1 dreamer dreamer 111 Dec 11 13:19 README.md
❯ cat README.md
# Bandit Notes
Some notes for level29 of bandit.

## credentials

- username: bandit29
- password: xxxxxxxxxx

git log
commit 801b85fdfda35a72bed5cf6fad21fce92d76dcc9 (HEAD -> master, origin/master, origin/HEAD)
Author: Morla Porla <morla@overthewire.org>
Date:   Sun Oct 25 13:37:24 2026 +0000

    fix info leak

commit df10da19c2625f7c59e071e16030bd587d8c409d
Author: Morla Porla <morla@overthewire.org>
Date:   Sun Oct 25 13:37:24 2026 +0000

    add missing data

commit 388bcd3bd1bd2a6d07570282372dcc4653fe9649
Author: Ben Dover <noone@overthewire.org>
Date:   Sun Oct 25 13:37:24 2026 +0000

    initial commit of README.md

git show 801b85fdfda35a72bed5cf6fad21fce92d76dcc9

commit 801b85fdfda35a72bed5cf6fad21fce92d76dcc9 (HEAD -> master, origin/master, origin/HEAD)
Author: Morla Porla <morla@overthewire.org>
Date:   Sun Oct 25 13:37:24 2026 +0000

    fix info leak

diff --git a/README.md b/README.md
index 42331d9..5c6457b 100644
--- a/README.md
+++ b/README.md
@@ -4,5 +4,5 @@ Some notes for level29 of bandit.
 ## credentials

 - username: bandit29
-- password: Em7eGtqaMySwNFjCpwzzHhLhospOcdt0
+- password: xxxxxxxxxx
```

> **Password for Bandit 29:** `Em7eGtqaMySwNFjCpwzzHhLhospOcdt0`

## Bandit 29

**Connect:**

```bash
git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo
```

**Password:** `Em7eGtqaMySwNFjCpwzzHhLhospOcdt0`

**Session:**

```console
remote: Enumerating objects: 16, done.
remote: Counting objects: 100% (16/16), done.
remote: Compressing objects: 100% (11/11), done.
remote: Total 16 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (16/16), done.
Resolving deltas: 100% (2/2), done.
❯ cd repo
❯ ls -l
total 4
-rw-rw-r-- 1 dreamer dreamer 131 Dec 11 13:27 README.md
❯ cat README.md
# Bandit Notes
Some notes for bandit30 of bandit.

## credentials

- username: bandit30
- password: <no passwords in production!>

git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master
  remotes/origin/sploits-dev

git log --all -p
commit 8ec20d1b06a44f0273bc6f1871f3ce73d569fed0 (origin/dev)
Author: Morla Porla <morla@overthewire.org>
Date:   Sun Oct 25 13:37:26 2026 +0000

    add data needed for development

diff --git a/README.md b/README.md
index 1af21d3..d395d04 100644
--- a/README.md
+++ b/README.md
@@ -4,5 +4,5 @@ Some notes for bandit30 of bandit.
 ## credentials

 - username: bandit30
-- password: <no passwords in production!>
+- password: jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX
```

> **Password for Bandit 30:** `jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX`

## Bandit 30

**Connect:**

```bash
git clone ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo
```

**Password:** `jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX`

**Session:**

```console
bandit30-git@bandit.labs.overthewire.org's password:
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (4/4), done.
❯ ls -l
total 0
drwxrwxr-x 3 dreamer dreamer 80 Dec 11 13:52 repo
❯ cd repo
❯ ls -l
total 4
-rw-rw-r-- 1 dreamer dreamer 30 Dec 11 13:52 README.md
❯ cat README.md
just an epmty file... muahaha

❯ git show-ref
95fc519a42e9776d4a68c68de2c0f8e3931e09c5 refs/heads/master
95fc519a42e9776d4a68c68de2c0f8e3931e09c5 refs/remotes/origin/HEAD
95fc519a42e9776d4a68c68de2c0f8e3931e09c5 refs/remotes/origin/master
6a76bc87a774031428feb5cc910568293c335545 refs/tags/secret
❯ git show 6a76bc87a774031428feb5cc910568293c335545
82NkymblpGBYmIXG6ZQ8YldBYstHpfUf
```

> **Password for Bandit 31:** `82NkymblpGBYmIXG6ZQ8YldBYstHpfUf`
