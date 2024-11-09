# Introduction to Firewalls

A firewall resembles a border or customs checkpoint. While border agents check travelers' documents to determine who can enter, a firewall analyzes data packets based on security policies to allow or deny entry. Firewalls are devices or software that filter or control traffic flow between networks and devices. A common application is to block external traffic sources or isolate specific devices from others in the internal network. In simple terms, firewalls define zone borders and act as a barrier that prevents unauthorized access to a network while allowing legitimate traffic to pass through.

## Firewall Misconceptions

* "A firewall is a router": Unlike routers, firewalls do not typically control where traffic should be directed; only if it should or should not pass.
* "A firewall is a VPN server": Whille firewalls and VPNs are both gateways into a network, the VPN server creates secure connections to a network, whereas a firewall filters incoming traffic before it enters.
* "A firewall is an IPS/10S": An IPS/IDS detects malicious activities; a firewall filters traffic based on set rules that can relate to non-malicious traffic.
* "A firewall is an anti-malware solution": While firewalls can block some malicious traffic based on policies and rules, they can't discover malware on a given system.

## Basic Working Principles

* Packet Filtering: A method where firewalls screen individual packets based on specific criteria like source IP, destination IP, source port, destination port, and the protocol used.
* State Inspection: A firewall can either treat each data packet in isolation, or take the the state of active connections into consideration.
* Proxying: A state in which the firewall acts as an intermediary between the user's computer and the internet, preventing direct contact between the two.

## Stateful vs Stateless Firewalls

The concepts of "stateful" and "stateless" refer to how a firewall processes packet information and makes decisions about what to allow through.
* Stateful firewalls use a "state table" and session data to track and analyze active connections. By monitoring packets, they make decisions based on the state and attributes of traffic, including whether it's part of an existing connection.
* Stateless firewalls do not track the state of active connections. They treat each packet independently. Filters are based on predetermined rules for 
source/destination IP, ports, and protocols.

## Host-Based vs Network-Based

Firewalls use policies to monitor and control network traffic; this can be done on individual devices or between the gateway and connected networks, protecting all the traffic.
* Firewalls that monitor device traffic and make decisions based on it. Host-based firewalls offer granular control for specific applications or processes on an individual device.
* Network-based firewalls are stand-alone appliances that protect devices and networks by monitoring traffic passing through them.

## Hardware vs Software Firewalls

Network-based firewalls are often considered the first line of defense as they examine incoming and outgoing traffic.
* Stand-alone devices that monitor and filter network traffic and are placed between a local network and the internet. They're optimized for traffic processing, resulting in less latency and offer a distinct barrier that's less prone to OS-specific vulnerabilities.
* Software firewalls are software-based and can be installed on various platforms. They offer intricate controls and can be easily integrated with other security tools.

## Commercial Firewalls

There are various vendors that offer firewall solutions as software or hardware, each combined with different services and support plans. Some of the common vendors are:
* Check Point
* Cisco ASA
* Palo Alto
* pfSense

## Consider the Real World Scenario

* Considering the various types of firewalls mentioned, which combination of hardware, software, host-based, and network-based firewalls can DataGuard offer large enterprises and which can it offer small businesses?
* Given the advancements in Al and ML, how might firewalls utilize these technologies to more effectively predict and counteract evolving cyberthreats?

## Knowledge Check

Where are network-based firewalls typically placed?

A. On individual devices.

B. Inside application software.

C. At the perimeter of a network.

D. On external storage drives.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Hardware firewalls run on general-purpose operating systems like Linux.

<details><summary>Answer</summary>
  <pre>
  False - Hardware firewalls are stand-alone devices that come with a dedicated operating system optimized for traffic processing.
  </pre>
</details>

## Summary

* Firewalls serve as barriers, preventing unauthorized access while permitting legitimate traffic.
* Common misconceptions about firewalls include confusing them with routers, VPN servers, IPS/IDS, and anti-malware solutions.
* Firewalls function using principles like packet filtering, state inspection, and proxying.
* The distinction between "stateful" and "stateless" firewalls revolves around how they process packet information.
* Firewalls can be categorized based on where they operate: Either on individual devices (host-based) or at network perimeters (network-based).
* The debate between hardware versus software firewalls hinges on factors like optimization for traffic processing and adaptability.
* Numerous commercial firewall solutions exist in the market, with vendors such as Check Point, Cisco ASA, Palo Alto, and pfSense leading the pack.

# Structure and Configuration of Firewall Rules

Firewall rules are predefined statements that determine whether network traffic should be allowed or blocked based on specific criteria. When network traffic attempts to pass through a firewall, it is compared against each rule in order until a match is found. If no rule matches, a default policy (typically to deny) will be applied.

## Firewall Actions

The resulting action of each rule can be one of the following:
* Accept/Allow: Allows traffic to pass through the firewall to its destination.
* Reject/Deny: Prevents traffic from passing with an error notification.
* Drop/Block: Prevents traffic form passing without a notification.

![Firewall Actions](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week4/Firewall%20Actions.png)

## Importance of Rule Order

The order matters! Packets arriving at the firewall are handled by the first rule in the table that they match. Improperly ordered rules can lead to security loopholes resulting in traffic that should have been blocked being accidentally allowed to pass through. Note: The more rules a firewall includes, the more system resources (CPU, 1/0, etc.) it will need to use.

## Rule Table Example

| # | Source | Destination | Service/Port | Action
| :---: | :---: | :---: | :---: | :---: |
| 1. | 192.168.1.1 | 10.0.0.2 | HTTP/HTTPS | Accept |
| 2. | 192.168.1.1 | Any | Any | Reject |
| 3. | 192.168.1.3 | 10.0.0.1 | Any | Accept |
| 4. | 192.168.1.3 | 10.0.0.0/24 | Any | Reject |
| 5. | 10.0.0.0/16 | 192.168.0.0/24 | 3389 | Reject |
| 6. | 192.168.0.0/24 | 10.0.0.0/16 | 3389 | Accept |
| 7. | Any | Any | Any | Drop |

## Fail Open vs Fail Close

As mentioned before, if the traffic does not match any defined rule, a default policy to either block or deny will be applied. Alternatively, if the firewall malfunctions, a similar consideration is applied:
* Fail-Open - Allows access even when the device is in a failed state, prioritizing availability over security.
* Fail-Close - Blocks access if the device is in a failed state; prioritizing security over availability.

## AI in Firewalls

Artificial intelligence has made significant impact on various technology domains, and firewall management is no exception. By integrating Al into firewalls, vendors can significantly improve their offerings. Here's some aspect of how Al can be implemented in firewalls:
* Adaptive Threat Detection 
* Automated Response 
* Predictive Analysis 
* Optimizing Firewall Rules 
* Reduced False Positives 
* User and Entity Behavior Analytics (UEBA)

## Introduction to pfSense

pfSense is an open-source network firewall distribution based on the FreeBSD operating system. It functions as a firewall and router and features a wide range of flexibility thanks to its packet filtering capabilities, VPN support, and extensive plugins. pfSense is uniquely designed for both home and enterprise use and can be a comprehensive security solution for many network setups.

## Features and Benefits

pfSense provides a web-based interface for easy management and is renowned for its reliabillity, robustness, and extensive feature set, including:
* VPN Support
* Captive Portal
* Load Balancing
* Traffic Shaping
* Reporting and Monitoring
* IDS/IPS Integration
* And Many More

## pfSense Setup

On first boot, pfSense requires you to set the interfaces for WAN, LAN, and any other VLANs or optional interfaces you have. Once interfaces are assigned, the pfSense WebConfigurator can be accessed from any device within the configured LAN.

![pfSense Setup](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week4/pfSense%20Setup.png)

## pfSense Initial Configuration

The pfSense WebConfigurator is a setup wizard that will guide you through the initial configuration, such as setting up the WAN connection, configuring LAN settings, and setting up a new admin password.

![pfSense Initial Configuration](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week4/pfSense%20Initial%20Configuration.png)

## Rule configuration

By default, LAN to WAN traffic is allowed, and incoming WAN to LAN traffic is blocked. Any additional rules must be set up through the web interface.

![Rule configuration](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week4/Rule%20Configuration.png)

A configuration of any rule will be composed of the following:
1. Select an interface on which rule will apply.
2. Define the sources of traffic to which the rule should be applied.
3. Define the destinations of traffic to which the rule should be applied.
4. Define the protocols and ports to which the rule should be applied.
5. Set up additional information such as rule names.

![Rule configuration](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week4/Rule%20Configuration%202.png)

## Cyberskills: Try It Yourself

Using ChatGPT, prompt Al to suggest some firewall rules by providing it with different considerations. In your prompts, specify "I'm using pfSense ... " and provide a use case, such as:
* I want to secure my server by allowing SSH access only from IPs in the management network. What will a firewall rule for this look like?
* What firewall rule should be set up to only allow HTTP and HTTPS traffic to my web server?
* I've set up a VPN server and I need to allow VPN traffic through port 1194 using the UDP protocol. What's the rule for this?

## Consider the Real World Scenario

* How can DataGuard ensure that their firewall rules remain updated, relevant, and properly organized, especially in an environment where cyberthreats are continually evolving?
* As businesses move towards multi-cloud and hybrid-cloud infrastructures, what challenges do firewalls face in such decentralized environments and how can DataGuard address those challenges?

## Knowledge Check

In what situation would a firewall be set to fail open?

A. When security is more important than availability.

B. When availability is more important than security.

C. When no rules match the incoming traffic.

D. When a specific rule matches the incoming traffic.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

The order of firewall rules doesn't matter as long as all required rules are present.

<details><summary>Answer</summary>
  <pre>
  False - The order of firewall rules is crucial as packets arriving at the firewall are handled by the first rule they match.
  </pre>
</details>

## Summary

* Firewalls use predefined rules to decide if network traffic should be permitted or blocked.
* The action resulting from firewall rules can be Accept, Reject, or Drop.
* The sequence of firewall rules is critical as the first matching rule will be applied.
* Firewalls may have a default policy, often set to deny, if no rule matches incoming traffic.
* During firewall malfunctions, they can be set to either fail open (prioritize availability) or fail close (prioritize security).
* AI integration in firewalls offers benefits like adaptive threat detection, predictive analysis, and optimizing rule configurations.
* pfSense is a renowned open-source firewall based on FreeBSD, offering a comprehensive suite of features such as VPN support, traffic shaping, and snort integration.
* By default, pfSense allows LAN to WAN traffic and blocks WAN to LAN traffic.

# Firewall Services & Features

## Firewall Integrated Services

Most modern firewall vendors will integrate additional networking services into their solutions. This is done for two main reasons:
* To improve the offering of their hardware/software and prevent the client from requiring additional solutions for different vendors.
* To provide additional information and insights for traffic control and filtering in the firewall itself.

![Firewall Integrated Services](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week4/Firewall%20Integrated%20Services.png)

## Examples of Integrated Services

* DNS - By integrating DNS services within a firewall, security policies and monitoring can be enforced both on domain names and IP addresses.
* DHCP - With DHCP services built into the firewall, administrators can gain better control over which devices are allowed on the network and can assign specific IP addresses or IP ranges.
* VPN - When a firewall incorporates VPN functionality, it provides users with secure remote access to the network through a single entry point.

## Features for Network Management

Firewalls are designed to examine, govern, and safeguard traffic while routers are responsible for directing the traffic to its destination. However, in situations where network security and detailed control over traffic is mandatory, the preferable option is to manage certain functionalities on the firewall rather than the router. Including:
* Network Address Translation (NAT)
* Port Forwarding
* Routing Capabilities

## Network Address Translation (NAT)

Network address translation (NAT) allows private IP addresses in an internal network to be translated to a public IP address when accessing external networks like the internet. This process not only conserves public IP addresses but also provides a layer of security as internal network structures are obfuscated from external observers.

## Port Forwarding

Port forwarding is a technique that directs incoming traffic on a specific external port to a designated internal IP address and port. This allows external devices to access services on internal networks, effectively bypassing the NAT mechanism for specific applications or services.

![Port Forwarding](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week4/Port%20Forwarding.png)

## Routing

Routing in a firewall will usually be used to determine static paths that network packets should tak,e based on their source and destination addresses. This allows the firewall to direct, manage, and potentially filter or modify traffic as it moves between different networks or segments, ensuring security and efficient data flow.

## Logging and Monitoring

As security controls, most firewalls will include robust logging and monitoring capabilities.
* Logging: Firewalls can be configured to capture specific details about each packet or event, storing this data in log files or forwarding it to a centralized logging system.
* Monitoring: Firewalls often provide basic monitoring capabilities through dashboards and alerts that are based on predefined criteria and can be set by the administrator.

![Logging and Monitoring](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week4/Logging%20and%20Monitoring.png)

## Purpose-Specific Firewalls

In parallel to the advancement of firewall technologies, some firewall solutions were adapted to address specific tasks and needs.
* Proxy Firewalls: Act as an intermediary between the user's computer and the internet, intercepting all incoming and outgoing data.
* Web Application Firewalls (WAFs): Focus on monitoring and controlling traffic related to specific web applications, services, or databases. WAFs filter requests, inputs, and outputs at the application layer.
* Unidirectional Firewalls: Designed for environments where data only flows in one direction, such as from an industrial control system to a business network.
* Cloud Firewalls: Specifically tailored for cloud environments, cloud firewalls monitor and control traffic moving in and out of different cloud resources.

## Architecture Considerations

The decisions regarding how many firewalls to use, which types to utilize, and where to place them will vary based on the architecture of the organizational network. Below are some of the considerations that may apply:
* What are the primary functions needed: Simple routing, traffic inspection, or both?
* Is there a need for a demilitarized zone (DMZ) and other network segmentation?
* How will the firewall or router handle VPN traffic, encryption, and user authentication?
* Can the chosen firewall handle expected traffic without causing bottlenecks?

## Consider the Real World Scenario

* Considering the hybrid nature of modern enterprise networks-with a mix of on-premises, cloud, and remote endpoints-how should firewalls be configured to ensure consistent security policies across all environments?
* Why might DataGuard need to offer purpose-specific firewalls, like cloud firewalls and WAFs, for businesses with complex digital infrastructures, such as hybrid cloud setups?

## Knowledge Check

What does network address translation (NAT) primarily facilitate?

A. Port Forwarding.

B. Conserving private and public IP addresses.

C. Routing Capabilities.

D. Centralized logging system.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

For which purpose is port forwarding primarily utilized?

A. To obfuscate internal network structures.

B. To allow external devices to access services on internal networks.

C. To determine static paths for network packets.

D. To intercept all incoming and outgoing data.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

## Summary

* Modern firewalls integrate additional services like DNS, DHCP, and VPN to enhance their offerings and provide better traffic control.
* Network address translation (NAT) conserves public IP addresses and offers a security layer by obfuscating internal network structures.
* Port forwarding directs specific, external traffic to designated internal IP addresses, bypassing NAT for certain services.
* Firewalls can possess routing capabilities to manage and direct traffic efficiently based on source and destination addresses.
* Robust logging and monitoring are essential features in firewalls to record details of traffic and offer real-time insights.
* Purpose-specific firewalls like proxy, WAFs, unidirectional, and cloud firewalls cater to unique networking needs.
* Architectural decisions around firewalls involve considering their primary functions, the potential need for DMZs, handling of VPN traffic, and ensuring optimal traffic flow without bottlenecks.

# NGFW & DPI

## What are NGFWs

A next-generation firewall (NGFW) is an advanced version of a traditional firewall that integrates standard firewall capabilities with modern network traffic filtering functionalities, such as deep packet inspection, intrusion prevention, and application awareness. Unlike traditional firewalls, NGFWs offer more granular control over network traffic and can identify and block complex threat.

## Deep Packet Inspection

Deep packet inspection (DPI) is a technology that analyzes the contents of data packets as they traverse a network, allowing for the identification, categorization, and management of traffic based on specific data or protocol patterns. Unlike basic packet filtering which only checks packet headers, DPI examines the data payload of the packet, enabling more granular control and detection of applications, threats, and content.

## Application Awareness

Application awareness allows firewalls to identify and control traffic based on specific applications rather than just ports, protocols, and session information. This feature allows for more granular security policies, ensuring that only sanctioned applications are allowed, while potentially harmful or non-compliant applications are blocked or restricted.

## Integrated Security

In traditional setups, if an intrusion prevention system is required, it will have to be set up separately and traffic will have to go through several systems. NGFW provides a more holistic approach that combines IPS/10S into the firewall and provides advanced threat protection by analyzing traffic for signs of malicious behavior and taking appropriate actions based on predefined policies.

## Sandboxing

NGFWs also provide advanced means to tackle threats in transit by isolating and running suspicious code or files in a controlled environment to evaluate their behavior without endangering the broader network. This ensures that potential threats are identified and neutralized before they can cause harm to the main system or network.

## SSL/TLS Inspection

NGFWs can be configured to decrypt and inspect encrypted traffic to identify threats, then re-encrypt the traffic before sending it to its destination. While being resource-heavy, this allows the NGFW to apply security policies and detect malicious content in encrypted sessions, and not just in the headers.

## Botnet Detection

NGFWs can identify and mitigate malicious botnet traffic and activities within a network. Leveraging signature-based analysis, behavioral analytics, and heuristics, NGFWs can detect known and evolving botnet threats, ensuring network security against automated cyberattacks and DDoS.

## NGFW Advantages Summary

| Features | NGFW Advantages | Traditional Firewall Limitations |
|     :---:      |     :---:      |     :---:      |
| Deep Packet Inspection (DPI) | Allows for more granular control and understanding of data traffic. | Mainly operates at the network layer, providing less detailed analysis. |
| Application Awareness | Control based on specific applications or functions within applications. | Limited to port and protocol-based filtering without understanding of specific applications. |
| Integrated Security | Includes intrusion prevention systems (IPS) and other functionalities. | Typically requires separate IDS/IPS systems for intrusion detection/prevention. |
| Sandboxing | Allows for isolation and analysis of risks before malware propagation and data exfiltration. | Has no means of identifying risks of malware propagation or data exfiltration other than blacklisted addresses. |
| SSL/TLS Inspection | Decrypts and analyzes encrypted traffic for threats. | Cannot inspect encrypted traffic without additional solutions. |
| Botnet Detection | Can detect and block botnet-related traffic, reducing risks of malware propagation and data exfiltration. | May not have dedicated botnet detection capabilities or requires additional configurations or solutions. |

## Consider the Real World Scenario

* Given the increasing reliance on encrypted traffic, how critical is SSL/TLS inspection in ensuring the security of our clients' networks?
* Considering the threat of botnets in the modern digital landscape, how can NGFWs' botnet detection capability significantly mitigate potential damage to DataGuard clients?

## Knowledge Check

Why might SSL/TLS inspection be considered resource-heavy?

A. Because it only checks packet headers.

B. Because it decrypts and inspects encrypted traffic.

C. Because it requires external storage.

D. Because it only identifies applications.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Traditional firewalls can inherently inspect encrypted traffic without additional solutions.

<details><summary>Answer</summary>
  <pre>
  False -  Traditional firewalls cannot inspect encrypted traffic without additional solutions, whereas NGFWs have SSL/TLS inspection capabilities to analyze encrypted traffic.
  </pre>
</details>

## Summary

* Next-generation firewalls (NGFWs) offer more advanced capabilities than traditional firewalls, integrating functionalities like deep packet inspection, intrusion prevention, and application awareness.
* Deep packet inspection (DPI) examines the data payload of packets, enabling fine-grained control over traffic.
* Application awareness empowers firewalls to regulate traffic based on specific applications, not just basic port or protocol data.
* NGFWs incorporate security features like intrusion prevention systems (IPS), providing a holistic security solution.
* Sandboxing in NGFWs helps isolate suspicious code or files, analyzing their behavior in a controlled environment.
* SSL/TLS inspection in NGFWs allows for the decryption, analysis, and re-encryption of encrypted traffic to detect potential threats.
* NGFWs have specialized botnet detection capabilities, enabling them to identify and counter botnet-related traffic.