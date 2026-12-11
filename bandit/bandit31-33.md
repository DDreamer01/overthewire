# OverTheWire Bandit 31-33

## Bandit 31

**Connect:**

```bash
git clone ssh://bandit31-git@bandit.labs.overthewire.org:2220/home/bandit31-git/repo
```

**Password:** `82NkymblpGBYmIXG6ZQ8YldBYstHpfUf`

**Session:**

```console
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
Receiving objects: 100% (4/4), done.
remote: Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
❯ ls -l
total 0
drwxrwxr-x 3 dreamer dreamer 100 Dec 11 13:56 repo
❯ cd repo
❯ ls -l
total 4
-rw-rw-r-- 1 dreamer dreamer 147 Dec 11 13:56 README.md
❯ cat README.md
This time your task is to push a file to the remote repository.

Details:
    File name: key.txt
    Content: 'May I come in?'
    Branch: master

❯ echo "May I come in?" > key.txt
❯ git add key.txt
The following paths are ignored by one of your .gitignore files:
key.txt
hint: Use -f if you really want to add them.
hint: Disable this message with "git config set advice.addIgnoredFile false"
❯ git add -f key.txt
❯ git commit -m "Add key.txt"
[master 761497a] Add key.txt
 1 file changed, 1 insertion(+)
 create mode 100644 key.txt
❯ git push origin master
...
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 344 bytes | 344.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote: ### Attempting to validate files... ####
remote:
remote: .oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.
remote:
remote: Well done! Here is the password for the next level:
remote: pWuj5jBQ6IgV0NXwiH6g1pXRF8S1YvbT
...
```

> **Password for Bandit 32:** `pWuj5jBQ6IgV0NXwiH6g1pXRF8S1YvbT`

## Bandit 32

**Connect:**

```bash
ssh bandit32@bandit.labs.overthewire.org -p 2220
```

**Password:** `pWuj5jBQ6IgV0NXwiH6g1pXRF8S1YvbT`

**Session:**

```console
WELCOME TO THE UPPERCASE SHELL
>> LS
sh: 1: LS: Permission denied
>> $0
$ ls
uppershell
$ whoami
bandit33
$ cat /etc/bandit_pass/bandit33
u4P2CyPOwPGLe94RdD9Uo2FxFwvnFswM
```

> **Password for Bandit 33:** `u4P2CyPOwPGLe94RdD9Uo2FxFwvnFswM`

## Bandit 33

**Connect:**

```bash
ssh bandit33@bandit.labs.overthewire.org -p 2220
```

**Password:** `u4P2CyPOwPGLe94RdD9Uo2FxFwvnFswM`

**Session:**

```console
bandit33@bandit:~$ ls
README.txt
bandit33@bandit:~$ cat README.txt
Congratulations on solving the last level of this game!

At this moment, there are no more levels to play in this game. However, we are constantly working
on new levels and will most likely expand this game with more levels soon.
Keep an eye out for an announcement on our usual communication channels!
In the meantime, you could play some of our other wargames.

If you have an idea for an awesome new level, please let us know!
```
