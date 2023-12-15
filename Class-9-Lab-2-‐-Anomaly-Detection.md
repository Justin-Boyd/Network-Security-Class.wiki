# Task 1: Run Services and Configure Port Forwarding

## Step 1

* Open the Windows 10 machine and open the XAMPP control panel.

## Step 2

* Start the web server (Apache) and the file transfer server (FileZilla).

## Step 3

* Make sure the port forwarding configured in **NS-06-L3** is still configured and working. To check it, access the pfSense web portal via the Windows 10 VM, open the pfSense webpage, and navigate to **Firewall > NAT > Port Forwarding**.
* **Note**: It should forward port 8080.

## Step 4

* Create a new port forwarding rule for FTP. To do so, go to **Firewall > NAT > Port Forward**, and click **Add** to create a new rule

## Step 5

* Configure it as shown in the window below and click **Save**.

## Step 6

* Click **Apply Changes** after saving the configuration.

# Task 2: FTP Traffic Detection

## Step 1

* Navigate to **Services > Suricata**.

## Step 2

* Click the pencil icon to edit the existing WAN rule.

## Step 3

* Navigate to **WAN Rules** and change the category to **custom.rules**.

## Step 4

* In the rule definition, paste the following text and click **Save**:
* **alert tcp any any -> any [20,21] (msg:"SURICATA TCP port 21 but not FTP"; flow:to_server; app-layer-protocol:!ftp; sid:2271009; rev:1;)**
* **Note**: This rule monitors connections from any IP and port to any IP and port 21, and alerts when the traffic is not regular FTP.

## Step 5

* Navigate to **Status > Services** and restart Suricata.

# Task 3: FTP Rule Testing

## Step 1

* Start the Kali VM and ping Kali from pfSense to verify connectivity.

## Step 2

* Establish a connection from the Kali machine to the FTP server (FileZilla) via Telnet. Use the following command in the terminal: telnet **[pfSense WAN IP] 21**

## Step 3

* Execute multiple commands to invoke the alert in Suricata. Use the **help** command three times to provide enough traffic for Suricata’s alert.

## Step 4

* In the pfSense web portal, go to **Services > Suricata > Alerts**, review the logs, and find the FTP custom rule alert you configured.

# Task 4: HTTP Traffic Detection

## Step 1

* Configure Suricata to monitor the LAN interface. Go to **Services > Suricata > Interfaces** and click **Add**.

## Step 2

* Leave the default settings, scroll to the bottom, and click **Save**.

## Step 3

* Navigate to **LAN Rules** and select **custom.rules**. Add the following rule to detect HTTP traffic over any port other than 80:
* **alert tcp any any -> any ![80,8080] (msg:"SURICATA HTTP but not tcp port 80, 8080"; flow:to_server; app-layer-protocol:http; sid:2271001; rev:1;)**
* Then, click **Save**.

## Step 4

* Navigate to **Status > Services** and restart Suricata.

## Step 5

* Open the terminal in the Kali Linux machine and execute the command **python -m SimpleHTTPServer 5555** (Python 2) or **python3 -m http.server 5555** (Python 3) to open an HTTP server.

## Step 6

* In a web browser in the Windows 10 VM, access the HTTP server by entering the IP address and port of the Kali machine, using the format: **[IP address]:[port]**

## Step 7

* Navigate to the pfSense portal **Services > Suricata > Alerts**. On the **Alerts** page, select **LAN** in the **Instance to View** dropdown menu and review the items until you find the relevant alert.