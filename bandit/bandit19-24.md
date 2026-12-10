# OverTheWire Bandit 19-24

## Bandit 19

**Connect:**

```bash
ssh bandit19@bandit.labs.overthewire.org -p 2220
```

**Password:** `KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI`

**Session:**

```console
bandit19@bandit:~$ ls -l
total 16
-rwsr-x--- 1 bandit20 bandit19 14880 Oct 25 13:37 bandit20-do
bandit19@bandit:~$ ./bandit20-do
Run a command as another user.
  Example: ./bandit20-do whoami
bandit19@bandit:~$ ./bandit20-do cat /etc/bandit_pass/bandit20
4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA
```

> **Password for Bandit 20:** `4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA`

## Bandit 20

**Connect:**

```bash
ssh bandit20@bandit.labs.overthewire.org -p 2220
```

**Password:** `4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA`

**Session:**

```console
bandit20@bandit:~$ ls -l
total 16
-rwsr-x--- 1 bandit21 bandit20 15604 Oct 25 13:37 suconnect
bandit20@bandit:~$ echo "4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA" | nc -l -p 4444 &
[1] 59
bandit20@bandit:~$ ./suconnect 4444
Read: 4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA
Password matches, sending next password
bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY
[1]+  Done                       echo "4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA" | nc -l -p 4444
```

> **Password for Bandit 21:** `bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY`
