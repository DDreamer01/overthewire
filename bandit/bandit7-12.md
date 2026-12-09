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

## Bandit 9

**Connect:**

```bash
ssh bandit9@bandit.labs.overthewire.org -p 2220
```

**Password:** `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl`

```console
bandit9@bandit:~$ ls
data.txt
bandit9@bandit:~$ cat data.txt
v����n�Z.|H�.��	l��ŕxg���o<�,�ȫ)
�����!�                         M25�
       �*IsU
            ҧ䃘�[i��ΥU����_WnZ�_k��ĳ*�t�3����u���!��Uo���r�*_5���T�9-�OS�&�b�=a�ׅƞ�]S�=�tv3$Y����a��%�
...
bandit9@bandit:~$ cat data.txt | strings
Z.|H
*IsU
_WnZ
tv3$Y
y`Y@
fk:@
aAb{
#|bsG
OWCb
'}.0
4LSwe
vLqjp
c]8{
[@fhq-
C(z?U
HKp:D
`=Sc
}7;========== the
$3/y
>RYV
r:+YS
l|-n
G,rD%_
@ttb:
o!2D
`f*
s0q6;
<rOz
cG}RK&
b_cZ
)oO#5
-c=,
\(\(
=9lj
1R7h
pI9d
Xzmb!
CexJ]
6-JycW
GMH@!
NgEU
BIQ7
%4KyMB
O+po
|KK2.
G)IT
fS5`
sf9y	A
$ViS
`f:r]
W;GrGH
y5	C4
daZ-
k0?Z
J,C{
u7FD'
E~*6
fT1<
@ j,~
%1o-
X(Mt
&+E
1d^]6-
========== password
(4K3
ZKbg}z$
0;nQ!
-%N8
9K]|
7O&,
83lW
$ ]w
h@k.
^vx
;n#*
<aVu
IZJ9^
$B33iH
(!#.
/7c~F
%HjS
R8m}w
Oj(%qy=
)PcYa
	/rG%
========== is
'vHS8,
N,qOK
Wn4y
J[f]"
x KA
R$2-
(U!x.
	2_~#
<Qg
>dP8
?n:8.Wm
ckL^
YJ"N,
g1aSD
dRfb
'2F@{f
b0'#}
gTvlG.
Nr^\
N.5	,#
V )8
/\d{
m RI
(0g_3
D]!F
Dm#h
y8R
	5}@A
;2DD
]-;@
dU5]
M	J`
c53'
iFv9P_
^j^j
>.d+
%)q-1
9u!Dw(
dNLgc
S=/D
=av|
V`Y6DCT,@
+@n@
0=6%J3^7
GdYz;*
|ZV	1
p/I|E
t_qS
v#}n
[([Hx!
X|}2
2Hk0
9nDQ
Ne-wN
M)g9
#(^g]m
aI7c72|
G'SZ
%gSES
'/P3:
bD8sp
@X6m
^BPv
ab={
8R&L
.xo}
(,l#
hdqo
`O>X4
yR9Y/
c}.s
B=e"
W:;Jo
|5Z*
f(ac
4nAM
+3d .|
s+^tf
E/4|
xS2&
p}qEMK
teqi|X;^
4T%KZ
4%?5
H)yy
>]8i
ik<T
>Tc'
1{_e41
6?>!gU
L'S<,
CUnb
qdyd
~_Gb
3x3U
TyAB
6xHq
SFJW
Yq!6
<LJq
5nO$$vp![.
S.K3
`{2
|c%z
{xl+N
	'RSd
]?a"
X_7^
:'RO
Fy=W
`.KdIX
========== B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
LjFCj
X|&O
...
```

> **Password for Bandit 10:** `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG`

## Bandit 10

**Connect:**

```bash
ssh bandit10@bandit.labs.overthewire.org -p 2220
```

**Password:** `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG`

**Session:**

```console
bandit10@bandit:~$ ls
data.txt
bandit10@bandit:~$ cat data.txt
VGhlIHBhc3N3b3JkIGlzIHBZZk9ZNkh3VXNEajVyTDlVdnloVTdNQ212OHZONVJvCg==
bandit10@bandit:~$ cat data.txt | base64 -d
The password is pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro
```

> **Password for Bandit 11:** `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro`

## Bandit 11

**Connect:**

```bash
ssh bandit11@bandit.labs.overthewire.org -p 2220
```

**Password:** `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro`

**Session:**

```console
bandit11@bandit:~$ ls
data.txt
bandit11@bandit:~$ cat data.txt
Gur cnffjbeq vf TEBbmJCB8DlA0zTewHxVQ0JPLxMvDkeA
bandit11@bandit:~$ cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
The password is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN
```

> **Password for Bandit 12:** `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN`
