# ORACLE-LEGAL-PARTNERS-LAW-FIRM-NETWORK
Enterprise Campus Network built with Cisco Packet Tracer featuring VLANs, Inter-VLAN Routing, VTP, SSH, Telephony-service, DHCP, DNS, ACLs, Wireless LAN and Port-security

# Overview
This project demonstrates the design and implementation of an enterprise campus network using Cisco Packet Tracer.

# Technologies Used
- VLANs
- Trunking
- Inter-Vlan Routing
- DHCP
- DNS
- ACLs
- Wireless LAN
- Port-security
- SSH
- VTP
- Telephony-service
- Static route

# Network Design
The network consist of:
- 1 Edge Router
- 1 Distribution Layer Switch
- 1 Access Switch
- 1 Access Point
- 1 Printer
- 5 Telephones
- 5 PCs
- 5 Laptops

# VLAN Structure
 | VLAN | NAMES |
 | --- | --- |
 | 10 | ATTORNEY |
 | 20 | PARALEGAL |
 | 30 | RECEPTION |
 | 40 | PRINTERS |
 | 50 | GUEST _ WIFI |
 | 60 | IP_PHONES_VOICE |
 | 99 | MANAGEMENT |

 # Key Features
 - Dynamic IP Assignment using DHCP
 - Secure Remote Access using SSH
 - Wireless Connectivity
 - Inter-VLAN Communication
 - Network Segmentation
 - Telephone service
 - Layer 2 and 3 security

   # Skills Demonstrated
   - Enterprise Network Design
   - Switching Technologies
   - Routing Technologies
   - Wireless Networking
   - IP Phone Technologies

# Challenges Encountered
I. VLAN 30 ( Reception ) was communicating with devices in its Vlan, but connections to other Vlans failed, even after configuring trunk and inter-vlan routing
ii. VLAN 50 ( Guest_Wifi ) initially wasn't connecting to the Access point. The login credentials were provided but connections still failed
iii. Internal networks couldn't reach the Edge router. Pings to the IP address of the Edge router failed on several occasions.

# Solution / Troubleshooting process
I. First, i used the command ' show interface trunk ' to verify if VLAN 30's traffic was allowed on the trunk and i realized that it was allowed and active in the management domain but was not allowed on the trunk link.

  Secondly, i used the ' switchport trunk allowed vlan 30 ' command on the trunk interface to permit Vlan 30. 
  After these process, VLAN 30 started communicating with other devices in different subnets / vlans on the network.
  
II.  After proper examination, i realized that i was using lower cases for my PSK password instead of capital letters. 
    It was corrected by using upper case letters for clients device login as configured on the Access point.
    
III. I observed that devices could reach the SVIs of the Distribution layer switch but couldn't reach the Edge router.

     So, i used the ' show ip route ' command on the router. From the output, i noticed that the router doesn't have the Static route            configured on the Distribution Multilayer switch. This was why internal network devices couldn't reach the Edge router.
     
     A Static route was configured on the router pointing towards the MLS switch's connection as its next hop. 







    
    


















