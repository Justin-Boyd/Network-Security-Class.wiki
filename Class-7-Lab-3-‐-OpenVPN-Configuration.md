# Task 1: Download Configuration Files

## Step 1

* In the Kali VM, open your browser and go to [https://whatismyip.com/](https://whatismyip.com/) to check your current public IP address.

## Step 2

* Go to [https://www.vpnbook.com/freevpn](https://www.vpnbook.com/freevpn), click **US1 OpenVPN Certificate Bundle**, and download the configuration file.

## Step 3

* Note the username and password at the bottom of the page.

# Task 2: Configure VPN Connection

## Step 1

* Open the terminal and navigate to the **Downloads** folder using the **cd** command.

## Step 2

* Unzip the file using the **unzip** command.

## Step 3

* Use the **openvpn --config vpnbook-us1-tcp443.ovpn** command and enter the username and password from the VPNBook site.

## Step 4

* Make sure you receive the “Sequence Completed” message.

## Step 5

* Verify that your public IP address changed by searching in Google for the phrase “what is my ip.”