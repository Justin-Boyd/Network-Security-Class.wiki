# Task 1: Verify Connectivity and Configure SSH

## Step 1 

Examine the topology and familiarize yourself with the existing settings by using show ip interface brief on switches and the router, then by using the ipconfig command on the PCs.

## Step 2

Verify connectivity among all devices. Remember, all devices that operate on the data link layer can be verified.

```
From PC1, ping all other devices, including computers, switches, and R1.
All pings should be successful.
```

## Step 3

On S1, create a local user account with the following details:
* Username: localadmin
* Password: letmein
Note: This user will be used as a failover in case the AAA server is unavailable

```
enable
configure terminal
username localadmin password letmein
```

## Step 4

Encrypt all plain text passwords on the devices.

```
service password-encryption
```

## Step 5

Set the S1 domain name to cyber.local and enable SSH (1024 key length).
Note: Do not configure the VTY lines since you will enable AAA on them later

```
ip domain-name Cyberpro.com
crypto key generate rsa
```

## Step 6

Repeat steps 3–5 on S2, S3, and R1.

# Task 2: Set Up the AAA Server

## Step 1

Click the AAA server, click the Services tab, and enable the AAA service

## Step 2

Create a client device account for each network device as follows:
* Client name: Set the device hostname.
* Client IP: Set the device IP address.
* Server types: RADIUS for switches; TACACS+ for R1
* Key: c!sc0 (This key will be configured on the devices in the next part.)

```
R1 - 10.3.0.1
S1 - 10.1.0.25
S2 - 10.2.0.25
S3 - 10.3.0.25
```

## Step 3

Add four user accounts with the following credentials:
* Username: ted Password: 1111
* Username: robin Password: 2222
* Username: lily Password: 3333
* Username: marshall Password: 4444

# Task 3: Enable AAA on Network Devices

## Step 1

On S1, enable AAA

```
aaa new-model
```

## Step 2

Set the RADIUS server IP address and key (refer to step 2 in the previous task).

```
radius-server host 10.3.0.150 key c!sc0
```

## Step 3

For backup purposes, configure AAA authentication on all device lines (VTY and console), using RADIUS as the primary method and local as the secondary method. (This is in the event the AAA server is unreachable; otherwise, the user will be locked out of the device.)
Hint: Use keyword default.

```
aaa authentication login default group radius local
```

## Step 4

For backup purposes, configure AAA authentication for privileged EXEC mode (enable), using RADIUS as the primary method and local as the secondary method. 

```
aaa authentication enable default group radius local
```

## Step 5

Repeat steps 1–4 on S2 and S3.

## Step 6

On R1, enable AAA.

```
aaa new-model
```

## Step 7

Set the TACACS+ server IP address and key (refer to step 2 in the previous task).

```
tacacs-server host 10.3.0.150 key c!sc0
```

## Step 8

For backup purposes, configure AAA authentication on all device lines (VTY and console), using TACACS+ as the primary method and local as the secondary method.
Hint: Use keyword default.

```
aaa authentication login default group tacacs+ local
```

## Step 9

For backup purposes, configure AAA authentication for privileged EXEC mode (enable), using TACACS+ as the primary method and local as the secondary method. 

```
aaa authentication enable default group tacacs+ local
exit
```

# Task 4: Verify AAA Configuration

## Step 1

On all devices, run the show running-config command to verify all settings.

```
show running-config
```

## Step 2

Save the configuration and reload all devices.

```
copy run start
reload
```

## Step 3

After the device boots up, the system will prompt you to enter a username and password. For each device, enter the credentials as follows:
* S1: ted
* S2: robin
Tip: The AAA process can take some time, so use the fast-forward feature to speed up the process.

## Step 4

From PC1, open an SSH session to R1 using the lily (user) credentials. From PC2, open an SSH session to S3 using the marshall (user) credentials.

```
ssh -l ryan 10.3.0.25
2222
```