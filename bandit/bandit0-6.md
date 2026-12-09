# OverTheWire Bandit 0–6

## Bandit 0

**Connect:**

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

**Password:** `bandit0`

**Session:**

```console
bandit0@bandit:~$ ls
readme
bandit0@bandit:~$ cat readme
Congratulations on your first steps into the bandit game!!
Please make sure you have read the rules at https://overthewire.org/rules/
If you are following a course, workshop, walkthrough or other educational activity,
please inform the instructor about the rules as well and encourage them to
contribute to the OverTheWire community so we can keep these games free!

The password you are looking for is: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
```

> **Password for Bandit 1:** `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR`

## Bandit 1

**Connect:**

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

**Password:** `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR`

**Session:**

```console
bandit1@bandit:~$ ls
-
bandit1@bandit:~$ cat ./-
PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
```

> **Password for Bandit 2:** `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`

## Bandit 2

**Connect:**

```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
```

**Password:** `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`

**Session:**

```console
bandit2@bandit:~$ ls
--spaces in this filename--
bandit2@bandit:~$ cat "./--spaces in this filename--"
7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
```

> **Password for Bandit 3:** `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`

## Bandit 3

**Connect:**

```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
```

**Password:** `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`

**Session:**

```console
bandit3@bandit:~$ ls
inhere
bandit3@bandit:~$ cd inhere/
bandit3@bandit:~/inhere$ ls -a
.  ..  ...Hiding-From-You
bandit3@bandit:~/inhere$ cat ./...Hiding-From-You
xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
```

> **Password for Bandit 4:** `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq`

## Bandit 4

**Connect:**

```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
```

**Password:** `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq`

**Session:**

```console
bandit4@bandit:~$ ls
inhere
bandit4@bandit:~$ cd inhere/
bandit4@bandit:~/inhere$ ls
-file00  -file01  -file02  -file03  -file04  -file05  -file06  -file07  -file08  -file09
bandit4@bandit:~/inhere$ file ./-file0*
./-file00: data
./-file01: data
./-file02: data
./-file03: data
./-file04: data
./-file05: data
./-file06: data
./-file07: ASCII text
./-file08: data
./-file09: data
bandit4@bandit:~/inhere$ cat ./-file07
6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
```

> **Password for Bandit 5:** `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG`

## Bandit 5

**Connect:**

```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
```

**Password:** `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG`

**Session:**

```console
bandit5@bandit:~$ ls
inhere
bandit5@bandit:~$ cd inhere/
bandit5@bandit:~/inhere$ ls -la
total 88
drwxr-x--- 22 root bandit5 4096 Oct 25 13:37 .
drwxr-xr-x  3 root root    4096 Oct 25 13:37 ..
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere00
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere01
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere02
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere03
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere04
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere05
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere06
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere07
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere08
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere09
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere10
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere11
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere12
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere13
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere14
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere15
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere16
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere17
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere18
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere19
bandit5@bandit:~/inhere$ ls maybehere00
-file1  -file2  -file3  spaces file1  spaces file2  spaces file3
bandit5@bandit:~/inhere$ man find
bandit5@bandit:~/inhere$ find . -executable \! -executable -size 1033c
bandit5@bandit:~/inhere$ find . -size 1033c
./maybehere07/.file2
bandit5@bandit:~/inhere$ ls -l ./maybehere07/.file2
-rw-r----- 1 root bandit5 1033 Oct 25 13:37 ./maybehere07/.file2
bandit5@bandit:~/inhere$ cat ./maybehere07/.file2
pXa26xhMWaC2SvDotA4r9EgZkulOeSBW
```

> **Password for Bandit 6:** `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW`

## Bandit 6

**Connect:**

```bash
ssh bandit6@bandit.labs.overthewire.org -p 2220
```

**Password:** `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW`

**Session:**

```console
bandit6@bandit:~$ ls
bandit6@bandit:~$ man find
bandit6@bandit:~$ find / -user bandit7 -group bandit6 -size 33c 2> /dev/null
/var/lib/dpkg/info/bandit7.password
bandit6@bandit:~$ ls -l /var/lib/dpkg/info/bandit7.password
-rw-r----- 1 bandit7 bandit6 33 Oct 25 13:37 /var/lib/dpkg/info/bandit7.password
bandit6@bandit:~$ cat /var/lib/dpkg/info/bandit7.password
Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3
```

> **Password for Bandit 7:** `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`
