# Lab

### 1. Write a bash scrip that runs "ip addr" and applies pipes and filters on the output to only display the IP address minus the CIDR subnet mask

<img width="412" height="71" alt="image" src="https://github.com/user-attachments/assets/25df221f-079f-47ca-bf0d-53e66abd60e8" />

<img width="332" height="27" alt="image" src="https://github.com/user-attachments/assets/a6585b10-9c3d-43ec-88e0-bdd63c2f6fd1" />


# Breakdown of Code

###

Extracts the global IPv4 address from the network interface config using text processing tools

`ip addr | grep "global" | awk '{print $2}' | cut -d '/' -f 1`

* `ip addr` is a linux command that displays the network interface configuration including IP addresses, MAC addresses, and the interface states
* `grep "global"` filters output to only the lines that contain the word "global" 
   * Only the main IP address is followed by the word "global"
* `awk '{print $2}'` extracts the second field (word) on the given line
   * In the output `inet 10.0.17.19/24 brd 10.0.17.155 scope global eth0` the above command would grab `10.0.17.29/24`
* `cut -d '/' -f 1` Uses the forward slash as the delimiter (`-d '/'`)
   * This splits `10.0.17.29` into two fields (`-f 1` 10.0.17.29) and (`-f 2` /24)
   * We then select the first field `-f 1` to select just the IP address which 

