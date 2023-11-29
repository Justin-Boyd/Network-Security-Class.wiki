# Task 1: Configuring VLANs and Trunks

**Perform the following steps on S1 and S2:**

## Step 1

* Create and configure 3 VLANs as follows:
* VLAN 10: Management
* VLAN 20: Sales
* VLAN 30: HR

<details>
  <summary>Answer</summary>

  ```
  S1>enable
  S1#Configure terminal
  S1(config)#vlan 10
  S1(config-vlan)#name management
  S1(config-vlan)#exit
  S1(config)#vlan 20
  S1(config-vlan)#name sales
  S1(config-vlan)#exit
  S1(config)#vlan 30
  S1(config-vlan)#name HR
  S1(config-vlan)#exit

  S2>enable
  S2#Configure terminal
  S2(config)#vlan 10
  S2(config-vlan)#name management
  S2(config-vlan)#exit
  S2(config)#vlan 20
  S2(config-vlan)#name sales
  S2(config-vlan)#exit
  S2(config)#vlan 30
  S2(config-vlan)#name HR
  S2(config-vlan)#exit
  ```
</details>

## Step 2

* Set the ports to access mode and assign VLANs as follows:
* VLAN 10: Fastethernet 0/1
* VLAN 20: Fastethernet 0/2
* VLAN 30: Fastethernet 0/3

<details>
  <summary>Answer</summary>

  ```
  S1>enable
  S1#configure terminal
  S1(config)#interface fastethernet 0/1
  S1(config-if)#switchport mode access
  S1(config-if)#switchport access vlan 10
  S1(config-if)#exit
S1(config)#interface fastethernet 0/2
S1(config-if)#switchport mode access
S1(config-if)#switchport access vlan 20
S1(config-if)#exit
S1(config)#interface fastethernet 0/3
S1(config-if)#switchport mode access
S1(config-if)#switchport access vlan 30
S1(config-if)#exit

S2>enable
S2#configure terminal
S2(config)#interface fastethernet 0/1
S2(config-if)#switchport mode access
S1(config-if)#switchport access vlan 10
S2(config-if)#exit
S2(config)#interface fastethernet 0/2
S2(config-if)#switchport mode access
S1(config-if)#switchport access vlan 20
S2(config-if)#exit
S2(config)#interface fastethernet 0/3
S2(config-if)#switchport mode access
S1(config-if)#switchport access vlan 30
S2(config-if)#exit
  ```
</details>

## Step 3

* Manually configure a trunk connection between S1 and S2

<details>
  <summary>Answer</summary>

  ```
  S1(config)#interface gigabitethernet 0/1
S1(config-if)#switchport mode trunk
S1(config-if)#exit
S1(config)#exit


S2(config)#interface gigabitethernet 0/1
S2(config-if)#switchport mode trunk
S2(config-if)#exit
S2(config)#exit
  ```
</details>

## Step 4

* Verify VLAN and trunk configuration using the appropriate show commands

<details>
  <summary>Answer</summary>

  ```
  S1>enable
S1#show vlan brief

S2>enable
S2#show vlan brief
  ```
</details>

## Step 5

* Disable Dynamic Trunking Protocol (DTP) negotiation on ports connected to end devices.

<details>
  <summary>Answer</summary>

  ```
  S1#configure terminal
S1(config)#interface range fastethernet 0/1-3
S1(config-if-range)#switchport nonegotiate
S1(config-if-range)#exit
S1(config)#exit

S2#configure terminal
S2(config)#interface range fastethernet 0/1-3
S2(config-if-range)#switchport nonegotiate
S2(config-if-range)#exit
S2(config)#exit
  ```
</details>

## Step 6

* Verify that DTP is not active

<details>
  <summary>Answer</summary>

  ```
  S1#show interfaces switchport

S2#show interfaces switchport
  ```
</details>

## Step 7

* On S1 and S2, create a new VLAN ID 100 named Native and configure it as the native VLAN between them.
* Note: Because only one side is configured, a native VLAN mismatch error will occur. The native VLAN must be identical on both sides of the trunk link

<details>
  <summary>Answer</summary>

  ```
  S1#configure terminal
S1(config)#vlan 100
S1(config-vlan)#name native
S1(config-vlan)#exit
S1(config)#interface Gigabitethernet 0/1
S1(config-if)#switchport trunk native vlan 100
S1(config-if)#exit

S2#configure terminal
S2(config)#vlan 100
S2(config-vlan)#name native
S2(config-vlan)#exit
S2(config)#interface Gigabitethernet 0/1
S2(config-if)#switchport trunk native vlan 100
S2(config-if)#exit
  ```
</details>

## Step 8

* Verify the trunk and native VLAN settings.

<details>
  <summary>Answer</summary>

  ```
  S1(config)#do show interface trunk

S2(config)#do show interface trunk
  ```
</details>


# Task 2: Configuring Port Security

## Step 1

* On both switches, enable port security on all ports connected to end devices and set the violation mode to Restrict (PCs). Set the method to Sticky (in Packet Tracer, send a ping for the sticky method to set the address automatically).

<details>
  <summary>Answer</summary>

  ```
  S1>enable
S1#Configure terminal
S1(config)#interface range fastEthernet 0/1-3
S1(config-if-range)#switchport port-security
S1(config-if-range)#switchport port-security violation restrict
S1(config-if-range)#switchport port-security mac-address sticky
S1(config-if-range)#exit
S1(config)#exit

S2>enable
S2#Configure terminal
S2(config)# interface range fastEthernet 0/1-3
S2(config-if-range)#switchport port-security
S2(config-if-range)#switchport port-security violation restrict
S2(config-if-range)#switchport port-security mac-address sticky
S2(config-if-range)#exit
S2(config)#exit
  ```
</details>

## Step 2

* Send a ping from each device to another device on the same VLAN.
* Note: If you don't remember which device is connected to which VLAN, refer to step 4 in task 1, or use the show vlan brief command.

## Step 3

* Verify port security settings on all connected interfaces (interface level) in each switch.

<details>
  <summary>Answer</summary>

  ```
  S1#show port-security

S2#show port-security
  ```
</details>