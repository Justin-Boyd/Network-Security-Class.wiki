# Task 1: Extract a File

## Step 1

* Drag and drop **Extracting files.pcap** and **NetworkMiner_2-4.zip** into the Windows 10 VM.

## Step 2

* Open **Extracting files.pcap** with Wireshark, extract the .docx file from the **HTTP** traffic using the automatic method (as displayed) and save it to the desktop.

## Step 3

* Try to open the file. Did you succeed?
* Note: If the file is corrupted, the download was not performed correctly.

# Task 2

## Step 1

* Work with the **Extracting files.pcap** file again in Wireshark, and use the TCP stream to search for the magic number of **%PDF** by right-clicking a packet and selecting Follow > TCP Steam.
* Tip: You will find it in stream number 5.

## Step 2

* Change the content to raw data by clicking on **Show and save data as**, and changing it to **Raw**. Save the file to the desktop.

## Step 3

* Try to open the file in a PDF reader. Did you succeed?

# Task 3

## Step 1

* Move the **NetworkMiner_2-4.zip** file to your Windows 10 VM, and extract it

## Step 2

* Open the **Extracting files.pcapng** in Wireshark, and save it to a pcap file using the Wireshark/tcpdump file type (this is the life hack of how to use it pcapng files in Network Miner). Rename the file **Extracting files for NM.pcap**.

## Step 3

* Run NetworkMiner.exe. (If it asks to download and run a newer version of **NET Framework**, allow it.) Drag and drop **Extracting files.pcap** to Network Miner

## Step 4

* Go to the **Files** tab. Can you see both files that you downloaded from Wireshark?
* Right-click the file for an additional menu.