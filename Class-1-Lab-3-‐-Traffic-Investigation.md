# Task 1: Locate the Attacker

## Step 1

* Open the pcapng file attack.pcapng using Wireshark.
* Which protocol was used in the attack?
* What is the number of the packet at which the attack began?
* Hint: You can use “Follow TCP Stream” to help with the analysis.

<details>
  <summary>Answer</summary>

  ```
  The protocol under attack was FTP.
  The attack began with packet #148
  ```
</details>

## Step 2

* Which user was under attack?
* What is the number of the packet that supports your answer?

<details>
  <summary>Answer</summary>

  ```
  The user under attack was janed
  The first packet that asked for janed’s password was 254. 
  ```
</details>

## Step 3

* What was the attacker’s source IP?

<details>
  <summary>Answer</summary>

  ```
  212.179.252.98
  ```
</details>

## Step 4

* Did the attack succeed?

<details>
  <summary>Answer</summary>

  ```
  No, no packet indicates that the attacker successfully logged in to the FTP.
  ```
</details>

# Task 2: Secure the Architecture

## Step 1

* Can you think of another good layer of security to prevent a brute-force attack?

<details>
  <summary>Answer</summary>

  ```
  An MFA or Multi-Factor Authentication is a great mitigation tactic for brute-force
  ```
</details>