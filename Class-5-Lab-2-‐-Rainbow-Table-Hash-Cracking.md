# Step 1

* Create a Kali VM

# Step 2

* Install RainbowCrack using the apt install rainbowcrack command

# Step 3

* Create a six-number rainbow table of md5 using the following command structure: rtgen md5 numeric 1 6 0 1000 4000 0

<details>
  <summary>Answer</summary>

  ```
  rtgen: The binary used for rainbow table creation
md5: The hash type
numeric: The character set to be used, which in this case is numbers
1: The minimum length of the password
6: The maximum length of the password
0: The reduction function that maps hashed values to plain text values
1000: The length of the chain to generate
4000: The number of chains to generate
0: How many files the rainbow table will be divided into (in this case, 1)
  ```
</details>

# Step 4

* Sort the rainbow table using the rtsort command.

</details>

# Step 5

* Crack the hash using the rcrack tool
  * Hash to crack - 74765968c67007219b197f4d9aafb4e2

<details>
  <summary>Answer</summary>

  ```
  To crack the hash, run the following command in the terminal: rcrack . -h [hash]
The result should be 9952.
  ```
</details>