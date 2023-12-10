# Task 1

```
Click Home-PC, switch to the Desktop tab, open the web browser application, and navigate to the following addresses:

* http://209.165.200.226:80
* http://209.165.200.227:8080

Access the CMD window of Home-PC and execute the following command:

* ftp 209.165.200.228
* Username - cisco
* Password - cisco
```

# Task 2

```
Access the CMD window of HTTP-SRV1, and execute the following command:

* ftp 192.168.1.15
* Username - cisco
* Password - cisco
```

# Task 3

```
In F1, access the CLI interface and execute the following commands in global configuration mode:

interface vlan 3
no forward interface vlan 1
ip add 192.168.2.1 255.255.255.0
nameif DMZ
security-level 70
```

# Task 4

```
In F1, access the CLI interface and execute the following commands in global configuration mode:

interface e0/2
switchport access vlan 3
```

# Task 5

```
For each device, access the desktop, navigate to IP Configuration, and configure static network settings as described in the lab.
```

# Task 6

```
In F1, access the CLI interface and execute the following commands in global configuration mode:

object network HTTP-SRV1
host 192.168.2.3
nat (DMZ, outside) static 209.165.200.226
object network HTTP-SRV2
host 192.168.2.4
nat (DMZ, outside) static 209.165.200.227
object network EXT_FTP
host 192.168.2.5
nat (DMZ, outside) static 209.165.200.228
end
```

# Task 7

```
In F1, access the CLI interface and execute the following commands in global configuration mode:

access-list EXT_SRV_DMZ permit tcp any host 192.168.2.3 eq 80
access-list EXT_SRV_DMZ permit tcp any host 192.168.2.4 eq 8080
access-list EXT_SRV_DMZ permit tcp any host 192.168.2.5 eq 21
```

# Task 8

```
In F1, access the CLI interface and execute the following command:

access-group EXT_SRV_DMZ in interface outside
```

# Task 9

```
Click Home-PC, switch to the Desktop tab, open the web browser application, and navigate to the following addresses:

* http://209.165.200.226:80
* http://209.165.200.227:8080

Access the CMD window of Home-PC and execute the following command:

* ftp 209.165.200.22
```

# Task 10

```
Access the CMD window of HTTP-SRV1, and execute the following command:

* ftp 192.168.1.15
```