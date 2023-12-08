# Task 1: Verify OVA Configuration

## Step 1

* Import the Windows Server 2012 VM from the OVA file **NS-07.ova** by doubleclicking the OVA

## Step 2

* Make sure to deselect the USB Controller and click **Import**.

## Step 3

* Run the Windows Server 2012 machine and log in with the following:
  * Username: Administrator
  * Password: Aa123456

## Step 4

* Open the Run window using the shortcut **Winkey+r** and then type **cmd**

## Step 5

* In the command prompt, run the **ipconfig** command to check if the IP is **192.168.143.123**.

## Step 6

* In VirtualBox, change the adapter configuration to an **internal network** with the name **NS-07** for both Windows 10 (that you used in previous modules) and server 2012.

## Step 7

* Run the Windows 10 VM and log in to the system. Set its static IP to **192.168.143.124**.

## Step 8

* Check the connection between the Windows Server 2012 and Windows 10 machines by pinging the Windows Server machine

# Task 2: Routing & Remote Access Service Configuration

## Step 1

* Log in to the Windows Server 2012 machine.

## Step 2

* Click the Windows menu icon, and then click **Server Manager**.

## Step 3

* At the top of the window, click **Manage** and select **Add Roles and Features** to install the **Remote Access** service. When required, select **DirectAccess and VPN (RAS)** and **Routing**.

## Step 4

* In the installation wizard, click **Next**.

## Step 5

* Click **Role-based or feature-based installation** and then **Next**.

## Step 6

* In the **Server Selection** section, click **Select a server from the server pool** and **Next**.

## Step 7

* In the **Server Roles** section, click **Remote Access** and **Next**.

## Step 8

* In the **Features** section, click **Next**.

## Step 9

* In the **Remote Access** section, click **Next**.

## Step 10

* In the **Role Services** tab, select **DirectAccess and VPN (RAS)** and Routing, and click **Add Features**.

## Step 11

* In the **Confirmation** tab, select **Restart the destination server automatically if required** and click **Yes** in the pop-up window. Then click **Install**.

## Step 12

* Wait for the installation process to end, and then click **Close**.

# Task 3: Add a PPTP VPN Connection

## Step 1

* In the Windows server machine, open the Server Manager **Tools**, and select **Routing and Remote Access**.

## Step 2

* Right-click the server name in the window that opens and select **Configure and Enable Routing and Remote Access**.

## Step 3

* In the **Server Setup Wizard**, click **Next**.

## Step 4

* Select **Custom configuration** and click **Next**.

## Step 5

* Select **VPN access** and click **Next**. Complete the setup by clicking **Finish**.

## Step 6

* After you complete the setup, a pop-up will appear asking to start the **Routing and Remote Access Service**. Click **Start service**.

## Step 7

* Go to the server manager and select **Tools**. Open **Routing and Remote Access**, right-click the server name, and click **Properties**.

## Step 8

* Click the **IPv4** tab,select **Static address pool**, and click **Add** for the IP address range:
  * Start address: **10.10.10.1**
  * End address: **10.10.10.100**
* Click **OK** to apply the range.
* **Note**: A static address pool is used because there is no DHCP server. The address you got from the VPN will come from here

## Step 9

* In the Windows 10 machine, search for “VPN settings”.

## Step 10

* Add a new VPN connection.

## Step 11

* Enter the following information and click Save:
  * VPN provider: Windows (built-in)
  * Connection name: VPN-PPTP
  * Server name or address: **192.168.143.123**
  * VPN type: Point to Point Tunneling Protocol
  * Type of sign-in info: User name and password
  * User name: Administrator
  * Password: Aa123456

## Step 12

* Click the **VPN-PPTP** and then click **Connect**. Note the “Connected” message

## Step 13

* Check your IP by running **ipconfig** on the Windows 10 machine. If everything was done correctly, the IP will be **10.10.10.x**.