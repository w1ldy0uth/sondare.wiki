The following version introduced simple script for ARP scanning using Scapy library as a primary backend. 

It was shipped as a single `arp.py` file and was designed to resolved local network hosts via simple ARP requests sent to multicast. Subnet address has been determining automatically with hardcoded /24 CIDR notation.