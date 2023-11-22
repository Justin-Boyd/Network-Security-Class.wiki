# Task 1: Verify Connectivity

## Step 1

Examine the topology and familiarize yourself with the existing settings.

```
Run show ip interface brief on all switches and routers to view the IP settings.
Next, run ipconfig on all computers to view the IP settings
```

## Step 2

Verify connectivity among all devices. Remember, all devices that operate on the data link layer can be verified.

```
From PC1, ping all other devices, including computers, switches, and R1. All pings should be successful.
```

# Task 2: Set Up the RADIUS Server

## Step 1

Select the RADIUS server and then click the Services tab. Enable the AAA service.

## Step 2

In the Services tab, enable the RADIUS EAP feature.

## Step 3

Create a client device account for S1 and S2 via the AAA tab in Services, as follows:
Note: S1 and S2 will be the authenticator devices for Offices 1 and 2.
* Client Name: Set the device host name.
* Client IP: Set the device IP address.
* Server Types: RADIUS
* Key (Secret): c!sc0 (This key will be configured for devices in the next part.)

## Step 4

Add the four user accounts of Offices 1 and 2 with the following credentials:
* Username: ted, Password: 1111
* Username: robin, Password: 2222
* Username: lily, Password: 3333
* Username: marshall, Password: 4444

# Task 3: Configure 802.1X on S1 & S2

## Step 1

On S1, enable AAA.

```
enable
configure terminal
aaa new-model
```

## Step 2

Set the RADIUS server IP address and key (refer to Step 2 in the previous task).

```
radius-server host 10.3.0.150 key c!sc0
```

## Step 3

Configure AAA for 802.1X and set the RADIUS server as the destination of authentication requests.

```
aaa authentication dot1x default group radius
```

## Step 4

Enable 802.1X globally on S1

```
dot1x system-auth-control
```

## Step 5

To enable 802.1X on specific interfaces, we must first set interfaces Fa0/1 and Fa0/2 to access mode.
Requirement: A port must be set as access or trunk to enable 802.1x.

```
interface range fastEthernet 0/1-2
switchport mode access
```

## Step 6

Enable 802.1X (default parameters) on interfaces connected to the Office PCs (Fa0/1 and Fa0/2).

```
authentication port-control auto
dot1x pae authenticator
exit
```

## Step 7

Repeat Steps 1–6 on S2.

# Task 4: Verify Settings & Authenticate the PCs

## Step 1

On S1 and S2, run the show running-config command to verify all settings

```
show running-config
```

## Step 2

Save the configuration, reload, and wait until S1 and S2 are booted.
Hint: Fast forward the time in Packet Tracer to save time

```
copy running-config startup-config
reload
```

## Step 3

From PC1, try to ping the default gateway or the RADIUS server. The ping should fail.

## Step 4

Select PC1, click the Desktop tab, find the IP Configuration icon, and click it.
At the bottom of the window:
* Enable 802.1X security.
* Enter ted’s username and password (refer to Step 4 in Task 2).
* Wait for the orange light to turn green.
Tip: The 802.1X process can take some time, so use the fast-forward feature to speed up the process.

## Step 5

After RADIUS authenticates ted’s PC, ping the default gateway or RADIUS server.

## Step 6

For the remaining PCs in the office, enter the credentials as follows:
* PC2: robin
* PC3: lily
* PC4: marshall
Note: After this step, the PC’s ports will be colored green.

## Step 7

To verify all PCs have access, from PC1, ping all other PCs. All pings should be successful.