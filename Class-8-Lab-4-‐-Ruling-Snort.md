# Task 1

```
sudo tcpdump -i eth0
```

# Task 2

```
sudo tcpdump icmp
```

# Task 3

```
nano /etc/snort/rules/local.rules

Then append the following line to the rules file:

alert icmp any any -> any any (msg:"ICMP Traffic Detected"; sid:1000001; rev:1;)

Ctrl + s to save
```

# Task 4

```
sudo snort -A console -c /etc/snort/snort.conf -q
```

# Task 5

```
sudo tcpdump dst port 21
```

# Task 6

```
nano /etc/snort/rules/local.rules

Append the following line to the rules file:

alert tcp any any -> any 21 (msg:"FTP Traffic Detected"; sid:1000002; rev:1;)

Ctrl + s to save
```

# Task 7

```
sudo snort -A console -c /etc/snort/snort.conf -q
```