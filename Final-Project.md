# Requirements

* Virtualbox
* Lab VMs downloaded from Canvas
  * VM1 PFSense.ova
  * VM2 Kali.ova
  * VM3 Ubuntu.ova
  * VM4 Debian.ova

# Background

Welcome to the GoodCorp family! Congratulations on your new job!

Let's talk about what you will be doing as a security analyst. GoodCorp Inc. is currently experiencing serious network security challenges. For example, users can access resources they should not have access to, and some inbound traffic that should be blocked is still allowed. We also lack secure access to remote employees and need to heighten their understanding of what is going on.

Your new manager has assigned you to a position in the SOC. From now on, all security-related requests will be sent to you. Your mission is to manage the service and security tickets. You must organize the tasks, configure services, customize rules, and perform any security measures required to resolve detected issues.

Please keep in mind that, as a security analyst, you should make use of best practices and be prepared to provide evidence of your work and solutions.

We wish you the best of luck in your new role.

# Instructions

* Import the VMs you will use in this activity. See the next section for specific instructions. The VMs are already installed and configured with the proper connectivity and features you need to begin the project.
  * Important: Do not change anything in the VMs unless instructed. Changing something may impact the time needed to finish the project.
  * Simply follow the steps and power on the VMs. Follow the sequence to import and start each VM.
  * After the environment is installed, do not browse the VMs. Everything will be explained later. Proceed with the tests to validate the installation and wait for instructions.

* The project has two phases:
  * The first phase is preparatory, during which you will download and start the VMs and then validate the environment to ensure everything is ready to start. Since this is not a typical security analyst task, it is recommended that, before starting anything, you assess what you can and cannot do.
  * In the second phase, you will receive three requests to fix or configure security measures in your network. Please address them one by one but think and act as fast as possible. Consider that an entire department or company may be waiting for you to resolve the issue so that GoodCorp can continue providing customer services.

# Scenario

Your physical host and your internet access mimic the internet for this activity. As an external agent, your host must access resources in the GoodCorp network. The VMs you receive are, in some cases, internal resources of the network or an external machine.

Besides the VMs you are receiving, you do not need any other VMs. The complete project environment is included in these VMs. Do not start any other VM during your work because of the risk that your system may not support all of them at the same time.

The following is a description of the VMs the instructors have provided:

VM #1 is a pfSense firewall. It separates the internet from your local scenario and works with NAT between the networks. The firewall is configured to get, on the WAN interface, an IP address from the same subnet as VM #1 and your physical host (DHCP client). PfSense is the DHCP server and the default gateway for your local environment for the LAN interface. PfSense also runs Suricata and OpenVPN for some of the tasks. There is no need to install anything else on the host.

**Note**: We strongly recommend you become accustomed to taking notes on the information you are receiving.

VM #2 is a Kali VM. It may have some important tasks later in the project. It runs in bridged mode, which means the VM has an IP address on the same subnet as your physical host.

VM #3 is an Ubuntu host. It hosts some services, including a web server that simulates an internal web service for external access. There is no need to change or configure anything on this host.

VM #4 is a Debian host. This machine represents the local network clients and is used for remote access tests. It is a DHCP client in the local network.

# Scenario Validation

Before you begin the project tasks, it is essential to verify that all VMs are operational. Check the connectivity among them and become familiar with their configurations. Everything was designed to work and run as expected if the import process and configurations were correctly done.

To ensure the VMs function as they should in your environment, perform the following tests:

1. Check IP addresses for all hosts.
2. PfSense is updated.
3. Host pfSense should be able to ping any host on the internal subnet, which can be done by selecting option 7 in the pfSense machine's menu.
4. Any VM in the internal subnet should be able to ping any other VM.
5. The Kali VM in the external subnet should be able to ping the physical host but not the other VMs.
6. From the VM in the external subnet and your physical host, you should not be able to open the pfSense management webpage.
7. Use the Ubuntu VM to open the pfSense management webpage.

Please note that these are only preliminary tests and validations to verify the scenario was correctly imported and runs as it should. Additional verifications may be needed later as you gather information to solve the issues presented in the project.

# Task 1: Blocking Unwanted Traffic

A primary complaint of GoodCorp's HR is that some employees spend time with apps they should not use. For example, an employee was caught several times playing online games when he should have been placing orders on supplier websites. The HR manager has requested that you block the games and get the employee to focus more on his job.

You know HTTP is important for GoodCorp's business and should be accessible. Web traffic is your company's most common communication with its customers and suppliers. It definitely should not be blocked.

For this project, the ICMP protocol is used for gaming.

**Tip**: In real life, port numbers, destination addresses, and source addresses can be different, but the concept of blocking one traffic type (or destination) while allowing others is the same. Therefore, you only need to create a firewall rule that disables traffic other than HTTP in this project.

These are the steps you need to follow:

* On your Debian VM, test that traffic is allowed.
  * Use a terminal to run pings to different LAN addresses (the VMs).
  * Test ping 4.2.2.2
  * Test ping 8.8.8.8
* For the LAN interface, create a firewall rule blocking traffic not allowed for a specific destination.
  * Use 8.8.8.8 as the destination to be blocked for ICMP.
  * Another request: Set pfSense to log packets that match the rule.
* Add a rule to the WAN interface to allow ICMP traffic. (This is to allow hping3 and ncrack.)
* Ping both WAN addresses again.

**Before beginning Project Task #2, consider the following:**

What evidence can you provide to show that everything works as expected?

# Task 2: Quick Solution for Remote Access

During the COVID-19 outbreak, some services needed to be performed remotely. An employee requires access to systems running on the web server at the HQ office and the ability to manage the web server that runs on the Ubuntu VM via SSH.

The warehouse manager requested VPN access for the employees. Still, while the firewall is not licensed and configured to work as needed, he wants the employee to have temporary access via other means. He asks you to make the web server and SSH service available for connection from remote networks, and you need to come up with a logical solution for the issue.

What would that solution be?

**Tip**: Think about a solution to forward traffic from the WAN to the LAN web server. Remember that you will need to ensure the web server and SSH service (on the Ubuntu VM) are functioning.

* Test access to your web server from the host machine. What is the issue in accessing the web server from your host machine?
* Test access to the web server from the Debian VM to verify its functionality.
* Test access to the SSH service from the Debian VM to verify its functionality.
  * Use the Ubuntu user credentials provided in the appendix at the end of this document.
* In pfSense, create a NAT port forwarding rule to translate your external requests (SSH and HTTP) to internal addresses.
  * **Note**: Set the NAT rule to automatically create a firewall rule on the WAN port to authorize the traffic.
* Test access to your web server from your physical host by accessing the website via the pfSense WAN interface.
  * **Before beginning Project Task #3, consider the following:**
  * What evidence can you provide to show that everything works as expected?

# Task 3: The All-Seeing Eye

The company's CISO decided to implement a detection and prevention system against potential known network attacks. She put you in charge of the implementation. You were asked to set up a mechanism capable of detecting DoS and Brute-Force attacks and verifying that they function correctly.

**Tip**: Search for a service compatible with pfSense that can provide the requirements specified by the CISO.

Questions and tasks:

* Which service can provide a solution to the CISO's requirements?
* Check pfSense's current version and update it (if it isn’t on the latest version).
  * PfSense's version must be up-to-date to work with Suricata's. Open the browser on the Ubuntu machine and browse to the pfSense management webpage. Then, check the pfSense version.
  * If it is out of date, click System and select Update. Otherwise, skip to Step 3
  * Ensure the selected branch is set to the **Latest stable version (2.4.x)** and the latest version presented is 2.4.5 or higher. Then, click **Confirm**.
  * Verify that the system was updated.
* Install the Suricata package required to accomplish the detection and prevention tasks.
* Configure custom rules to detect abnormal traffic received by the WAN interface. Use the following rules:
  * alert tcp any any -> any 22 (msg:"SSH Brute-Force Detected"; flags: S+; threshold: type both, track by_src, count 5, seconds 30; sid:5551; rev: 1;)
  * alert tcp any any -> any 80 (msg:"HTTP DoS Detected"; flags: S; threshold: type both, track by_dst, count 500, seconds 5; classtype:misc-activity; sid:5;)
* Start the Kali Linux machine, execute the following command for 30 seconds and then press Ctrl+C to stop:
  * ncrack -p 22 --user ubuntu -P /usr/share/wordlists/rockyou.txt [pfsense WAN address]
  * **Note**: The command will run a Brute-Force attack (explained in detail in later courses). Press Ctrl+C to stop the attack. If it doesn’t populate the alert, run a few more times.
  * When the attack ends, run the following command for 30 seconds and then press Ctrl+C to stop: 
    * hping3 -S --flood -V -p 80 [pfsense WAN address]
  * **Note**: The command will run a DoS attack. Press Ctrl+C to stop the attack.
* What evidence can you provide to show that everything works as expected and that the attacks were detected?