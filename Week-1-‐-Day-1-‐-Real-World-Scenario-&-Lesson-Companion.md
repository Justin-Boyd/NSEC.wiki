# Scenario:

## Strengthening Network Security

You are an Information Security Analyst employed by DataGuard Solutions, a mid-sized technology company that specializes in providing data management solutions to various industries. The company handles substantial volumes of sensitive data, including client information, proprietary algorithms, and business strategies. Due to the sensitive nature of this data, concerns have arisen within the organization regarding its security.

Acknowledging these concerns, the leadership at DataGuard Solutions has recognized the critical importance of bolstering network security. They are dedicated to safeguarding the confidentiality, integrity, and availability of their data assets. As an Information Security Analyst, you are tasked with crafting a comprehensive strategy to effectively address these concerns and proactively fortify the network's security measures.

## Task 1: Define the Dependencies

* What are the key factors that influence the scenario?
* What are the resources needed to successfully navigate the scenario?
* What skills or knowledge must be acquired before tackling the scenario?
* What are the potential consequences of making certain decisions within the scenario?

## Task 2: Assess the Needs

* What skills or knowledge are needed to successfully address the needs of the scenario?
* What are the different perspectives or viewpoints that should be considered when addressing the needs of the scenario?
* What ethical considerations must be taken into account when addressing the needs of the scenario?

## Task 3: Create an Implementation Plan

* What are the main steps required to implement the solution to the scenario?
* What is the timeline for implementing the solution and why should you stick to this timeline?
* How can the implementation plan be evaluated to determine whether the solution was effective in addressing the scenario?

# Lesson Companion

## Network Security Foundations and Secure Management

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Networking Recap

1. What is the primary function of a network interface card (NIC)?
2. How would you define a switch and where is it commonly used within a network?
3. What role does a router play in network communication and which layer of the OSI model does it operate at?
4. Explain what a firewall is and its purpose within a network.
5. Define an end device and provide an example of one.
6. What is the role of an access point in a network and what type of network connection does it provide?
7. Why are devices like switches, routers, firewalls, and access points referred to as intermediary devices?
8. What does the routing process determine in a network and how do Layer 3 devices find the optimal route for traffic?
9. How does subnetting enhance IP-addressing efficiency, and what analogy is used to explain it?
10. Besides addressing efficiency, what other purpose does subnetting serve?
11. What is the primary function of VLANs in network management and security?
12. How do VLANs enable inter-VLAN communication and what is required to make it possible?
13. Describe the role of access-control lists (ACLs) in network traffic management.
14. What are access control entries (ACEs) and when are they examined?
15. What is the main function of servers in a network and how are they different from clients?
16. List five examples of commonly used server types and briefly describe the purpose of each.

## Redundancy Methods

1. What does redundancy mean in the context of network design and why is it important?
2. How can redundancy be established in a network, both physically and logically?
3. By default, which IP address do end devices use as their default gateway and what happens if it fails?
4. How do redundancy protocols ensure connectivity when a gateway router fails?
5. What are some examples of open-source and proprietary redundancy protocols mentioned in the text?
6. What is the primary purpose of a failover cluster in a network?
7. What is another term for a failover cluster and why is it essential for maintaining service availability?
8. In the failover cluster flow diagram, how does the load balancer function when a server fails?
9. How does load balancing help distribute network traffic among clustered servers and why is it important?
10. What are the three classifications of load balancers mentioned in the text and how do they differ?
11. How do load balancers contribute to ensuring continuity when a server becomes unavailable?
12. What benefits are associated with using a failure-resistant topology in network design?

## Network Secure Design and Systems

1. What is the primary goal of network security design?
2. What does the term “demilitarized zone” (DMZ) refer to in network security design?
3. How does a DMZ protect the internal network and which service types are typically located in the DMZ?
4. What is the purpose of a forward proxy server and where does it operate within a network?
5. How does a reverse proxy server differ from a forward proxy server in terms of its operation and location within a network?
6. What is the role of a mail relay server and what functions does it perform in email communication?
7. How do access-control lists (ACLs) enhance network security and what elements do they use to control traffic?
8. What is the primary function of a firewall in a network and where is it typically deployed?
9. In what areas of a network is a firewall placed in the firewall architecture depicted in the text?
10. How do intrusion prevention systems (IPS) and intrusion detection systems (IDS) differ in their functions and responses to network threats?
11. In the IPS/IDS architecture, where is the IPS positioned and what action does it take in response to threats?
12. What is the role of a web application firewall (WAF) in network security and what types of unwanted traffic does it block?
13. How is a WAF typically deployed in a network and where is it positioned in relation to the web server?
14. What do  the blue and red lines represent in the WAF architecture diagram?

## Authentication, Authorization, and Accounting

1. What does the AAA protocol stand for and what is its primary purpose in network security?
2. Name the three functional components of AAA security and briefly describe each one.
3. How is the AAA service provided and what are some standard protocols associated with it?
4. What is the purpose of authentication in the AAA framework and what are some methods used for authentication?
5. What is the difference between local and remote access in the context of system access?
6. In local authentication, where are user credentials stored and how is access granted?
7. Provide an example of local authentication.
8. How does remote authentication differ from local authentication and what is the benefit of remote authentication?
9. Provide an example of a situation in which remote authentication might be used.
10. Fill in the chart comparing local and remote authentication:
* Local - 
* Remote - 

## RADIUS and TACACS+

1. What is the significance of AAA protocols in network security?
2. Name two prominent AAA protocols mentioned in the text and briefly explain their roles.
3. What does the acronym "RADIUS" stand for and where is it commonly used?
4. Which network protocol does RADIUS use for its operations?
5. List some common features of the RADIUS protocol.
6. Why is Diameter mentioned as an alternative to RADIUS and what advantages does it offer?
7. What does the acronym "TACACS+" stand for and what is its primary purpose?
8. Where can TACACS+ be employed and which network protocol does it use?
9. Describe the key features of TACACS+ as mentioned in the text.
10. Fill in the chart comparing RADIUS and TACACS+ in terms of the network protocols they use, such as encryption, command authorization, and support for accounting:
* TACACS+ - 
* RADIUS - 
11. What are the four basic steps involved in configuring RADIUS for server-based AAA on a Cisco IOS device, as shown in the example?

## 802.1X Authentication

1. What is the purpose of the 802.1X security protocol as defined by IEEE standards?
2. Where can 802.1X operate in terms of network types and environments?
3. List some features of the 802.1X protocol mentioned in the text.
4. What are the three main components of the 802.1X protocol and what are their roles?
5. Describe the role of the supplicant in the 802.1X protocol.
6. Explain the role of the authentication server in the 802.1X protocol.
7. What is the Extensible Authentication Protocol (EAP) and why is it considered extensible?
8. Name a few common EAP methods used in authentication.
9. How does 802.1X use EAP packets and for what purposes can EAP be employed besides authentication?
10. Can you describe the general configuration steps to set up 802.1X (dot1x) on a Cisco IOS switch device?
11. What is the significance of the "authentication port-control auto" command in 802.1X configuration?
12. What is a port access entity (PAE) authenticator and how is it related to 802.1X configuration?