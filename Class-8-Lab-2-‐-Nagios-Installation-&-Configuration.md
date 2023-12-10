# Task 1: Configure Windows 10 SNMP

## Step 1

* Ensure the Windows 10 machine is on NAT and start the machine.

## Step 2

* Press **Winkey + R** and enter **ncpa.cpl** to open **Network Connections**.

## Step 3

* Double-check the network adapter to make sure the IPv4 properties are set to obtain addresses automatically.

## Step 4

* Click the Windows icon and go to settings to install SNMP in Windows through the **Apps** option.

## Step 5

* Select **Optional features**, click **Add a feature**, and search for SNMP to install.

## Step 6

* Once the installation is complete, go to the **SNMP Server** service community read-write permissions to accept packets from any host, press **Winkey + R**, and type **services.msc**.

## Step 7

* In the Services window that appears, find **SNMP Service** and double-click it.

## Step 8

* In the window that appears, go to the **Log On** tab and select **Allow service to interact with desktop**.

## Step 9

* Go to the **Agent** tab. Enter **Johnd** for the contact, enter **Office** for the location, and select all the options for **Service**.

## Step 10

* In the **Traps** tab, enter the community passphrase **SNMPcommunityPASS**.

## Step 11

* Go to the **Security** tab and select **Send authentication trap**. Under **Accepted community names**, click **Add…**, assign read-write permissions, name it **SNMPcommunityPASS**, and click **Add**.

## Step 12

* Select **Accept SNMP packets from any host**.

## Step 13

* Press **Winkey + R** and type **firewall.cpl**.

## Step 14

* In the window that appears, click **Turn Windows Firewall on or off**.

## Step 15

* In both fields, select **Turn off Windows Firewall (not recommended)**.

## Step 16

* Change the NIC of the Windows 10 machine as follows: Open the **VirtualBox** main menu, right-click the host, go to **Settings > Network > Attached To**:, and select **Host-only Adapter**.

# Task 2: Import and Configure Nagios

## Step 1

* Download the Nagios OVA and double-click it to import Nagios to VirtualBox

## Step 2

* It should open a VirtualBox window that imports the machine. Change the name to **Nagios XI** and the **Machine Base Folder** to whatever you want. Click **Next** and wait until the process ends.

## Step 3

* Change the NIC to use **Host-only adapter** and start the machine. Repeat the first step of Lab Task 1 above, but this time use it on the Nagios machine. When done, start the machine.

## Step 4

* Check the IP of the Nagios machine and enter the web interface via Windows 10. The splash screen shows the IP address of the web interface.

## Step 5

* In Windows 10, enter the interface, confirm that you understand the website does not have a certificate, and click **Access Nagios XI**.

## Step 6

* Configure the interface with default settings and change the admin password to **Aa123456!** Then click **Finish Install**.

## Step 7

* If everything is set correctly, you should see the window below. Click **Login to Nagios XI**.

## Step 8

* Log in to Nagios XI with the credentials you configured in the previous step.

## Step 9

* Accept the license agreement and click **Submit**.

## Step 10

* In the **Navigation** menu at the top, click **Configure**. In the submenu, click **Configuration Wizards**. Search for **SNMP** and click **Windows SNMP**.

## Step 11

* In the window that appears, enter the IP address of the Windows 10 machine and the community string defined in the previous lab task (SNMPcommunityPASS).
* Note: The IP of your Windows 10 VM may be different from the one in the screenshots below. Check it by using **ipconfig** in the CMD.

## Step 12

* Add the required service and process from the list. (Make sure all processes and services are running before you add it, or you will not be able to find it.)

## Step 13

* Set **Monitor the host…** to every 1 minute and click **Finish**. A message notifying you of a successful configuration should appear.

## Step 14

* In the **Navigation** dropdown menu, select **Home**. In the next window, select **Service Status** and check all the services you chose to monitor. You should see that everything is working