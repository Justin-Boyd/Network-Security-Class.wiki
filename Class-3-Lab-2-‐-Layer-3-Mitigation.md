# Task 1: Configuring NTP Authentication

## Step 1

* Configure all routers to receive clock information from the NTP server.

<details>
  <summary>Answer</summary>

  ```
  R1:

R1>enable
R1#configure terminal
R1(config)#ntp server 192.168.0.2

R2:

R2>enable
R2#configure terminal
R2(config)#ntp server 192.168.0.2

R3:

R3>enable
R3#configure terminal
R3(config)#ntp server 192.168.0.2
  ```
</details>

## Step 2

* Enable the authentication key on the NTP server using the following settings:
  * Key-id: 1
  * Password: Zebra
  * Set the clock to the current date and time.
* Go to the NTP server and click Services. Navigate to NTP and enter the required information.
* Note: Make sure the correct time and date are set on the server

## Step 3

* On all routers, configure NTP authentication as follows:
  * Enable NTP authentication.
  * Configure the appropriate key-id and password.
  * Configure the trusted key and server address.
* These settings will force the routers and server to validate the key and password before synchronizing.

<details>
  <summary>Answer</summary>

  ```
  R1:

R1(config)#ntp authenticate
R1(config)#ntp authentication-key 1 md5 Zebra
R1(config)#ntp trusted-key 1
R1(config)#ntp server 192.168.0.2 key 1
R1(config)#exit

R2:

R2(config)#ntp authenticate
R2(config)#ntp authentication-key 1 md5 Zebra
R2(config)#ntp trusted-key 1
R2(config)#ntp server 192.168.0.2 key 1
R2(config)#exit

R3:

R3(config)#ntp authenticate
R3(config)#ntp authentication-key 1 md5 Zebra
R3(config)#ntp trusted-key 1
R3(config)#ntp server 192.168.0.2 key 1
R3(config)#exit
  ```
</details>

## Step 4

* Use the show clock and show NTP status commands on all routers to verify the clock and NTP settings.
* Important: If the clock was not changed, enter the command show clock, click Fast-forward at the bottom left corner several times, and check again.

<details>
  <summary>Answer</summary>

  ```
  R1:

R1#show clock

R2:

R2#show clock

R3:

R3#show clock
  ```
</details>

# Task 2: Enabling DHCP Snooping

## Step 1

* In S1, enable DHCP snooping globally

<details>
  <summary>Answer</summary>

  ```
  S1>enable
S1#configure terminal
S1(config)#ip dhcp snooping
  ```
</details>

## Step 2

* In S1, enable DHCP snooping on VLAN 1

<details>
  <summary>Answer</summary>

  ```
  S1(config)#ip dhcp snooping vlan 1
  ```
</details>

## Step 3

* In S1, configure the uplink interface pointing in the direction of the DHCP server as trusted.

<details>
  <summary>Answer</summary>

  ```
  S1(config)#interface gigabitethernet 0/1
S1(config-if)#ip dhcp snooping trust
S1(config-if)#exit
  ```
</details>

## Step 4

* On all other ports that are connected to end devices and potentially not trusted, limit the number of DHCP requests per second to 3 (which mitigates DHCP starvation).

<details>
  <summary>Answer</summary>

  ```
  S1(config)#interface range fastethernet 0/1-24
S1(config-if-range)#ip dhcp snooping limit rate 3
S1(config-if-range)#exit
  ```
</details>

## Step 5

* Repeat steps 1–4 on S2.

<details>
  <summary>Answer</summary>

  ```
  S2>enable
S2#configure terminal
S2(config)#ip dhcp snooping
S2(config)#ip dhcp snooping vlan 1
S2(config)#interface gigabitethernet 0/1
S2(config-if)#ip dhcp snooping trust
S2(config-if)#exit
S2(config)#interface range fastethernet 0/1-24, gigabitethernet 0/2
S2(config-if-range)#ip dhcp snooping limit rate 3
S2(config-if-range)#exit
  ```
</details>

## Step 6

* In the command prompt (Desktop tab) of PCs 1–6, run ipconfig /renew to reinitiate the DHCP process between the client and server. By doing so, the feature will then build the DHCP snooping binding table.

## Step 7

* Verify the DHCP snooping feature setting by displaying the IP DHCP snooping binding table on S1 and S2. 

<details>
  <summary>Answer</summary>

  ```
  S1#show ip dhcp snooping binding

S2#show ip dhcp snooping binding
  ```
</details>

# Task 3: Configuring OSPF Authentication

## Step 1

* Configure OSPF MD5 authentication on the serial router interfaces of all three routers, using Panda as the pre-shared key

<details>
  <summary>Answer</summary>

  ```
  R1:

R1>enable
R1#configure terminal
R1(config)#interface serial 0/0/0
R1(config-if)#ip ospf message-digest-key 1 md5 Panda
R1(config-if)#ip ospf authentication message
R1(config-if)#exit
R1(config)#interface serial 0/0/1
R1(config-if)#ip ospf message-digest-key 1 md5 Panda
R1(config-if)#ip ospf authentication message
R1(config-if)#exit

R2:

R2>enable
R2#configure terminal
R2(config)#interface serial 0/0/0
R2(config-if)#ip ospf message-digest-key 1 md5 Panda
R2(config-if)#ip ospf authentication message
R2(config-if)#exit
R2(config)#interface serial 0/0/1
R2(config-if)#ip ospf message-digest-key 1 md5 Panda
R2(config-if)#ip ospf authentication message
R2(config-if)#exit

R3:

R3>enable
R3#configure terminal
R3(config)#interface serial 0/0/0
R3(config-if)#ip ospf message-digest-key 1 md5 Panda
R3(config-if)#ip ospf authentication message
R3(config-if)#exit
R3(config)#interface serial 0/0/1
R3(config-if)#ip ospf message-digest-key 1 md5 Panda
R3(config-if)#ip ospf authentication message
R3(config-if)#exit
  ```
</details>

## Step 2

* Display the OSPF neighbors table on each router to verify that the authentication process was successful. To verify that ID authentication is enabled, you can also use the show ip ospf interface <interface-id> command.

<details>
  <summary>Answer</summary>

  ```
  R1(config)#exit
R1#show ip ospf neighbor

R2(config)#exit
R2#show ip ospf neighbor

R3(config)#exit
R3#show ip ospf neighbor
  ```
</details>