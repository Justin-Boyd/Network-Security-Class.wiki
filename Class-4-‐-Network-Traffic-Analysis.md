# Advanced Wireshark

## Wireshark Recap

* Cross-platform and open-source software
* Gathers and parses network traffic
* Uses “Npcap” driver on Windows
* Exports and imports network traffic files

## Capture Filters

* Predefined filters that can be used before capturing traffic
* Cannot be modified during the capture
* Limited as compared with display filters
* Using capture filters can reduce the size of raw packet captures

## Packet Comments

* Comments can be used to attach a note to important packets.
* Comments are saved in the capture file for later use.
* To list all packets with comments, use **Expert Information**.

## Custom Columns

* Create personalized columns and modify existing ones.
* Set the name, type, and filters used for the column.
* Right-click packet data and choose **Apply as a column**.

## Advanced Filtering

* You can control display filters faster by adding queries as follows:
* **Apply as filter** uses the information as a filter without additional changes.
* **Prepare as filter** adds the information filter to the filter bar and allows you to modify it.

## Filter Operations

* Combine filters with logical operators.
* The **&&** filter can be used for packets that include **AND** statements.
* **||** displays packets that include **OR** statements.

## Searching for Strings

* Search for strings in all captured packets.
* Search for hex data for advanced purposes, such as to find file headers.

# Wireshark Statistics

* Provide a more enhanced overview of captured packets
* Show metadata information regarding HTTP requests, endpoints, resolved addresses, and more

## Conversations

* Show connections made from source to destination.
* Count how many bytes were transmitted from one host to another.
* Use **Name resolution** to watch domains.

## HTTP Statistics

* Provide a broader overview of HTTP connections, based on the host and URI
* Statistics for HTTP request types and response codes

## Protocol Hierarchy

* Hierarchical tree of all protocols found in the captured traffic
* Shows statistics about the protocols being used
* Filters can be applied from within the tree

# File Extraction

## Extracting Files

* Files can be extracted from captured traffic.
* May require manual search to be recognized
* File signatures appear at the beginning of a file’s metadata.

## File Signatures

* File signatures are also known as magic numbers and magic bytes
  * File Signature   |  File Type
  * JFIF        |  JPEG/JPG file
  * MZ         |  EXE/DLL file
  * PK         |  ZIP file
  * Rar!        |  RAR file
  * .PNG        |  PNG file
  * %PDF        |  PDF file

## Wireshark Extractions

* Wireshark can extract different types of files from network captures.
* It can extract files from five different protocols.

## Automatic Extractions

* Enables reassembly of files upon export
* Can export documents, images, executables, and other files transferred over the protocol.
* The list is automatically refreshed.

## Wireshark Protocol Extraction

* DICOM
* HTTP
* IMF
* SMB
* TFTP

## Manual Extraction

* Manual extraction is done for protocols that Wireshark does not handle, such as FTP.
* Use **TCP Stream** to get the entire stream of the file.
* Use **Save as...** for raw data, rather than ASCII.

# Network Miner

* Network Miner is an open-source NFAT tool for Windows.
* It can be used for simple file extraction from captured traffic.
* The free edition can extract only from PCAP files.

## Network Miner Features

* Parses and extracts images, files, and credentials
* Detects operating systems, sessions, host names, open ports, etc.
* Files are downloaded automatically to a specified folder

# Capturing Traffic

* To start capturing traffic using Network Miner, select an interface and click **Start**.
* Each host will appear with its connection details.
* It also opens pcap files for file extraction.

# Network Monitor

* Network Monitor is a tool made by Microsoft that monitors traffic to and from a computer.
* Unlike Wireshark, it shows which process made the connection and the connection’s target.

## Capture Features

* It can capture live traffic and identify the process that creates the traffic.
* It can also open and analyze pcap and pcapng files.

## Window Capture

* The window on the left displays the process.
* The window at the top shows applied filters.
* The window in the middle shows a summary of the frames.
* The windows at the bottom show frame details and hex values.