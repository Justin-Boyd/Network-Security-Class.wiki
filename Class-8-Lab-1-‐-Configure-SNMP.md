# Task 1: Configure SNMP Agents on All Devices

## Step 1

* In R1, enable SNMPv2 and the community string as follows:
  * Read-Only(ro): p@nd@
  * Read-Write(rw): ko@l@

```
R1>enable
R1#configure terminal
R1(config)#snmp-server community p@nd@ ro
R1(config)#snmp-server community ko@l@ rw
R1(config)#exit
```

## Step 2

* Verify the SNMP settings.

```
R1#show running-config | include community
```

# Task 2: Configure the SNMP Manager

## Step 1

* In the Admin PC, go to the desktop and click the MIB Browser icon

## Step 2

* Click Advanced at the top left corner, and enter the following details:
  * Address: R1 IP address
  * Port: 161 (SNMP default port)
  * Read Community: p@nd@
  * Write Community: ko@l@
  * SNMP version: 3

* **Note**: The information above allows the remote management only of R1. To control each switch, you must enter the relevant IP address. If you don’t know the R1 IP address, run the following command in the console: **# show ip interface brief**

## Step 3

* Expand the **router_std MIBs** tree to **System**, and a list of Object IDs (OIDs) will appear. Each OID represents a specific component or setting, such as a device name or IP on an interface.

## Step 4

* Display setting values as follows:
  * Expand the **System** sub-tree to **.sysName**
  * In the Operations field, click the drop-down list and select Get.
  * Click Go, and the information will be displayed.
* **sysName** represents the router’s hostname.

## Step 5

* After viewing the hostname, you can change it.
  * In the Operations field, click the drop-down list and select **Set**.
  * Enter the new hostname in the Value field in the window that opens—for example, **R1GW**
  * In the **Data Type** field, select **OctetString**.
  * Click **OK**.
  * Click **GO**.

## Step 6

* Go to R1 and verify that the hostname is now R1GW.