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
