# Task 1

## Step 1

* Drag and drop** NM34_x64.exe** and Suspicious.exe to your Windows 10 machine.
* Open **Network Monitor** on your Windows 10 machine using the provided **NM34_x64.exe** file.
* Troubleshooting: If an error occurs, download and install NET Framework 4.5 from the following link:
  * [https://www.microsoft.com/en-us/download/details.aspx?id=30653](https://www.microsoft.com/en-us/download/details.aspx?id=30653)

## Step 2

* Run Network Monitor as admin. In the **Start Page** tab, click **Create New capture tab**. In the **Capture#** tab, click **Start** to begin capturing traffic. Then run the **Suspicious.exe** file.
* Note: Make sure you are using the correct network adapter in the bottom pane of the **Start Page** tab.

## Step 3

* Wait 60 seconds, and stop the monitoring. Observe what the suspicious file does.
* Conclusion: You can explore the **Suspicius.exe** file and check what it does. Watch the frame summary. The **Suspicious.exe** process connects to an FTP server with the user name ‘demo’ and password ‘password.’