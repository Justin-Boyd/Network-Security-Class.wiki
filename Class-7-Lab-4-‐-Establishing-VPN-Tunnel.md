# Task 1

```
ping 192.168.3.2
```

# Task 2

```
enable
configure terminal
license boot module c1900 technology-package securityk9 and type yes
```

# Task 3

```
enable
configure terminal
access-list 100 permit ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
```

# Task 4

```
enable
configure terminal
access-list 100 permit ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255
```

# Task 5

```
copy running-config startup-config
```

# Task 6

```
reload
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
```

# Task 7

```
crypto isakmp key tdxsecret address 109.165.200.1
```

# Task 8

```
crypto isakmp key tdxsecret address 109.165.100.1
```

# Task 9

```
crypto ipsec transform-set R1->R3 esp-aes 256 esp-sha-hmac
```

# Task 10

```
crypto ipsec transform-set R3->R1 esp-aes 256 esp-sha-hmac
```

# Task 11

```
crypto map TDX-IPSEC-MAP 10 ipsec-isakmp
set peer 109.165.200.1
set pfs group5
set security-association lifetime seconds 86400
set transform-set R1->R3
match address 100
```

# Task 12

```
crypto map TDX-IPSEC-MAP 10 ipsec-isakmp
set peer 109.165.100.1
set pfs group5
set security-association lifetime seconds 86400
set transform-set R3->R1
match address 100
```

# Task 13

```
interface GigabitEthernet0/1
crypto map TDX-IPSEC-MAP
```

# Task 14

```
interface GigabitEthernet0/0
crypto map TDX-IPSEC-MAP
```

# Task 15

```
ping 192.168.3.2
```