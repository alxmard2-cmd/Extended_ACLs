<h1>Extended ACLs Lab Project</h1>

<h2>Overview</h2>
This project demonstrates the configuration and verification of Extended Access Control Lists (ACLs) in a multi-network environment using Cisco Packet Tracer.

The lab focuses on:

- Traffic filtering using extended ACLs
- Service-specific access restriction
- TCP and UDP port filtering
- Network security policy implementation
- ACL verification and troubleshooting
<br />


<h2>Technologies Used</h2>

- <b>Cisco Packet Tracer</b> 
- <b>Cisco IOS CLI</b>
- <b>Extended Access Control Lists (ACLs)</b>
- <b>TCP/IP Networking</b>
- <b>DNS, HTTP and HTTPS Filtering</b>
- <b>ICMP Testing (Ping)</b>

<h2>Environments Used </h2>

- <b>Cisco Packet Tracer</b>

<h2>Objectives</h2>

- <b>Configure Extended ACLs</b> 
- <b>Restrict communication between hosts</b>
- <b>Block specific services using TCP and UDP ports</b>
- <b>Apply ACLs close to the source network</b>
- <b>Verify ACL functionality through testing</b>

<h2>Implemented the following access policies:</h2>

- <b>Hosts in 172.16.2.0/24 can't communicate with PC1</b> 
- <b>Hosts in 172.16.1.0/24 can't access the DNS service on SRV1</b>
- <b>Hosts in 172.16.2.0/24 can't access the HTTP or HTTPS services on SRV2</b>


<h2>Lab walk-through:</h2>

<p align="center">
Static IP addresses and routing have been preconfigured for this lab <br/>
<img src="https://i.imgur.com/lX6cAWF.png" height="80%" width="80%" alt="Extended ACLs"/>
<br />
<br />

Configuration of ACL 100 to block communication between hosts in 172.16.2.0/24 and PC1 (172.16.1.1): <br/>
Commands: <br/>
R1(config)#ip access-list extended 100<br/>
R1(config-ext-nacl)#deny ip 172.16.2.0 0.0.0.255 host 172.16.1.1<br/>
R1(config-ext-nacl)#permit ip any any<br/>
<br/>
<p align="center">
<img src="https://i.imgur.com/liT49HN.png" height="80%" width="80%" alt="Extended ACLs"/>
<br />
<br />

ACL 100 is applied inbound on interface G0/1: <br/>
Commands: <br/>
R1(config)#interface g0/1<br/>
R1(config-if)#ip access-group 100 in<br/>
<br/>
<p align="center">
<img src="https://i.imgur.com/0yHQUUe.png" height="80%" width="80%" alt="Extended ACLs"/>
<br />
<br />

Configuration of ACL 101 to block DNS access from 172.16.1.0/24 to SRV1 (192.168.1.100): <br/>
Commands: <br/>
R1(config)#ip access-list extended 101<br/>
R1(config-ext-nacl)#deny udp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq 53<br/>
R1(config-ext-nacl)#permit ip any any<br/>
<br/>
<p align="center">
<img src="https://i.imgur.com/6Witjsd.png" height="80%" width="80%" alt="Extended ACLs"/>
<br />
<br />

ACL 101 is applied inbound on interface G0/0 which is closest to the source network: <br/>
Commands: <br/>
R1(config)#interface g0/0<br/>
R1(config-if)#ip access-group 101 in<br/>
<br/>
<p align="center">
<img src="https://i.imgur.com/YuI39IA.png" height="80%" width="80%" alt="Extended ACLs"/>
<br />
<br />

Configuration of ACL 102 to block HTTP and HTTPS access from 172.16.2.0/24 to SRV2 (192.168.2.100): <br/>
Commands: <br/>
R1(config)#ip access-list extended 102<br/>
R1(config-ext-nacl)#deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 80<br/>
R1(config-ext-nacl)#deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 443<br/>
R1(config-ext-nacl)#permit ip any any<br/>
<br/>
<p align="center">
<img src="https://i.imgur.com/HfUN9E0.png" height="80%" width="80%" alt="Extended ACLs"/>
<br />
<br />

ACL 102 is applied inbound on interface G0/1: <br/>
Commands: <br/>
R1(config)#interface g0/1<br/>
R1(config-if)#ip access-group 102 in<br/>
<br/>
<p align="center">
<img src="https://i.imgur.com/XCWBSm9.png" height="80%" width="80%" alt="Extended ACLs"/>
<br />
<br />

Verification of configured access lists using the command: <br/>
R1#show access-lists<br/>
<br/>
<p align="center">
<img src="https://i.imgur.com/hjNeFpD.png" height="80%" width="80%" alt="Extended ACLs"/>
<br />
<br />

<h2>Project Outcome:</h2>
<h3>Successfully implemented:</h3>

- <b>Extended ACL-based traffic filtering</b> 
- <b>TCP and UDP service restrictions</b>
- <b>Secure network communication policies</b>
- <b>Source-based and service-based access control</b>
- <b>End-to-end ACL validation through testing</b>


<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
