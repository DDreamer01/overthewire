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

## Bandit 16

**Connect:**

```bash
ssh bandit16@bandit.labs.overthewire.org -p 2220
```

**Password:** `kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V`

**Session:**

```console
bandit16@bandit:~$ whatis nmap
nmap (1)             - Network exploration tool and security / port scanner
bandit16@bandit:~$ nmap -p 31000-32000 -sV localhost
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-10 08:44 +0000
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00012s latency).
Other addresses for localhost (not scanned): ::1
Not shown: 996 closed tcp ports (conn-refused)
PORT      STATE SERVICE     VERSION
31046/tcp open  echo
31518/tcp open  ssl/echo
31691/tcp open  echo
31790/tcp open  ssl/unknown
31960/tcp open  echo
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port31790-TCP:V=7.98%T=SSL%I=7%D=12/10%Time=6B1A6696%P=x86_64-pc-linux-
SF:gnu%r(GenericLines,32,"Wrong!\x20Please\x20enter\x20the\x20correct\x20c
SF:urrent\x20password\.\n")%r(GetRequest,32,"Wrong!\x20Please\x20enter\x20
SF:the\x20correct\x20current\x20password\.\n")%r(HTTPOptions,32,"Wrong!\x2
SF:0Please\x20enter\x20the\x20correct\x20current\x20password\.\n")%r(RTSPR
SF:equest,32,"Wrong!\x20Please\x20enter\x20the\x20correct\x20current\x20pa
SF:ssword\.\n")%r(Help,32,"Wrong!\x20Please\x20enter\x20the\x20correct\x20
SF:current\x20password\.\n")%r(FourOhFourRequest,32,"Wrong!\x20Please\x20e
SF:nter\x20the\x20correct\x20current\x20password\.\n")%r(LPDString,32,"Wro
SF:ng!\x20Please\x20enter\x20the\x20correct\x20current\x20password\.\n")%r
SF:(SIPOptions,32,"Wrong!\x20Please\x20enter\x20the\x20correct\x20current\
SF:x20password\.\n");

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 122.80 seconds

bandit16@bandit:~$ echo "kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V" | openssl s_client -connect localhost:31790 -quiet
Connecting to 127.0.0.1
Can't use SSL_get_servername
depth=0 CN=SnakeOil
verify error:num=18:self-signed certificate
verify return:1
depth=0 CN=SnakeOil
verify return:1
Correct!
[redacted: SSH private key]

```

**Locally:**

```bash
❯ nvim sshkey.private
chmod 600 sshkey.private
```

Like the other lab, copy and save the private key to a file on your local machine and set permissions to 600

> **Password for Bandit 17:** `sshkey.private`

## Bandit 17

**Connect:**

```bash
ssh bandit17@bandit.labs.overthewire.org -p 2220 -i sshkey.private
```

**Password:** `sshkey.private`

**Session:**

```console
bandit17@bandit:~$ head passwords.new passwords.old
==> passwords.new <==
H5xIzM6PQAYyoMOkhrwF9QvHVdmLxjUM
0DuUhGHW1WewGvIyp1SnSOTNkiWotJs4
khL1vwWPFfJ0gLZxBeybaFOHbTYvJ2Kj
OABJwtDs0wgqlUyTYHaXQoWSBwaaBHJp
XQpiPM7nHldUrIhS0Cn1EsnAtJvOvzOM
vfiFgbNmbVVP5hwL1ksRyZ52gcWmMeCd
8TvK68g6LqmJoTHlGZ5dqemDDaH6tFcV
qe1vYwGahCMhGDNJ6OybzGAP7wVHAKno
Ch7gAjwQnAOqUW4fOw61ulPYngOPc4mn
Fm6YeEDeBVqCgKmNrlQQGNQWNA309wzH

==> passwords.old <==
H5xIzM6PQAYyoMOkhrwF9QvHVdmLxjUM
0DuUhGHW1WewGvIyp1SnSOTNkiWotJs4
khL1vwWPFfJ0gLZxBeybaFOHbTYvJ2Kj
OABJwtDs0wgqlUyTYHaXQoWSBwaaBHJp
XQpiPM7nHldUrIhS0Cn1EsnAtJvOvzOM
vfiFgbNmbVVP5hwL1ksRyZ52gcWmMeCd
8TvK68g6LqmJoTHlGZ5dqemDDaH6tFcV
qe1vYwGahCMhGDNJ6OybzGAP7wVHAKno
Ch7gAjwQnAOqUW4fOw61ulPYngOPc4mn
Fm6YeEDeBVqCgKmNrlQQGNQWNA309wzH
bandit17@bandit:~$ diff passwords.new passwords.old
42c42
< OQxXZjELndr90zuhOTDYBEomI0SZITXI
---
> 1WJHmb0k7TH4piWp9Pd0lsruErLQZrR9
```

> **Password for Bandit 18:** `OQxXZjELndr90zuhOTDYBEomI0SZITXI`

## Bandit 18

**Connect:**

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220
```

**Password:** `OQxXZjELndr90zuhOTDYBEomI0SZITXI`

**Session:**

```console
...

Byebye !
Connection to bandit.labs.overthewire.org closed.

ssh bandit18@bandit.labs.overthewire.org -p 2220 "/bin/bash --noprofile --norc"
                         _                     _ _ _
                        | |__   __ _ _ __   __| (_) |_
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_
                        |_.__/ \__,_|_| |_|\__,_|_|\__|


                      This is an OverTheWire game server.
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit18@bandit.labs.overthewire.org's password:
cat readme
KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI
```

> **Password for Bandit 19:** `KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI`
