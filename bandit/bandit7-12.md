## Bandit 7

**Connect:**

```bash
ssh bandit7@bandit.labs.overthewire.org -p 2220
```

**Password:** `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`

**Session:**

```console
bandit7@bandit:~$ ls
data.txt
bandit7@bandit:~$ cat data.txt | grep millionth
millionth	VR1ljMayciFxbnUokuQmJFw6QC9VKtub
```

> **Password for Bandit 8:** `VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

## Bandit 8

**Connect:**

```bash
ssh bandit8@bandit.labs.overthewire.org -p 2220
```

**Password:** `VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

```console
bandit8@bandit:~$ ls
data.txt
bandit8@bandit:~$ man uniq
bandit8@bandit:~$ cat data.txt | sort | uniq -c
     10 0MkFAj3o3pUsbzhIwWfMU2oBDXtApYdr
     10 0n5IXWEo6LfYpoXKvPj6Sw9VNc8LqurC
     10 0orDDXiYE5a7AwymM3ZSUBOX762OfvW2
     10 12D8OH8V9CnJ6QL2GPlin7ssgRoZlbC2
     10 1cYphPyk110S8fxgx71UaSHfAXNU1FHJ
     10 2WBYJrH9ZKB1jtI8hvlouocMYS2J5vnk
     10 2WtK9MNeEUabPGuADWUnkROnUBAYpkbb
     10 34gxV3lNTkh2AO07eRo3kMJVDCXIZln1
     10 3bqOCCQlAnF6SBRzqy3gKnHxUrcBWQt1
     10 46CydyWIq4tPNdD7satrgnWMFwgn5wYh
     10 58tbCqy1yHxqlOl2fB36JjjC7kaLhUtK
     10 5dv5nvUWz2eoVXCwaC3BsNXlGLuXWmmI
     10 6mVlFkotHMXKGYP0xHV6SFtku7rS6AR8
     10 6qmNpKmsIkKTRIuqXlrLhOB3wlguLSCZ
     10 7j0E0EnLpjmKdyfwtlektvxq5kuIDqDZ
     10 9rdZx6X47bL6LbVF72EL2V64BpZZTK86
     10 AVmYZulIio8Ple763HQaGEMzniIuscpd
     10 b5a8ttpOCG7d3wmVkrVhRfN3O5wMB9HR
     10 BCqLvkMbMab1WQD1woyohkYoLKSz3d1v
     10 bktDkL6YlgfZxh4eIyNmCFmGkUSqyCJM
     10 bn8dhG0HHpCwOGNZvKOloW7v4GoyVUI0
     10 bPQAuyitBSAHP2ajR2uFusFc6kDdZ2qv
     10 c4HK2ihqhArZ2Pq9VuZrgvMAwtnY8bmC
     10 D5JUkKAkEoFu8pJXRwUJQYjh0gFrxlJQ
     10 d63eC7PeVScmXYEMB2gtruwYJltrGwqT
     10 dMfVdtaVOH0fvZXUo2uX1QGcHrvFMgZS
     10 edr9K8au06nMnjL1CeFK2YlOtUQPYzM0
     10 EfOP9Vzuqa23PBHjVGiCQr8Vv5UEDSDk
      1 EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
     10 enCUs4ZiUH4W7brNI5utKBNlNCQ0LwS7
     10 eQVwZxT3UtFPXXSxGJ0aDUGrnqpoVZwB
     10 eYmWrk7jRIirhnfebVZIhrsyFtYG5zVn
     10 F01yZdl1MTgTGohoqOMR0RnWMvJFHg4E
     10 FZO6fdpnpn2n7PKMgPWU4SNZ8bwumJ7w
     10 g2DVFIgsxRtck9knSZaflpfJyAjKLidO
     10 G7pPgMYPYBknt9nK38uBd7uk01qZISYp
     10 GAtl6bOP3rS6XZLTerWq7wTeZn5CfcQm
     10 GD9vJQc1CRQlHqOSCkTKv9qwuQdp40GN
     10 GMK41nb7vchtnC7DvXviwricdPoqhXom
     10 gSTnR6Qku1Xb6euC2GcXaYGBk9P78b0Q
     10 HkQwcioUPGpm0WyRiVYD4m8SrebMWRsF
     10 hWrm3RXLPpl8QOeh2fPXLzQyCK5RE6CM
     10 I93zpNPXDvDDo6ZdKgSgYoZ9JbIPCKrn
     10 iKqk0M3fkuCVV8O1v0XeeBoLheXGaHJJ
     10 J1VIFEPFLP1LQgBujrN8XMxaycoKip9K
     10 JnKG5ssggPr2IiF0Va4OjBtkUWXmr7sZ
     10 KmYzsHV3chAt6HFN718xMC0ctSMb8WYt
     10 KOFtSFw7OYQIXQ3j7aIcDwIVzJACwhXO
     10 KSBwLhd4rqPVBHKf6k7Bo0gYfoQpvIVW
     10 L8jyJuN1sYtas0WLMAIyiWKs9UD0iJGZ
     10 LF5tk7ojfXY2gp2t3S8ueV5sCyZHjRh0
     10 Mv7uquLXslERWb1ksLeg9LDBYCDYfAPt
     10 nitpm2KhAFTHs12PMpoq5R82R6HQOML8
     10 njEHfa3T7NFgpfTMf2SrtNH0cjnVxKGZ
     10 NvKniZJxttTLrNiXfHuX8UIAeADypkT2
     10 O1KKD8O2XBUpVdGQwyfY1qMNEX3sP1W8
     10 oGkk7DTDRb2PhBxyX1bAV7umcMhJP4Qv
     10 oPqw2YKs49qTh0HJZhmDqCiQiX8YQjwQ
     10 P31y19XZbWIefjSU1Vr9OrykC2sqbv8h
     10 pO3o7gyGjJH3L7qxkjTXmaKrQrtwIEMO
     10 pP0GhsUf5JJ7awCwAt3vchjuSKK505xj
     10 qX94exGy8o0EWqJeViZY3b6TuJKn8nxA
     10 QxHkAfKQN3PtGhkrRZqjfhhZfg5TCSXn
     10 rAVpoBUpUIcrDRhQoYuHs1oc81pFYNPr
     10 RoRsn43IKuqgzsEarF3XsagLQR7CrkrR
     10 rPsg3QFojlRlcBCOwkBVb5uqYHmMUNYm
     10 sGnoRpQPqcVpFphSKl8QK7PAAWRl75xc
     10 SI1JfrQ1rKHwWR5FZVRACn35s54K27CX
     10 spJnytanD0uw0sY1AGxASsgZ7sEs2Zvx
     10 spSOztVUZvXJHam4nIAiLDprGVXINX7I
     10 SQTlGNpqWtdgKDkv5OH0RGpeeV3uygOh
     10 stildPyT5Qkp1K8VwmY1eI2xw0fW86Il
     10 SvHvxXMnfIPPNA6Yr00F6JbGTMIyJfws
     10 sY7gEvGWcmF7Rfz5KC5vD5OhLTXhp9tm
     10 te0jTF5yjPEyznuYGTNwfyAvdnl1f3n6
     10 TEPYg301I3u2MkpGA20hCEWZ4RFDQKYa
     10 th36qYoJDOLJQPew1NqBFVdIblVTN68b
     10 tJgYRIeTY19xK5kCelPzOIpMC0lmust1
     10 tr7PxLLQUSqo2jGmKMeeNzePmRuRQ1tP
     10 tS71BRsb9Aa8wjGgYmPkPe6BnUOBiFuv
     10 txBfz1hIfVg7LM4V2vOgZS49ZuAJBg0K
     10 U6NUyhKin1QPvVOxhCD9fDRJ9CBbn2OP
     10 uo1iZ6F8ZunkBJuvHXDGXhtuQRFUs1eD
     10 uR1rfmg9h0McD5cMjSaG4215yDmndCDT
     10 v3GsHWsL2qsWDfVeb1Pd9RCTdtmkSNG1
     10 vhPaNtAbGVneyporAldPLdsLqjb9LG2B
     10 VsedRW1fAWJqEvUtmu82IrmWRcv7NrZw
     10 w9ZPt7eomtpupkoDEO92GlJ92PSwmYLk
     10 WAFcymZkLScqCGW3UygVgYEBK7PPm5BU
     10 wAnwVnMnDTDUJkgXyZVAEvsyexjRiFEL
     10 wdBRHbo7jBndy1ou7ZMcK4u8EIjbS22a
     10 xE5QJUNwWQnY4mXOjKjO8TCTNLR0oqt4
     10 xQkYqaZupJIpvaQ2FlDuyPVKqiLeUTiE
     10 XuLEF98boNFcawz35FwFnP7kAENhvPLx
     10 YBumMQZOY8H5RbDxVSLbtJOcsFsPswm6
     10 Yw1Wj8a41zQMewL97QUOV6aB8YzSyfIL
     10 YYRM8FxoVgFjh3b2uGNhD82sXeGFmM4a
     10 zLcTGHXgASIc1Rq7Pp8KayszoFY5svHT
     10 zQJWY847HnbbbjBb2UJjnN3TRUbgHWGi
     10 zRwem8kZlvQxeVZNnxzWSKIJSLFmZVdG
     10 zyuIZftDYqk1XnAOUaCizt9zpVCvy4fW
```

> **Password for Bandit 9:** `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl`
