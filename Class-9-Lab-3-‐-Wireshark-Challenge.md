# Task 1: Investigate Anns.pcap

## Step 1

* Open Wireshark. Go to the File drop-down menu and click **Open**, then select the **Anns.pcap** file and click **Open**.

## Step 2

* The Wireshark should display the pcap file.

## Step 3

* Review the pcap file to look for any suspicious activity reported by the tier 1 analyst. Hint: use Statistics and Protocol Hierarchy.
* Under the Protocol Hierarchy, looking at the TCP; there is a lot of activity. Right-click on the TCP, hover over **Apply as Filter**, and click on **Selected** to minimize the noise of other protocols.

## Step 4

* The activity is still a bit high and needs to be narrowed down. Look at the conversations between addresses to get an idea of what is going on

## Step 5

* Apply the filter to each of the different IP addresses with bytes and longer durations to help find the suspicious activity.
* As each piece is filtered and searched, you should focus on IP addresses **192.168.1.158** and **64.12.24.50**. You can filter these by using IP.addr==192.168.1.158 && IP.addr==64.12.24.50.

# Task 2: Questions

## Step 1

* Look at the communication between the two IP addresses. What is the username of Ann's friend? Also, what is the content of the first message between the two?

<details>
  <summary>Answer</summary>

  ```
  Answer 1: Sec558user1
Answer 2: “Here's the secret recipe... I just downloaded it from the file server. Just copy it to a thumb drive, and you're good to go >:-)”
  ```
</details>

## Step 2

* What document was sent over the chat?

<details>
  <summary>Answer</summary>

  ```
  recipte.docx
  ```
</details>

## Step 3

* What was the plan for the document?

<details>
  <summary>Answer</summary>

  ```
  To sell the recipe 
  ```
</details>

## Step 4

* Where was Ann headed, and what was her motive?

<details>
  <summary>Answer</summary>

  ```
  Hawaii and the motive was to make quick cash with the Sec558User1
  ```
</details>

## Step 5

* Now that you have found evidence of what has been happening, make sure to report your findings to your CISO.

#  What did you learn?

* The use of Statistics and Protocol Hierarchy in Wireshark
* The importance of analyzing packets and bytes in Wireshark
* How to filter selected items
* How to identify conversations between IP addresses
* How to search the narrowed-down data to find important information