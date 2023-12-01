# Cryptography Concepts

* What is it?
  * Cryptography is a branch of mathematics that is employed to ensure secure communication.
* When a user configures a password on a Windows 10 computer, the OS stores it locally with its hash.

## Cryptographic Methods

```mermaid
flowchart LR

A(Secret Writing) --> B(Hiding)
A --> C(Obfuscation)
C --> E(Switching)
C --> D(Transportation)
E --> F(Word Switching)
E --> G(Letter Switching)
G --> H(Symmetric Cipher)
G --> I(Asymmetric Switching)
```

* Cryptography can be implemented in many ways, as shown in the diagram.

## Method Descriptions

* Hiding 
  * Hiding a message so that it cannot be revealed
* Obfuscation 
  * Scrambling text to make it unreadable
* Transposition 
  * Changing the order of letters
* Switching 
  * Replacing letters with other letters or replacing words with other words
* Symmetric 
  * One key for both encryption and decryption
* Asymmetric 
  * One key for encryption, another for decryption

## Main Techniques

* **Encoding**
* **Hashing**
* **Symmetric Cipher**
* **Asymmetric Cipher**
* Technologies make use of these techniques to conceal important data

## Encoding

* **Encoding Purpose**
  * Encoding is done to transform data from one system format into a format that can be sent to a different system and still be properly used.

* **Character Encoding**
  * This refers to a method of representing a set of characters with another group of characters.

## Encoding Methods

* Base64
* Base32
* ASCII-Hex
* Morse Code

## Base64 Encoding

* Convert
  * Convert ASCII to binary
* Combine
  * Combine the binary values
* Divide
  * Divide the binary into groups of 6 bits.
* Match
  * Match the correct letter from a common table.
* Padding
  * If necessary, add padding.

## Base64 Charset Table

![Base64 Charset Table](https://github.com/Justin-Boyd/Network-Security-Class/blob/main/Base64%20Charset%20Table.png)

* Since a 6-bit sequence yields 2^6=64 options, a Base64 conversion table has 64 values.

## Base64 Python

* Data can be encoded and decoded automatically using Python.
* The Base64 library contains encoding and decoding functions.
* Base64 encoding and decoding is a simple and straightforward process.

```
import base64
data = "This is text!“
# Standard Base64 Encoding
encodedBytes = base64.b64encode(data.encode("utf-8"))
encodedStr = str(encodedBytes, "utf-8")
print(encodedStr)
# Standard Base64 decoding
decodedBytes = base64.b64decode(encodedStr)
decodedStr = str(decodedBytes, "utf-8")
print(decodedStr)
-------------------------------------------------------------------------
Output:
VGhpcyBpcyB0ZXh0IQ==
This is text!
```

## Enigma Case Study

* The Enigma machine was a device designed to deliver encrypted information.
* The system’s security was based on settings that were changed daily. 
* The Enigma encryption was cracked in 1932 and again in 1941.

# Hash Algorithms

* **One-Way Function**
* Hash converts an input of any length to an output with a predetermined length.

* **Function Design**
* Any change in the input will cause a significant change in the output.

## Common Algorithms

* MD5 
  * 128-bit-length unique key
* SHA1 
  * 160-bit-length unique key
* SHA256 
  * 256-bit-length unique key
* SHA384 
  * 384-bit-length unique key
* SHA512 
  * 512-bit-length unique key
* NT Hash 
  * 128-bit-length unique key, a version of MD4

## Hashes in Technology

* LSASS
* Hash Tables
* Whitening Solutions
* Forensics
* Many technologies work with hashes for more capable functionality.

## Salt

* A salt is used to strengthen a password by adding a randomized string prior to hashing.
* This salt is stored in the database alongside the password.
* **Password + Salt**

## Pepper

* A pepper is like a salt. However, it is not stored in a database, and the same pepper is added to all passwords in a database before being hashed.

* **(Password + Salt) + Pepper**

## Rainbow Table

* Used for hash cracking
* Predefined list of hashes
* Saves time in Brute-Force attacks

# Encryption

* A means of hiding the actual content of a (plain text) message
* Converts the message to a sequence of incomprehensible characters
* Decryption is the method of restoring encrypted text back to its readable state.

## Symmetric & Asymmetric

* **Symmetric Cipher**
* Uses the same key to encrypt and decrypt the text

* **Asymmetric Cipher**
* Uses two keys, one for encryption and another for decryption

## Symmetric Ciphers

* XOR Cipher
* Caesar Cipher
* RC4
* 3DES
* AES

## Zigzag Cipher

![Zigzag Cipher](https://github.com/Justin-Boyd/Network-Security-Class/blob/main/Zigzag%20Cipher.png)

* A zigzag cipher is an ancient method of encrypting messages.

## Cryptanalysis

* Analyzing patterns to study the hidden aspects of an encryption method
* The aim is to unlock the true contents of encrypted text, even when the cryptographic key is unknown.

## Letter Frequency

* The frequency of letters in text is a well -known method of cryptanalysis.
* The table below shows the frequency of English language letters in words.
* Using this table and pattern recognition, cryptanalysts can decode a cipher.

![Letter Frequency](https://github.com/Justin-Boyd/Network-Security-Class/blob/main/Letter%20Frequency.png)

# Digital Signatures & Certificates

## Web Certificates

* Secure Websites
  * Users are granted access to secure HTTPS websites via public certificates.
* The certificate guarantees integrity, encryption, and reliability.

## Diffie-Hellman Algorithm

* **Diffie-Hellman**
  * The first key-sharing protocol designed to solve the problem of key distribution

* **How It Works**
  * The protocol allows two computers to pass a key between them over an unsecured channel.

## Public Key Infrastructure

* **PKI**
  * A system for creating, storing, and distributing digital certificates

* **Digital Certificates**
  * A system that links a name with a public key, which is stored at a dedicated central location

![PKI](https://github.com/Justin-Boyd/Network-Security-Class/blob/main/Public%20Key%20Infrastructure.png)

* The illustration above shows the PKI certificate process and how its integrity is verified.

## SSL Handshake Flow

![SSL Handshake Flow](https://github.com/Justin-Boyd/Network-Security-Class/blob/main/SSL%20Handshake%20Flow%201.png)

* SSL is a protocol that encrypts traffic between a client and server.

![SSL Handshake Flow](https://github.com/Justin-Boyd/Network-Security-Class/blob/main/SSL%20Handshake%20Flow%202.png)

* SSL uses PKI, Diffie-Hellman, and symmetric encryption to ensure a more powerful encryption method.