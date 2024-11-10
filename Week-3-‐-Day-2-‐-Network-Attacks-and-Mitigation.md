# Understanding Network Attacks

Network attacks are malicious activities initiated by hackers with the intention of targeting data that passes through networked devices. These attacks can involve disrupting, denying, degrading, or destroying information that resides in computers, or corrupting the network itself. With increasing reliance on networks, particularly the internet, the digital age has experienced a surge in the frequency and ongoing evolution of such attacks.

## Impact of Network Attacks

The consequences of network attacks can be as devastating as any other infrastructure attack and in some cases may have even more dire repercussions. Some of those consequences include:
* Financial Loss: Organizations may face direct financial loss due to fraud, theft, or the cost of mitigation.
* Data Breach: Confidential data, including customer information, can be accessed and sold or leaked.
* Operational Disruption: Attacks can paralyze critical operations, leading to disruptions in services.
* Reputation Damage: A breach can severely damage the reputation of an organization, leading to loss of trust among its customers.

## Where Do Network Attacks Occur?

Network attacks can occur at any layer of the network, from the physical layer, where hardware can be tampered with, to the application layer, where specific software vulnerabilities can be exploited. Most commonly, attacks occur at:
* Network Connections: The paths data takes, including wired and wireless connections.
* Network Devices: Routers, switches, firewalls, etc.
* Endpoints: Devices like computers, smartphones, and tablets.
* Cloud Services: Increasingly, attacks are targeting cloud platforms and services.

## Network Attack Classification

Network attacks are broadly categorized based on various criteria, the main ones being passive vs. active attacks:
* Passive Attacks: These are typically stealth attacks where the attacker intercepts data traveling through the network without altering it. The aim is usually to eavesdrop and gather information.
1. Eavesdropping: Unauthorized interception of information.
2. Traffic Analysis: Determining communication patterns without knowing the actual content.
* Active Attacks: In contrast, active attacks involve the attacker introducing or altering data to cause harm or achieve their malicious goals.
1. Denial-of-Service (DoS): Overwhelming resources to render a network or service unavailable.
2. Man-in-the-Middle (MITM): Intercepting and possibly altering communication between two parties without their knowledge.

## Consider the Real World Scenario

* Given the described uptick in network anomalies at DataGuard, how can we differentiate between network irregularities and potential security threats?
* Considering the wide range of potential impacts, from financial to reputational, which type of network attack do you believe poses the greatest threat to modern organizations and why?

## Knowledge Check

Which type of network attack involves the unauthorized interception of information without altering it?

A. Denial-of-Service (DoS)

B. Man-in-the-Middle (MITM)

C. Eavesdropping

D. Spoofing

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Passive attacks involve the attacker introducing or altering data to achieve their malicious goals.

<details><summary>Answer</summary>
  <pre>
  False - Passive attacks involve the eavesdropping or monitoring of transmissions without altering the data. In contrast, active attacks involve introducing or altering data.
  </pre>
</details>

## Summary

* Network attacks are malicious activities targeting data and networked devices.
* The repercussions of network attacks range from financial penalties and operational hindrances to severe reputation damage and legal implications.
* Network threats can be encountered at any networking layer, from tampering with hardware to exploiting software vulnerabilities.
* Depending on the intent-either gathering information covertly or causing active harm-network attacks can be categorized into passive or active types.

# Active Network Attacks

## Classification by Mode of Operation

On a more fine-tuned level, network attacks are often classified based on the attack's mode of operation.
* Interception: These attacks involve the unauthorized capture of data while it's being transmitted or communicated.
* Interruption: These attacks aim to halt or disrupt a service or system's regular functionality.
* Modification: In these attacks, which are also sometimes referred to as injection, attackers introduce or alter transmitted data.
* Fabrication: Attacks in which the attacker creates fictitious data or entities to deceive systems or users.

## Classification by Effect

A less common approach involves classification based on the effect of the attack:
* Disruptive: Attacks that lead to service outages or degradation, e.g,. DoS and DDoS.
* Destructive: Attacks that cause permanent or temporary harm to systems or data.
* Information Disclosure: Unauthorized exposure of confidential or sensitive information, e.g., DNS spoofing and eavesdropping.
* Access or Privilege Escalation: Gaining unauthorized levels of access or privileges in a system, e.g., session hijacking and VLAN hopping.

## Interception Attacks / Information Disclosure

Interception attacks are often used for the purpose of information disclosure; however, in some cases, interception can also lead to interruption or modification if additional steps are taken.
* Eavesdropping: Covertly listening to network communications, often to glean sensitive or valuable information.
* Man-in-the-Middle (MITM) Attacks: Attackers insert themselves between two communicating parties, intercepting and potentially altering the communication.

## Interruption / Disruption

Interruption attacks are often disruptive and temporary; however, in some cases, they can lead to the destruction of equipment.
* Ping of Death: Causing a denial-of-service (DoS) by overwhelming a system's processes, rendering it unavailable.
* Smurf Attack: Launching a distributed denial-of-service (DDoS) which utilizes multiple coordinated sources, increasing the attack's scale and impact.

## Modification

Modification attacks are not intended to achieve a specific effect and can lead to various consequences depending on the attack executed.
* DNS Poisoning: Corrupting the domain name system's resolution process to redirect users to malicious sites.
* ARP Poisoning: Poisoning the Address Resolution Protocol cache to misdirect network traffic.

## Fabrication / Access or Privilege Escalation

Fabrication is often used to achieve access or privilege escalation. It is also used as a basis for attacks aimed at information disclosure.
* IP Spoofing: Sending packets with a false source IP address to impersonate another system.
* Rogue DHCP Server Attacks: Introducing a fake DHCP server to distribute malicious network configurations.

## Additional Aspects to Consider

Attack Source
* External Attacks: Attacks that originate outside the target network. External attackers might be less familiar with the internal workings of the target and will often employ sophisticated methods or focus on disruptive attacks.
* Internal Attacks: Attacks that originate within the target organization. These attacks can involve insiders with intimate knowledge of the organization's systems and vulnerabilities or an attacker that already gained a foothold and has some familiarity with the network.

Attack Targets
* Host-Based Attacks: Attacks that focus on individual devices or hosts within a network, e.g., ICMP flood attacks.
* Network-Based Attacks: Attacks aimed at undermining or exploiting network infrastructure, e.g., ARP spoofing, rogue DHCP.
* Application-Based Attacks: Attacks that target specific software applications or services running on a network, e.g, exploitation of SSL/TLS vulnerabilities and DNS tunneling.

## Consider the Real World Scenario

* Considering both modes of operation and effect, which classification system do you believe offers a more holistic understanding of network attacks and should be implemented at DataGuard?
* Given your understanding of internal vs. external attacks, how should DataGuard prioritize their defense mechanisms differently for each?

## Knowledge Check

Which mode of operation involves the unauthorized capture of data during its transmission?

A. Fabrication

B. Modification

C. Interruption

D. Interception

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

An IP spoofing attack involves overwhelming a system's resources to make it unavailable.

<details><summary>Answer</summary>
  <pre>
  False - An IP spoofing attack involves forging the source address of IP packets. The goal is typically to masquerade as a trusted system, not to overwhelm system resources, which describes a DDoS attack.
  </pre>
</details>

## Summary

* Network attacks can be classified based on their mode of operation, which includes interception, interruption, modification, and fabrication.
* Attacks can also be categorized by their effects, such as disruptive, destructive, information disclosure, and access or privilege escalation.
* Additional attack aspects to consider are the source, which can be internal or external, and targets, which can be host-based, network-based, or 
application-based.

# Data Link / OSI Layer 2 Attacks

## MAC Spoofing

* Mac spoofing is the act of changing a computer's media access control (MAC) address to impersonate another device on a network. 
* Objectives: Impersonate a valid device on the network to intercept or alter traffic, bypass security, or evade monitoring. 
* Classification: Fabrication
* Attack Flow:
1. Attacker determines a valid MAC address on the network.
2. Attacker alters their device's MAC address to match the chosen valid MAC.
3. Attacker's device is now seen as the impersonated device by other devices on the network.
* Known Tools: Macchanger
* Mitigation:
1. Implement port security features on switches.
2. Monitor and alert for multiple MAC addresses from a single port.

## ARP Poisoning

ARP poisoning is a technique characterized by an attacker sending falsified ARP messages to a local network, causing network traffic between devices to be redirected through the attacker.
* Objectives: Redirect network traffic by associating the attacker's MAC address with the IP address of a target device.
* Classification: Modification/Injection 
* Attack Flow:
1. Attacker sends a falsified ARP response to a target without waiting for an ARP request.
2. The target updates its ARP cache with the attacker's MAC address for the IP of a legitimate device.
3. The target sends data intended for the legitimate device to the attacker instead.
* Known Tools: arpspoof, Ettercap
* Mitigation:
1. Use static ARP tables where feasible.
2. Implement ARP inspection on switches.
3. Deploy intrusion detection systems to detect suspicious ARP activities.

## CAM Table Overflow

CAM table overflow is an attack in which a switch's Content-addressable memory (CAM) table is flooded with many fake MAC addresses, causing legitimate traffic to be disrupted or intercepted.
* Objectives: Fill in the switch's CAM table to cause it to behave like a hub, broadcasting packets to all connected devices.
* Classification: Interruption
* Attack Flow:
1. Attacker sends a large number of frames with different source MAC addresses to the switch.
2. The CAM table becomes full.
3. Switch either fails or falls back to broadcasting like a hub, which can enable sniffing or other attacks.
* Known Tools: MACOF
* Mitigation:
1. Implement port security, limiting the number of MAC addresses per port.
2. Regularly monitor CAM tables for anomalies.
3. Use static CAM table entries.

## Port Security

Port security is a significant security feature on network switches that restricts which devices can connect to a given port based on predefined security policies, typically using MAC addresses. It:
* Restricts input to an interface.
* Limits the number of MAC addresses that can access a specific physical port.

The port will forward packets with source MAC addresses that only match preconfigured addresses.

## Port Security Configuration

Port security can be set up to learn addresses in two ways:
* Manual: Most secure method. Requires manual configuration of each allowed MAC per interface.
* Sticky: MACs are learned dynamically and limited to a maximum number per interface.

Later, if a violation is detected, it can react in one of three ways:
* Shutdown (default mode): The port shuts down automatically and a notification is sent.
* Restrict: Drops frames with unfamiliar source MAC addresses and sends a notification.
* Protect: Frames with unknown source MAC addresses are dropped. No notification is sent.

## Port Security Setup

Port security configuration recommendations:
1. Enable the feature on the interface.
2. Limit the number of allowed MAC addresses to two.
3. Define the allowed MAC addresses using the sticky method.
4. Set the desired violation mode to restricted.

![Port Security Setup](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/Port%20Security%20Setup.png)

## CDP / LLDP Reconnaissance

CDP/LLDP reconnaissance is the process of gathering network device information using the Cisco Discovery Protocol (CDP) or Link Layer Discovery Protocol (LLDP) for potential exploitation or network mapping. 
* Objectives: Gather network topology information and device details to plan further attacks. 
* Classification: Interception
* Attack Flow:
1. Attacker listens to CDP (Cisco Discovery Protocol) or LLDP (Link Layer Discovery Protocol) broadcasts.
2. Attacker gathers details about network devices and topology.
* Known Tools: Cisco-Torch, CDP Monitor
* Mitigation:
1. Disable CDP/LLDP on ports that don't require it.
2. Implement port security to restrict unauthorized devices.
3. Monitor for unusual CDP/LLDP requests or bursts.

## VLAN Hopping

VLAN hopping is an attack method used to gain unauthorized access to traffic on different VLANs by exploiting misconfigured VLAN settings or switch behavior. 
* Objectives: Bypass VLAN partitioning to access network segments that are usually off limits. 
* Classification: Fabrication
* Attack Flow:
1. Attacker determines network configuration and active VLANs.
2. Attacker can use two methods:
* Emulating a switch and requesting a trunk link.
* Using double encapsulation, the attacker creates frames with two VLAN tags.
3. Switch processes the malicious frame:
* If switch spoofing was used, the real switch forms a trunk link with the attacker.
* If double encapsulation was used, the first switch removes one VLAN tag and the second switch routes based on the remaining tag.
4. Attacker accesses unauthorized VLAN and potentially launches further attacks inside.
5. Valuable data is targeted and extracted.
* Known Tools: Yersinia, Frogger
* Mitigation:
1. Disable auto trunking on ports.
2. Use a dedicated VLAN ID for all trunk ports.
3. Implement VLAN access control lists.

![VLAN Hopping](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/VLAN%20Hopping.png)

## Switch Spoofing Prevention

1. Configure the interface to run in access mode and assign a VLAN.
2. Disable DTP negotiation.
3. Configure trunk links manually.

![Switch Spoofing Prevention](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/Switch%20Spoofing%20Prevention.png)

## Double Tagging Prevention

The success of double tagging depends on the default native VLAN settings, meaning VLAN 1. To prevent the attack, simply assign the native VLAN a different ID, such as 100.

![Double Tagging Prevention](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/Double%20Tagging%20Prevention.png)

## Consider the Real World Scenario

* Considering that CAM table overflow, MAC spoofing, and VLAN hopping all exploit switch behaviors or configurations to some degree, how can DataGuard incorporate switch security to counteract these vulnerabilities?
* What makes port security an efficient countermeasure against several attacks?

## Knowledge Check

What is the primary goal of ARP poisoning?

A. Gathering network device information.

B. Flooding a switch with fake MAC addresses.

C. Redirecting network traffic through the attacker.

D. Accessing unauthorized VLANs.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Which violation mode in port security configuration drops frames with unknown source MAC addresses without sending a notification?

A. Shutdown

B. Restrict

C. Protect

D. Alert

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

## Summary

* MAC Spoofing involves altering a device's MAC address to impersonate another device on a network, with mitigation strategies including port security and monitoring.
* ARP poisoning is a technique where false ARP messages redirect network traffic, which can be mitigated by static ARP tables and ARP inspection.
* Through CAM table overflow, attackers flood a switch's CAM table with fake MAC addresses to disrupt legitimate traffic which can be countered by port security.
* Port security on network switches restricts device access based on security policies, often involving MAC addresses, with configurations including manual or sticky MAC address learning and various violation modes.
* VLAN hopping is an attack method for unauthorized VLAN access and mitigation includes disabling auto trunking and using VLAN access control lists.
* Switch spoofing prevention emphasizes manually configuring trunk links and disabling DTP negotiation.
* Double tagging prevention focuses on altering the default native VLAN settings to counteract attacks based on switch behavior.

# Network / OSI Layer 3 Attacks

## Disclaimer

The mentioned attack types are not necessarily new and some have been mitigated by most operating systems for quite some time; however, some might apply to critical infrastructure and the characteristics of those attacks are still encountered in modern attacks using different protocols.

## IP Spoofing

IP spoofing is the creation of Internet Protocol (IP) packets with a false source IP address to masquerade as another system or hide the identity of the sender. 
* Objectives: Conceal the attacker's identity, impersonate another device, or facilitate other attacks like DoS. 
* Classification: Fabrication
* Attack Flow:
1. Attacker crafts packets with a falsified source IP address.
2. The target or intermediary devices treat packets as if they originated from the spoofed IP.
* Known Tools: hping3, Scapy
* Mitigation:
1. Implement ingress and egress filtering on border routers. Deploy 
2. anomaly-based intrusion detection systems.

## Smurf Attack

A Smurf attack is a type of distributed denial-of-service 
(DDoS) attack where an attacker uses a spoofed source IP address to flood a network with ICMP echo request packets, causing the target to become overwhelmed by ICMP echo reply packets. 
* Objectives: Amplify a DoS attack using ICMP to flood the target. 
* Classification: Interruption
* Attack Flow:
1. Attacker sends ICMP echo request packets to a broadcast address with a spoofed source IP of the target.
2. All devices in the broadcast domain reply to the ICMP request, overwhelming the target.
* Known Tools: Smurf6, LOIC
* Mitigation:
1. Disable IP directed broadcasts on routers.
2. Configure intrusion detection systems to identify ICMP floods.

## Routing Table Poisoning

Routing table poisoning is an attack where false or misleading routing information is introduced into a network's routers, causing data packets to take incorrect paths or become lost. 
* Objectives: Disrupt network operations by injecting false routing information. 
* Classification: Modification/Injection
* Attack Flow:
1. Attacker sends false routing updates to routers.
2. Routers update their tables with incorrect paths, misrouting or dropping traffic.
* Known Tools: Quagga, BIRD
* Mitigation:
1. Use routing authentication protocols.
2. Implement route filtering and verification.

## Ping of Death

The ping of death is an attack in which an oversized and malformed ICMP echo request packet is sent to crash or freeze the target system or network device. 
* Objectives: Crash or reboot target systems by sending malformed ICMP packets. 
* Classification: Interruption
* Attack Flow:
1. Attacker sends oversized and malformed ICMP packets.
2. Older, vulnerable systems fail to handle these packets, resulting in crashes or reboots.
* Known Tools: hping3, Ping utility with modified settings
* Mitigation:
1. Update and patch systems. 
2. Configure firewalls to block or limit ICMP traffic.

## ICMP Redirect Attack

An ICMP redirect attack is a method where an attacker sends fake ICMP redirect packets to a target, altering the target's routing table to reroute traffic through the attacker or other unintended paths. 
* Objectives: Redirect network traffic by sending false ICMP redirect messages. 
* Classification: Fabrication
* Attack Flow:
1. Attacker sends ICMP redirect packets to a target, indicating a new route for specific IPs.
2. The target modifies its routing table based on the malicious redirect.
* Known Tools: hping3, Scapy
* Mitigation:
1. Disable ICMP redirect acceptance on hosts.
2. Monitor for unusual ICMP redirect traffic patterns.

## Teardrop Attack

A teardrop attack is a type of denial-of-service attack in which an attacker sends fragmented IP packets with overlapping, oversized payloads to a target system, causing it to become confused and crash. 
* Objectives: Crash a system by sending malformed IP fragments that the target cannot reassemble. 
* Classification: Interruption
* Attack Flow:
1. Attacker sends overlapping IP fragments to the target.
2. Target system struggles to reassemble the fragments and might crash.
* Known Tools: Scapy with custom scripts
* Mitigation:
1. Update and patch operating systems.
2. Deploy IDS/IPS to detect and block malicious fragmented packets.

## OSPF Spoofing

OSPF spoofing is an attack where forged Open Shortest Path First (OSPF) packets are introduced into a network to manipulate routing tables or disrupt network operations. 
* Objectives: Disrupt network operations by sending false OSPF routing updates. 
* Classification: Fabrication
* Attack Flow:
1. Attacker crafts and sends malicious OSPF updates.
2. Routers adjust their routing tables based on the bogus updates.
* Known Tools: Quagga
* Mitigation:
1. Implement OSPF authentication.
2. Use static OSPF neighbors.

## OSPF MD5 Authentication

Routing updates can be verified using pre-shared keys. Common authentication methods include MD5 and HMAC-SHA. The example on the right shows pre-shared HMAC-SHA key configuration.

![OSPF MD5 Authentication](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/OSPF%20MD5%20Authentication.png)

## Consider the Real World Scenario

* With multiple attacks exploiting ICMP, such as the ping of death and smurf attack, how should DataGuard approach ICMP traffic filtering without hindering legitimate network operations?
* What implications might arise from the malicious redirection or interception of internet traffic through OSPF spoofing in terms of data integrity and confidentiality?

## Knowledge Check

What is the main objective in a smurf attack?

A. Redirect network traffic.

B. Inject false routing information.

C. Amplify a DDoS attack using ICM P to flood a target.

D. Crash or reboot target systems.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Which attack involves sending Internet Protocol (IP) packets with a falsified source IP address to masquerade as another system?

A. ICMP Redirect Attack

B. Teardrop Attack

C. IP Spoofing

D. Ping of Death

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

## Summary

* IP spoofing involves creating packets with a fake source IP address to impersonate another system. It aims to hide the attacker's identity and can lead to other attacks.
* A smurf attack is a DDoS attack type that exploits ICMP to amplify its effect and flood the target.
* Routing table poisoning introduces false routing data into network routers, leading to misrouted or lost data packets.
* A ping of death sends malformed ICMP packets to crash or freeze targets, exploiting vulnerabilities in older systems.
* An ICMP redirect attack uses fake ICMP redirect packets to manipulate the target's routing table, rerouting traffic through unintended pathways.
* A teardrop attack sends overlapping IP fragments, causing vulnerable systems to potentially crash when attempting reassembly.
* OSPF spoofing sends forged OSPF packets to alter routing tables. Mitigation: Use OSPF authentication and static neighbors.

# Transport / OSI Layer 4 Attacks

## TCP Reset Attack

A TCP reset attack involves sending a forged TCP reset packet to disrupt an established connection between two devices without their consent or knowledge. 
* Objectives: Disrupt an established TCP connection by sending a counterfeit reset packet. 
* Classification: Interruption
* Attack Flow:
1. Attacker monitors or intercepts a TCP session.
2. Attacker sends a spoofed TCP reset packet to one or both parties.
3. The connection is terminated by the receiving end.
* Known Tools: Tcpkill, hping3
* Mitigation:
1. Encrypt TCP sessions. 
2. Deploy anomaly-based intrusion detection systems.

## SYN Flood

A SYN flood attack is a type of denial-of-service attack in which an attacker rapidly sends a large number of SYN (synchronize) packets, often with spoofed IP addresses, to a target system, overwhelming its resources and preventing legitimate users from establishing connections. 
* Objectives: Exhaust server resources by initiating a large number of incomplete TCP handshakes.
* Classification: Interruption
* Attack Flow:
1. Attacker sends a barrage of SYN requests to a target.
2. Target allocates resources awaiting the completion of each handshake.
3. With enough SYN requests, server resources are exhausted.
* Known Tools: LOIC, hping3
* Mitigation:
1. Configure firewalls/routers to limit the rate of SYN packets.
2. Set up an IPS to detect traffic anomalies.

## Fraggle Attack

A fraggle attack is a type of denial-of-service attack similar to the smurf attack ' but it uses UDP echo packets instead of ICMP echo packets to flood a target network. 
* Objectives: Amplify a DoS attack using UDP to flood the target. 
* Classification: Interruption
* Attack Flow:
1. Attacker sends a large amount of spoofed UDP echo traffic to broadcast addresses.
2. Network devices respond, generating a flood of traffic towards the spoofed IP (the victim).
* Known Tools: Scapy with custom scripts
* Mitigation:
1. Disable UDP echo and CHARGEN services.
2. Filter broadcast traffic at the router level.

## Land Attack

A land attack is a type of 
denial-of-service (DoS) attack where a system is targeted 
with TCP packets that have the same source and destination IP address and port number, causing the system to reply to itself and potentially crash or hang. 
* Objectives: Cause target systems to lock up by abusing the TCP/IP handling process. 
* Classification: Interruption
* Attack Flow:
1. Attacker sends a spoofed TCP SYN packet with matching source and destination IPs and ports.
2. Vulnerable systems lock up or crash when processing the packet.
* Known Tools: Visual Packet Builder
* Mitigation:
1. Update and patch operating systems.
2. Use 10S/IPS to detect and block land attack signatures.

## Consider the Real World Scenario

* Why is the foundational TCP handshake process a prime target for attackers?
* Why are attacks in Layer 4 inherently disruptive and how does this impact subsequent data exchanges?

## Knowledge Check

What is the main objective in a land attack?

A. Exhaust server resources.

B. Amplify a Dos attack using UDP.

C. Crash a system by sending malicious TCP packets.

D. Intercept or modify data during transmission.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

A TCP reset attack aims to exhaust server resources by initiating a large number of incomplete TCP handshakes.

<details><summary>Answer</summary>
  <pre>
  False - A TCP reset attack disrupts existing TCP connections by sending reset packets, while the description refers to a SYN flood attack which initiates many incomplete handshakes.
  </pre>
</details>

## Summary

* A TCP reset attack disrupts an established TCP connection by sending a counterfeit reset packet, which is best mitigated through encrypted TCP sessions and anomaly-based IDS.
* A SYN flood overwhelms a system by sending numerous SYN requests, depleting server resources.
* A fraggle attack is akin to a smurf attack but employs UDP echo packets to flood its target.
* A land attack sends malicious TCP SYN packets to vulnerable systems, causing them to crash or hang.

# Session to Application / OSI Layers 5-7 Attacks

## SSL / TLS Attacks

Some attacks, like BEAST, CRIME, and POODLE, target the security of Secure Socket Layer (SSL) and Transport Layer Security (TLS) protocols, aiming to exploit vulnerabilities or weaknesses to intercept or modify encrypted data during transmission. 
Objectives: Exploit vulnerabilities in SSL/TLS protocols to intercept or modify data.
Classification: Modification/Injection/Interruption
* Attack Flow:
1. Attacker positions themselves between the victim a11d server.
2. Attacker identifies used protocols and vulnerabilities in the protocol.
3. Exploits identified vulnerability in the protocol to decrypt or manipulate data.
* Known Tools: Custom scripts developed for each attack.
* Mitigation:
1. BEAST: Use TLS 1.2 or newer.
2. CRIME: Disable TLS compression.
3. POODLE: Disable SSLv3 support. 

## DNS Spoofing

DNS spoofing, also known as DNS cache poisoning, is an attack where false DNS responses are introduced into a DNS resolver's cache, causing it to redirect traffic to an attacker-controlled IP address. 
* Objectives: Misdirect users to malicious websites or intercept traffic by manipulating DNS responses. 
* Classification: Modification/Injection
* Attack Flow:
1. Attacker positions themselves between the victim and server.
2. Attacker poisons the DNS cache or intercepts DNS requests.
3. Responds with false IP addresses associated with requested domain names.
* Known Tools: dnsmasq, Ettercap
* Mitigation:
1. Use DNSSEC (DNS Security Extensions).
2. Implement secure DNS resolvers.

## DHCP Attacks

DHCP attacks involve malicious actors targeting the Dynamic Host Configuration Protocol (DHCP) to disrupt, intercept, or redirect network traffic by issuing rogue IP addresses or configurations. 
* Objectives: Interrupt or misroute network traffic by manipulating DHCP communications. 
* Classification: Interruption/Fabrication
* Attack Flow:
1. Attacker deploys rogue DHCP server or exhausts addresses in DHCP pool.
2. Network devices receive malicious configurations or can't acquire IP addresses.
* Known Tools: Yersinia, DHCPig
* Mitigation:
1. Enable DHCP snooping on switches.
2. Filter DHCP traffic on untrusted interfaces.

## NTP Attacks

NTP attacks exploit the Network Time Protocol (NTP) to amplify traffic in distributed denial-of-service (DDoS) attacks or to manipulate time synchronization for malicious purposes. 
* Objectives: Disrupt system operations relying on time or amplify DDoS attacks by reflecting traffic off NTP servers. 
* Classification: Interruption
* Attack Flow:
1. For disruption: Attacker sends malformed or falsified NTP traffic to change system time.
2. For reflection attacks: Attacker sends requests to NTP servers with a spoofed source IP (the victim's).
* Known Tools: ntpq, Metasploit NTP modules
* Mitigation:
1. Configure NTP servers to ignore requests from outside their designated network.
2. Regularly update and secure NTP software.

## NTP Authentication

The example on the right shows NTP MD5 authentication configuration. The same configuration is performed on the NTP server. Recently, a more secure NTP standard, NTS, was developed. The newer method uses TLS.

![NTP Authentication](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/NTP%20Authentication.png)

## Consider the Real World Scenario

* How do DNS spoofing and DHCP attacks pose significant threats to unsuspecting users in terms of data integrity and confidentiality?
* With the advent of more secure NTP standards like NTS, what transition challenges might DataGuard face when migrating from traditional to more secure time synchronization methods?

## Knowledge Check

Which attack involves manipulating DNS responses to redirect traffic to an attacker-controlled IP address?

A. DHCP Attack

B. NTP Attack

C. OSPF Spoofing

D. DNS Spoofing

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

In a DNS spoofing attack, the main goal is to exhaust addresses in the DHCP pool.

<details><summary>Answer</summary>
  <pre>
  False - In a DNS spoofing attack, the attacker provides false DNS responses. The goal is to redirect traffic, not to exhaust DHCP addresses.
  </pre>
</details>

## Summary

* SSL/TLS attacks (BEAST, CRIME, POODLE) aim to exploit vulnerabilities in encryption protocols, targeting the interception or alteration of data during transmission. Mitigation involves updating and disabling vulnerable protocols.
* DNS spoofing redirects traffic via manipulated DNS responses. Mitigation: Use DNSSEC and secure resolvers.
* DHCP attacks distribute rogue IP addresses/configurations. Mitigation: Employ DHCP snooping and filter untrusted traffic.
* NTP attacks target NTP to disrupt systems or amplify DDoS attacks. Mitigation: Restrict external requests and keep software updated.