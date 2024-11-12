# Networking Recap

## Networking Devices

A network functions through the collaboration of various devices. The table below presents a list of these common devices along with their descriptions:

| Device | Description |
| :---         | :---         |
| Network Interface Card (NIC) | A hardware component within a device that provides network access capabilities. |
| Switch | Layer 2 communication device (within a LAN). |
| Router | Layer 3 communication device that interconnects two or more LANs. |
| Firewall | Hardware or software that filters traffic. |
| End Device | A node on a computer network that serves as a source or a destination point. |
| Access Point | A device that provides a wireless network connection (WLAN). |

Switches, routers, firewalls, and access points are intermediary devices that connect end devices to the network and control data flow.

## Routing Process

The routing process guides traffic to its destination network by Layer 3 devices. These devices use routing tables to determine the best path and forward packets to the next hop on the way to their destination.

## Subnetting

Subnetting boosts IP addressing efficiency by splitting networks, distributing traffic, and enhancing security policy distribution. It's like dividing a large group into smaller teams for better organization. The following is an example of subnetting a class C network address into three subnets.

![Subnetting](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Subnetting.png)

## VLANs

VLANs in administrative networks serve key roles:
* Divide large networks for easier administration and improved security.
* Isolate traffic securely, necessitating routers for inter-VLAN communication.
* Decrease the network resources wasted when broadcasting is used.
* Ensure controlled communication outside the VLAN, since each VLAN functions as a distinct network.

![VLANs](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/VLANs.png)

## Access Control List

ACLs are essential for secure and efficient traffic management.
* Access-control lists (ACLs) filter traffic based on criteria like addresses, protocols, and ports. They are manually configured to allow or block traffic using permit or deny statements.
* Access control entries (ACEs) are statements within the ACLs that are inspected upon packet arrival. When the conditions within the ACE are met, the traffic is either allowed or blocked based on the rules configured in the ACE.

## Servers

Servers manage network resources, respond to client requests, and host various services. They are dedicated to their intended functions. Clients can interact with multiple servers for different services. Common server examples include:

| Server Type | Description |
| :---         | :---         |
| Web | Hosts web pages. |
| Database | Stores user or company-related data. |
| Mail | Enables email communication among clients. |
| Communication | Facilitates communication among devices and networks. |
| Application | Enables users to run applications on the web without installing them. |

## Consider the Real World Scenario

* How can DataGuard Solutions implement VLANs to improve the security of their network?
* How can DataGuard Solutions use ACLs to control traffic on their network?
* How can DataGuard Solutions utilize subnetting as both an efficiency enhancing measure and as a security strategy?

## Knowledge Check

Which network device is responsible for connecting networks at Layer 3 and determining the optimal route for data packets?

A. Network Interface Card (NIC)

B. Switch

C. Router

D. Firewall

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is the primary function of VLANs in a network environment?

A. Providing wireless network connections.

B. Filtering inbound and outbound traffic.

C. Hosting web pages and databases.

D. Dividing large networks into well-organized segments.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

## Summary

* Network devices collaborate to enable network communication, such as NICs, switches, routers, firewalls, access points, and end devices.
* Layer 3 devices, such as routers, determine optimal routes for traffic and forward packets using routing tables.
* Subnetting divides networks for efficiency and security, distributing traffic load and enabling easier security policy distribution.
* VLANs divide large networks into organized segments, enhancing structure and security. They require routing for inter-VLAN communication.
* Access-control lists (ACLs) filter traffic based on criteria to control traffic flow and ensure secure networking.
* Servers manage network resources and respond to client requests, hosting web, database, mail, communication, and application services, among others.

# Redundancy Methods

Redundancy in a network ensures reliability by creating backup pathways or components. When a primary element fails, alternative routes or resources prevent downtime. Redundancy can be achieved physically (duplicate hardware) or logically (backup routes).

## Virtual IP

End devices are configured with a single default gateway IP address by default. However, if the router that is assigned as a gateway fails, the connected end devices will lose connectivity beyond their local subnet. Redundancy protocols allow multiple routers in a subnet to share a virtual IP address which can be assigned as a default gateway for end devices. This ensures connectivity if a gateway router fails. The figure shows router redundancy using a single virtual IP as the default gateway:

![Virtual IP](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Virtual%20IP.png)

## Failover Cluster

A failover cluster is a group of multiple servers functioning as a single system, thereby ensuring uninterrupted service through automatic failover. If one server encounters an issue, another takes over swiftly, maintaining service availability. This setup is also called a high-availability cluster. Failover clusters offer high availability for applications and services. Servers are interconnected and share storage. Clients request services via a load balancer, which redirects requests to another server if one fails.

![Failover Cluster](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Failover%20Cluster.png)

## Load Balancer

Load balancing evenly distributes network traffic among servers in a cluster, preventing overload. When a server fails, requests are redirected to working servers, ensuring continuity. Load balancers come in two types: Physical (hardware) and virtual (software). Employing a failure-resistant topology benefits applications, users, and organizations.

![Load Balancer](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Load%20Balancer.png)

## Consider the Real World Scenario

* What benefits would a failover cluster provide DataGuard Solutions in terms of ensuring continuous availability for their data management services?
* How would the implementation of load balancers, whether hardware or software, help DataGuard Solutions manage surges in client requests and prevent server overload?

## Knowledge Check

Virtual IP addresses are used to ensure that connected devices do not lose connectivity if the default gateway fails.

<details><summary>Answer</summary>
  <pre>
  True - Virtual IP addresses are used by redundancy protocols to ensure that connected devices can still communicate with the network even if the default gateway fails.
  </pre>
</details>

Which of the following describes a failover cluster?

A. A single server system designed for efficient load balancing.

B. A network configuration that ensures redundant hardware.

C. An arrangement where servers collaborate as a unified system.

D. A method for isolating servers to minimize downtime.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

## Summary

* Redundancy means creating backup pathways or components within a network to ensure reliability. It can be established physically (by duplicate hardware) or logically (by using backup routes).
* Virtual IP addresses are used by redundancy protocols to ensure that connected devices can still communicate with the network even if the default gateway fails.
* A failover cluster is a group of two or more servers working together as a single system to ensure seamless service delivery by enabling automatic fail over.
* Load balancers evenly distribute network traffic among clustered servers to prevent servers from becoming overwhelmed with client requests.

# Network Secure Design and Systems

Network security design is the process of planning and implementing measures to protect computer networks from unauthorized access, breaches, and cyberthreats. The objective is to effectively mitigate security risks.

## DMZ

A demilitarized zone (DMZ) safeguards the internal network by isolating it from external traffic. Databases are in the LAN, web servers in the DMZ, and clients in a WAN. The DMZ is where external users first access the network. Devices providing sensitive services should not be placed in the DMZ due to internet exposure, while public web servers are often placed there. The following is an illustration of the DMZ architecture:

![DMZ](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/DMZ.png)

## Network Security Systems

Network security systems are the hardware and software that are used to protect computer networks from unauthorized access, breaches, and cyberthreats.

## Forward Proxy vs Reverse Proxy

A proxy server acts as a mediator between clients and servers, hiding the origin of server requests. It's used for anonymity, DDoS protection, and load balancing by companies.
* Forward Proxy: Connects private network computers to the public internet, serving as the exit point for accessing external resources.
* Reverse Proxy: Acts as a single entry point for external systems to access private subnet resources.

![Forward Proxy vs Reverse Proxy](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Forward%20Proxy%20vs%20Reverse%20Proxy.png)

## Mail Relay Server

Mail relay servers utilize SMTP to store and forward messages, ensuring the delivery of emails from the sender to the receiver. They act as middlemen, verify the sender's identity, and encrypt messages between the source and destination. Mail relay servers can also be used for anti-spam, allow and deny lists.

## Network ACL

Access-control lists (AC Ls) act as a security layer that controls traffic on one or more subnets. The ACL operates with IPs, ports, protocols, and wildcard rules to oversee and control incoming and outgoing traffic. It enforces rules that determine traffic allowances or restrictions, taking into account ports, protocols, and source and destination IP addresses.

## Firewall

A firewall is a network security system that monitors and controls incoming and outgoing traffic. It allows specific types of traffic while blocking unauthorized access. Firewalls are typically deployed at Layer 3 (Network Layer) to control network communication, securing connections between internal and external networks, like the internal network and the internet. In the diagram, firewalls in the DMZ filter LAN-bound and WAN-bound traffic:

![Firewall](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Firewall.png)

## IPS & IDS

Intrusion prevention systems (IPSs) and intrusion detection systems (IDSs) work with predefined rules based on traffic analysis to detect network attacks.
* IPSs monitor and analyze network traffic for malicious activity. They can block or drop packets to prevent or mitigate attacks.
* IDSs monitor and analyze network traffic for malicious activity.

In this diagram, the IPS stops threats placed between the switch and the firewall. The IDS on the switch listens for threats.

![IPS & IDS](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/IPS%20%26%20IDS.png)

## IPS & IDS Differences

| Aspect | Intrusion Prevention System (IPS) | Intrusion Detection System (IDS) |
| :---         | :---         | :---         |
| Function | Monitors, analyzes, and prevents attacks. | Monitors and detects attacks, generating alerts. |
| Response | Actively blocks or drops malicious traffic. | Generates alerts for human response. |
| Real-Time Action | Takes immediate action to prevent attacks. | Alerts administrators to respond manually. |
| Proactivity | Proactive defense mechanism. | Reactive detection mechanism. |
| Primary Focus | Prevents attacks from reaching targets. | Identifies and notifies about threats. |
| Human Intervention Required | No (automated prevention). | Yes (manual response and mitigation). |

## Web Application Firewall (WAF)

A web application firewall (WAF) filters and blocks unwanted HTTP/HTTPS traffic based on predefined rules to and from a web server. For example, if someone attempts to insert a harmful script like "<script></script>" into a request, the WAF detects and stops the threat, protecting the application. A WAF can be a stand-alone device or server plug-in, usually positioned between the firewall and web server.
* Blue line: Legitimate traffic.
* Red line: Malicious traffic.

![Web Application Firewall (WAF)](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Web%20Application%20Firewall.png)

## Consider the Real World Scenario

* How could DataGuard Solutions enhance their network security by implementing a demilitarized zone (DMZ)?
* Explain the roles of IPS and IDS in strengthening network security for DataGuard Solutions. What are the key differences in their functions and responses to network attacks?
* How can a WAF be utilized to enhance the security of DataGuard Solutions' web applications against common online threats and vulnerabilities?

## Knowledge Check

Intrusion prevention systems (IPS) solely monitor network traffic and generate alerts, while intrusion detection systems (IDS) actively block and drop malicious traffic.

<details><summary>Answer</summary>
  <pre>
  False - In contrast to IDSs, IPSs actively block malicious traffic in real-time, rather than solely monitoring and generating alert.
  </pre>
</details>

A forward proxy operates on the server-side, intercepting requests from clients and serving as an intermediary between clients and servers.

<details><summary>Answer</summary>
  <pre>
  False - A forward proxy works on the client-side, serving as an intermediary between clients and external servers, intercepting requests.
  </pre>
</details>

## Summary

* Network security aims to protect against unauthorized access and cyberthreats.
* A DMZ enhances security by isolating external services. 
* Security systems include hardware and software.
* Forward proxies are client-side; reverse proxies are server-side.
* Mail relay servers use SMTP for forwarding and sender verification.
* ACLs control traffic based on IPs, ports, and protocols.
* Firewalls monitor and control traffic, preventing unauthorized access.
* IPSs block malicious traffic; IDSs generate alerts.
* WAFs filter unwanted HTTP/HTTPS traffic, mitigating threats.
* WAFs are placed behind firewalls and in front of web servers.

# Authentication, Authorization, and Accounting (AAA)

Authentication, authorization, and accounting (AAA) is a vital framework in network security that allows admins to manage access, control users, and track audits. AAA security has three functional components:
* Authentication: The process of verifying a user's identity.
* Authorization: The process of determining what resources a user can access.
* Accounting: This is the process of tracking user activity.

The AAA service is provided by dedicated servers and standard protocols, such as RADIUS and TACACS+.

## System Access

To ensure users are who they say they are, users must declare their identities to gain access. Users can use usernames, passwords, token cards, security questions, and biometrics to gain access. This process is known as authentication. Access can be local or remote, including login pages, SSH, and Remote Desktop Protocol.

## Local Authentication

Local authentication stores user credentials on devices like PCs, switches, routers, and firewalls. The Security Account Manager (SAM) is a database found on Windows-based computers that verifies credentials when a user logs into a computer. An example of local authentication is when a user logs into their computer using their username and password. A local database checks the username and password to gain access to the computer.

## Remote Authentication

Remote authentication involves storing user credentials on a remote server for authentication. Devices ask the server to authenticate users based on the user data stored on the server. This method allows centralization of stored usernames and passwords. An example of remote authentication would be a PC password checked against Active Directory in a domain environment.

## Local vs Remote Authentication

Below is a comparison of local vs. remote authentication:
| Local | Remote |
| :---         | :---         |
| Managed on each device individually. | Central management. |
| Secured on each device individually. | Central security. |
| Configures users on each device individually. | Central user configuration. |

## Consider the Real World Scenario

* How can implementing the authentication, authorization, and accounting (AAA) framework enhance network security for DataGuard Solutions? Provide examples of how AAA's components contribute to protecting sensitive data.
* What are the advantages of using remote authentication instead of local authentication for DataGuard Solutions' network access?

## Knowledge Check

Which AAA component involves tracking and auditing user activity within a network?

A. Authentication

B. Authorization

C. Accounting

D. Advertising

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Remote authentication stores user credentials locally on each device for authentication.

<details><summary>Answer</summary>
  <pre>
  False - Remote authentication stores credentials on a central server, improving security and simplifying management by reducing reliance on local storage.
  </pre>
</details>

## Summary

* The AAA protocol is a fundamental framework in network security. AAA components include authentication, authorization, and accounting.
* Authentication is the process of verifying a user's identity.
* Authorization is the process of determining what resources a user can access.
* Accounting is the process of tracking user activity.
* Users declare their identities to gain access to systems and networks. This process is known as authentication.
* Local authentication involves storing user credentials on the devices they are trying to access.
* Remote authentication involves storing user credentials on a remote server.
* Local authentication is generally considered more secure, but remote authentication is easier to manage.

# RADIUS and TACACS+

## AAA Protocols

AAA forms the cornerstone of user authentication and authorization across networks. RADIUS and TACACS+ are prominent protocols in AAA. To ensure secure access management, RADIUS and TACACS+ provide seamless communication between clients and servers.

## What Is RADIUS?

Remote Authentication Dial-In User Service (RADIUS) is a network protocol that offers centralized AAA services for network access, often used in remote access like wireless networks (Wi-Fi) and VPN, as well as in local networks. RADIUS uses UDP for its operations.

## RADIUS Features

Common RADIUS features include:
* Operates on multiple platforms.
* Can be standalone or on an existing system.
* Integrates with Active Directory.
* Suitable for wired and wireless networks.
* Allows Cisco routers to authenticate via Microsoft servers.
* Originally developed to authenticate via Layer 2.
* Only encrypts the password in the packet.
* UDP ports 1812/1813 or 1645/1646.

RADIUS is also a common authentication protocol utilized by the 802.1 X security protocol. The 802.1 X protocol is discussed later in this chapter.

## RADIUS Alternative

It's worthwhile to note that RADIUS has alternatives, such as Diameter. This alternative has gained popularity for its enhanced capabilities and scalability in modern network environments. Diameter offers improvements over RADIUS, rendering it a consideration for organizations seeking more advanced AAA solutions.

## What IS TACACS+

Terminal Access Controller Access-Control System Plus (TACACS+) is an additional network protocol developed by Cisco that provides centralized AAA services for network access. It is designed for a wide range of applications, including network access, device management, and application access. TACACS+ can be employed in diverse network setups, from small-scale to enterprise environments. TACACS+ uses TCP for its operations.

## TACACS+ Features

Common TACACS+ features include:
* Supported by Cisco and other vendors.
* AAA is implemented as separate functions.
* Encrypts the entire packet.
* TCP port 49.

A Cisco switch can authenticate and authorize administrative access via a TACACS+ server.

## RADIUS vs TACACS+

Below is a compassion between RADIUS and TACACS+
| TACACS+ | RADIUS |
| :---         | :---         |
| Uses TCP. | Uses UDP. |
| AAA functions are independent. | Authentication and authorization are combined. |
| Encrypts the entire packet. | Only encrypts the password in the packet. |
| Supports command authorization. | Does not support command authorization. |
| Supports accounting. | Supports more accounting details. |
| Supported by Cisco and other vendors. | Open standard. |
| Commands are logged. | Commands are not logged. |

## AAA Configuration Example

The configuration process for server-based AAA for TACACS+ and RADIUS is similar to a Cisco IOS device. This example demonstrates how to configure RADIUS using a few basic steps:
1. aaa new-model enables AAA in the device.
2. radius-server sets the server IP and pre-shared key.
3. aaa authentication sets the device to use AAA for login and enable, via RADIUS.

![AAA Configuration Example](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/AAA%20Configuration%20Example.png)

## Consider the Real World Scenario

* How could the implementation of RADIUS and TACACS+ protocols help DataGuard Solutions enhance the security of their sensitive data?
* Considering the different features of RADIUS and TACACS+, which protocol might be more suitable for DataGuard Solutions' diverse network environments, including remote and local access needs?

## Knowledge Check

RADIUS uses TCP for its operations.

<details><summary>Answer</summary>
  <pre>
  False - RADIUS uses UDP for its operations.
  </pre>
</details>

TACACS+ supports command authorization.

<details><summary>Answer</summary>
  <pre>
  True -  TACACS+ supports command authorization, meaning that it can be used to control which commands a user is allowed to execute on a network device.
  </pre>
</details>

## Summary

* RADIUS and TACACS+ are two popular protocols used for AAA (authentication, authorization, and accounting).
* Diameter is an alternative AAA protocol that has gained popularity for its improved capabilities and scalability compared to RADIUS.
* RADIUS is a simpler protocol that is commonly used for remote access scenarios, while TACACS+ is a more complex protocol that can be userd for a wider range of applications.
* RADIUS uses UDP for its operations, while TACACS+ uses TCP.
* RADIUS only encrypts the password in the packet, while TACACS+ encrypts the entire packet.
* RADIUS does not support command authorization, while TACACS+ does.
* Both RADIUS and TACACS+ can be used to track user activity on the network.

# 802.1X Authentication

802.1X is a security protocol defined by the Institute of Electrical and Electronics Engineers (IEEE). This security protocol authenticates users and devices seeking network access, applicable in wired or wireless LANs, campuses, and enterprises. 802.1X features include:
* Access Control: Secure, identity-based access control.
* Network Security: Ensures security with minimal disruption.
* Intelligent and Flexible: Secure operation.

## 802.1X Components

802.1X has three components:
* Supplicant: The device that wants to connect to the network.
* Authenticator: The device that controls network access.
* Authentication Server: The device that verifies the supplicant's identity. 

## EAP

The Extensible Authentication Protocol (EAP) is an authentication framework that transports request and response parameters. EAP is extensible and new methods can be added as needed. Some common EAP methods include EAP-MD5, EAP-TLS, and EAP-PEAP.

802.1X and EAP
* 802.1X encapsulates data and parameters in EAP packets. EAP is used for more than just authentication . It can also be used for authorization, accounting, and other purposes.

## 802.1X Process

The steps below explain the server-client authentication process and how challenge and response authentication works:
* Step 1: The authenticator sends an EAP Request/Identity to the supplicant.
* Step 2: The supplicant sends an EAP Response/ Identity to the server via the authenticator.
* Step 3: The server sends a challenge back to the supplicant via the authenticator (EAPOL).
* Step 4: The supplicant responds to the server challenge via the authenticator.
* Step 5: The server allows or blocks the supplicant.

## dot1x Configuration Example

The following are general configuration steps to set up dot1x (another name for the 802.1x protocol) on a Cisco IOS switch device.
1. Enable AAA and configure RADIUS.
2. Enable global 802.1X port-based authentication with dotlx system-auth-control.
3. Create an 802.1X method list with aaa authentication dotlx.
4. Enable 802.1X on the port with authentication port-control auto under interface mode.
* Note: A port must be defined as access or trunk to work with 802.1x.
5. Set the port as a PAE authenticator with dotlx pae authenticator.

![dot1x Configuration Example](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/dot1x%20Configuration%20Example.png)

## Consider the Real World Scenario

* How does implementing 802.1X authentication benefit DataGuard Solutions' security strategy for their sensitive data?
* Describe the roles of the supplicant, authenticator, and authentication server in the 802.1X authentication process for DataGuard Solutions.

## Knowledge Check

Which of the following is the main component of 802.1X that controls network access?

A. Supplicant

B. Authenticator

C. Authentication server

D. EAP

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

EAP is an authentication protocol that is used by 802.1X.

<details><summary>Answer</summary>
  <pre>
  True - EAP is an authentication framework utilized by 802.1X that enables flexible authentication methods within its protocol, including EAP-MD5, EAP-TLS, and EAP-PEAP.
  </pre>
</details>

## Summary

* 802.1X is a security protocol by IEEE for authenticating users and devices on networks.
* 802.1X components include a supplicant, authenticator, and authentication server.
* A supplicant is the device requesting access that submits credentials to the authenticator.
* The authenticator controls network access, relays credentials, and performs local authentication.
* The authentication server verifies identity and grants/denies network access.
* The Extensible Authentication Protocol (EAP) is a framework used by 802.1X for flexible authentication methods.