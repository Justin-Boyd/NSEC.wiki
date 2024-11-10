# Basic VPN Concepts

A virtual private network (VPN) is a technology that creates secure and encrypted connections over a less secure network, such as the public internet. Using a VPN ensures the data transmitted is shielded from unauthorized access by hackers, government agencies, or other third parties, even if they can intercept it. According to VPN provider statistics, billions of users use VPN to access the internet, with an estimated 30% using VPN for personal or business purposes.

## VPN Use Case Examples

VPNs can be implemented to address both business and personal needs:
* An international hotel guest needs to make an urgent online bank transaction. However, the traveler knows the hotel's public Wi-Fi is unsecure and might be susceptible to eavesdropping. To avoid a potential interception, the traveler uses a VPN service, making the traffic indecipherable to any potential malicious actors on the hotel's network.
* A New York-based company opened a branch in California. The company could use a VPN to connect both sites and give employees in both locations secure access to file servers, databases, and intranet sites without replicating IT infrastructure. This creates a secure tunnel between both offices, which acts as a local network.

## Additional VPN Features

Provide Access to Restricted Content
* VPNs serve as a tool for businesses to provide employees with secure access to the corporate network and its resources, regardless of their physical location. When an encrypted tunnel is established between an employee's device and the company's internal network, it allows access to company resources as if the employee were physically present in the office without requiring those resources to be exposed to the public.

Provide Privacy and Anonymity
* VPNs mask the IP addresses and identifiers of its connected users, replacing them with those of the VPN server, resulting in a connection that appears to be coming from a different location and a different device. VPNs effectively bypass geo-restrictions, also called geo-blocking, and other limitations imposed by service and content providers, providing anonymity and rendering certain actions virtually untraceable.

##  Consider the Real World Scenario

* Considering DataGuard's initiative, how does the integration of VPNs address the challenges of a growing remote workforce and their need for secure connectivity?
* In DataGuard's scenario, apart from secure data transmission, what additional benefits would the company gain by establishing a VPN connection between its main office and branch?

## Knowledge Check

What is the primary purpose of a VPN?

A. Increase internet speed.

B. Provide a secure and encrypted connection over a less secure network.

C. Offer free internet access.

D. Broadcast Wi-Fi signals.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Using a VPN ensures that transmitted data is safe from hackers even if they intercept it.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* A VPN creates secure, encrypted connections over less secure networks, like the public internet, protecting data from unauthorized access.
* Statistics indicate that around 30% of internet users employ VPNs for various purposes, including personal and business use.
* Real-life VPN applications include travelers securing their data on public Wi-Fi and businesses connecting remote offices via a secure tunnel.
* VPNs enable access to restricted content, letting employees securely tap into company resources irrespective of their physical location.
* They also ensure user privacy and anonymity by masking and substituting user IP addresses, facilitating the bypassing of gee-restrictions and making certain actions virtually untraceable.

# VPN Protocols

## How VPNs Work

When a user connects to a VPN, a secure "tunnel" is created, through which all sent data is encrypted at the originating end and decrypted at the terminating end. The remote server also masks the original IP address, giving the impression to external observers that the user's data is coming from the location of the VPN server rather than the user's actual location.

![How VPNs Work](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/How%20vpns%20Work.png)

## Tunneling

In the physical world, tunnels overcome barriers or boundaries that would otherwise be impossible to cross. Likewise, tunnels in networking are used to transmit data across a network using protocols not natively supported by that network. Tunneling accomplishes this by wrapping packets corresponding to one protocol in packets corresponding to another protocol, allowing them to be transmitted. This process is known as "encapsulation".

## Encapsulation and Decapsulation

The process of tunneling consists of three main steps:
* Encapsulation - The original packet, which could be an IP packet, is taken and encapsulated, adding another set of packet headers.
* Transmission - The encapsulated packet is then transmitted through the tunnel across the internet or an intermediary network.
* Decapsulation - At the receiving end of the tunnel, the encapsulated packet is decapsulated, removing the additional headers and retrieving the original packet, which is then forwarded to its intended destination.

Note: During this process, the data can also be encrypted and decrypted for security purposes at both encapsulation and decapsulation.

## Split Tunnel

Split tunneling is a method that allows a user to access multiple networks at the same time instead of routing all the user's internet traffic through the VPN. In such a setup, only the traffic designated for the corporate network goes through the VPN tunnel, while all other traffic goes directly to its destination without entering the VPN.

![Split Tunnel](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/Split%20Tunnel.png)

## VPN Tunneling Protocols

Tunneling protocols create a tunnel between two points on a network. While they can encapsulate data packets, they don't inherently encrypt the data and have to be paired with encryption protocols.
* Point-to-Point Tunneling Protocol (PPTP): An older VPN protocol developed by Microsoft that offers fast speeds but is considered less secure than its alternatives; this protocol is outdated and no longer used.
* Layer Two Tunneling Protocol (L2TP): A tunneling protocol that encapsulates data but doesn't inherently provide encryption. Commonly paired with IPsec to offer a secure VPN connection.
* Internet Key Exchange version 2 (IKEv2): A protocol developed by Microsoft and Cisco that is known for its speed and stability. It's used along with IPSec to handle negotiation and authentication and is especially adept at re-establishing lost connection.

## VPN Protocols with Integrated Security

Protocols with integrated security encapsulate and encrypt data, offering a combination of privacy and security. The most popular ones include:
* Internet Protocol Security (IPsec): A suite of protocols that secure IP communications by authenticating and encrypting IP packets. It is often used alongside other protocols, like L2TP or IKEv2.
* Secure Socket Tunneling Protocol (SSTP): Developed by Microsoft and integrated with Windows, this protocol leverages SSL/TLS encryption, offering robust security.

## Open-Source VPN Protocols

The source code for open-source protocols are publicly available, allowing the community to review, contribute to, and audit the code.
* OpenVPN: A widely-used, open-source VPN protocol that leverages SSL/TLS encryption and offers a good balance between security and performance.
* WireGuard: A newer VPN protocol designed to be more lightweight and straightforward than existing protocols, focusing on simplicity and efficiency.

## OpenVPN Setup

When connecting to a VPN server, you must set up a VPN client and provide it with parameters or a configuration file that defines how the VPN connection will be established and maintained. While Windows already has a built-in VPN client which can be configured via the system settings, an additional VPN client like OpenVPN can be installed. OpenVPN has a graphical user interface and can be easily configured by providing it with .ovpn configuration files.

## VPN Configuration

The specific parameters can vary depending on the VPN protocol and software being used, but the following are some of the main parameters commonly found in VPN configuration files:
* Remote Server Address: The IP address or domain name of the VPN server to which the client will connect.
* Port Number: Specifies the port on which the VPN server is listening.
* Protocol: The type of VPN protocol used (e.g., OpenVPN, L2TP, PPTP, IPsec, etc.).

![VPN Configuration](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/VPN%20Configuration.png)

* Encryption Algorithm: Specifies the cryptographic algorithm to be used for data encryption (e.g., AES-256, AES-512, etc).
* Authentication Method: Defines how the client and server verify each other's identity.
* Certificate Files: If the VPN uses SSL/TLS for security, it will likely require paths to client, server, and CA (Certificate Authority) certificates.
* Key Files: Some VPNs require paths to private key files used in the encryption and decryption process.

![VPN Configuration](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/VPN%20Configuration%202.png)

## Consider the Real World Scenario

* In what situations might the use of split tunneling be more beneficial than routing all of a user's traffic through a VPN?
* Considering DataGuard's needs, how do the different VPN protocols mentioned cater to varying security and performance requirements?

## Knowledge Check

What does encapsulation in tunneling refer to?

A. Encrypting data packets.

B. Wrapping packets of one protocol inside the packets of another.

C. Splitting a data packet into multiple smaller packets.

D. Directly sending data packets without any alterations.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Tunneling protocols like L2TP and PPTP inherently encrypt data packets.

<details><summary>Answer</summary>
  <pre>
  False - While L2TP and PPTP are tunneling protocols, they do not encrypt data; encryption is often added through other protocols like IPsec.
  </pre>
</details>

## Summary

* VPNs create a secure "tunnel," ensuring all data sent through it is encrypted at the originating end and decrypted at the terminating end.
* Tunneling in networking overcomes barriers by encapsulating data packets of one protocol within another, enabling their transmission across networks that don't natively support the encapsulated protocol.
* The process of tunneling includes encapsulation, transmission, and decapsulation.
* Split tunneling allows users to access multiple networks simultaneously without routing all traffic through the VPN.
* Various VPN protocols exist, with some focusing solely on tunneling (like PPTP and L2TP) and others offering integrated security features that encapsulate and encrypt data (like IPsec and SSTP).
* Open-source VPN protocols, such as OpenVPN and WireGuard, allow public code inspection, enhancing trust and security.
* Setting up a VPN, like OpenVPN, involves using a client and providing specific configuration parameters to define the connection establishment and maintenance.

# VPN Deployment Options

## Deployment Options: Hardware VPN

VPNs can be deployed using several methods to serve different needs and use cases.
* Hardware VPN - A dedicated device specifically designed to handlle VPN connections. It can be a standalone device or integrated into other network hardware like routers or firewalls.

Benefits
* Usually robust and built to handle multiple simultaneous connections.
* Using dedicated resources ensures better performance and security.

Drawbacks
* Can be expensive and requires physical installation and maintenance.
* Less flexible compared to software-based solutions.

## Deployment Options: Software VPN

VPN solutions that run on general-purpose operating systems. They can be installed on servers, routers with suitable firmware, or directly on end-user devices.

Benefits
* Flexible.
* Easier to update and patch .
* Can be deployed on existing hardware, making it suitable for businesses of all sizes.

Drawbacks
* Might be considered less secure compared to the use of dedicated hardware.
* Performance might be affected by other processes.

## Modern Deployment Options

The adaptation of new technologies, such as mobile networks and cloud computing, raised a need for new deployment methods to accommodate connections that were not fixed to specific hardware or networks.

## Mobile VPN

Mobile VPNs refer to applications that are designed specifically for mobile devices like smartphones and tablets. They ensure that users maintain a secure connection even when switching between Wi-Fi and cellular networks or moving between access points.

Benefits
* Maintains a consistent connection, even with changing networks.
* Typically more user-friendly and easy to set up.

Drawbacks
* May not necessarily meet specific business usage requirements.
* Their performance can vary based on the mobile device's capabilities.

## Cloud VPN

Cloud VPNs are cloud-based services where the VPN infrastructure is hosted and managed in the cloud. Cloud VPNs are primarily intended to connect on-site networks to the cloud environment.

Benefits
* Highly scalable.
* All operations, such as maintenance, updates, and security, are handled by the cloud provider.

Drawbacks
* Relies on the cloud provider.
* Raises concerns related to data sovereignty if the cloud provider's infrastructure is located in a different jurisdiction.

## Modes of Use

VPNs can be used in various modes, based on their deployment, purpose, and the specific requirements of the users or organization.
* Remote Access VPN - Used to establish a client-to-gateway tunnel allowing individual users to connect their computers to a private network using dedicated software. This option is most commonly used to allow employees to access corporate resources from home or while traveling.
* Site-to-Site VPN - Used to establish a gateway-to-gateway tunnel enabling the connection of geographically separated locations or networks. This mode eliminates the need for computers to run VPN client software.

## VPN Placement

Intranet-based and extranet-based VPNs are specific use cases of implementing a site-to-site VPN that are often distinguished by their security implications. An intranet-based VPN connects one or more locations, allowing direct access between the internal networks of both locations. On the other hand, an extranet-based VPN only makes specific resources in the extranet or DMZ available to users in each location, providing greater security.

## Consider the Real World Scenario

* Considering the shift towards mobile work environments, how do mobile VPNs change the dynamics of secure connections for businesses?
* How might the data sovereignty concerns associated with cloud VPNs affect international businesses, especially when dealing with sensitive or regulated data?

## Knowledge Check

Which deployment option will best suit a user who needs a consistent VPN connection while traveling and frequently changing networks?

A. Hardware VPN

B. Software VPN

C. Mobile VPN

D. Cloud VPN

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Hardware VPNs are generally more flexible and easier to update than software VPNs.

<details><summary>Answer</summary>
  <pre>
  False - Hardware VPNs offer robust security and dedicated performance, but software VPNs typically provide greater flexibility and easier updates.
  </pre>
</details>

## Summary

* VPNs can be deployed using hardware, offering robust performance and security, or using software, which is flexible and easier to patch.
* Modern VPN deployment options include mobile VPNs, designed specifically for mobile devices, and cloud VPNs, which are hosted and managed in the cloud.
* VPNs have different modes of use, including remote access VPNs for individual users connecting to a private network and site-to-site VPNs for connecting geographically separated locations.
* VPN placement can be intranet-based, connecting the internal networks of multiple locations, or extranet-based, only providing access to specific resources in the extranet or DMZ, ensuring heightened security.

# VPN Security Considerations

## Risks in Business Use

When using a VPN in a business scenario, the primary concerns center around security rather than privacy.
* Protocol vulnerabilities: While IPsec, OpenVPN, and other protocols are considered secure, they have· had their share of vulnerabilities in the past, and more could be discovered in the future.
* Unauthorized access: Without solid authentication methods, or if there is a credential-sharing culture within an organization, unauthorized users might gain access to the VPN and the internal network.
* Misconfigured permissions: If a VPN is not correctly configured or permissions are set and never reviewed or updated, users might gain access to resources they shouldn't be able to reach.
* Software vulnerabilities: Like protocols, VPN client software that isn't regularly updated can have vulnerabilities that attackers can exploit.

## Risks in Personal Use

When VPNs are employed for personal use, a significant portion of the risks relate to privacy aspects:
* Logging and data retention: VPN providers may record certain user data and if other parties access these logs, user privacy can be compromised.
* DNS leaks: Even if a user's traffic is encrypted through a VPN, their DNS queries might still be sent to their ISP's DNS servers, revealing the websites they visit.
* Exit node eavesdropping: The VPN server decrypts the user's traffic to send it to its final destination. If the server is compromised or set up by a malicious provider, it can eavesdrop on this traffic.

## Security Considerations

While the actual risks might be different for each organization and each implementation of VPN, there are a few security considerations that are common to most use cases: Authentication, protocols, and access control. Let's review each of these.

## Authentication

Implement robust authentication mechanisms to ensure that both ends of a connection correspond with their claimed identities. This might include setting a strong password policy, using digital certificates with mutual authentication, or requiring multi-factor authentication (MFA) for connection.

## Protocols

Use trusted protocols, such as L2TP combined with IPsec, for enhanced security or OpenVPN if a more flexible solution is required. Overall, avoid using outdated protocols like PPTP, which have known vulnerabilities.

## Access Control

Consider setting up access control lists (ACLs) that specify which IP addresses or ranges can access the network. Implementing role-based access control (RBAC) can also be beneficial, granting access based on organizational roles.

## Additional Security Measures

Aside from the security of the VPN itself, the infrastructure and devices connected to the VPN should also be secured. 

Network Configuration
* Ensure proper routing configurations and consider segmenting your network to restrict access to sensitive areas.
* Regularly review those configurations and update firewall rules to ensure that only legitimate traffic is allowed.
* Be cautious when implementing split tunneling features that offer simultaneous access to the public internet and local network through the VPN as they can introduce security risks if not managed correctly.

Endpoint Security
* Anti-malware and patch management solutions should be installed to protect against malicious software and to ensure that all software is up-to-date and free from known vulnerabilities.
* Network access control (NAC) solutions can be used to check the security posture of devices before granting them access.

## Monitoring and Training

Even in the most secure setups, residual risks should be accounted for through monitoring and training. 

Logging and Monitoring
* Track network activity and set logging, monitoring, and alerting to detect potential security issues.
* Consider using an intrusion detection system (IDS) or a security information and event management (SIEM) system to aggregate log data, providing advanced analysis and reporting.

User Training
* Conduct specialized training sessions focusing on the safe use of VPNs and the importance of securing personal devices.
* Users should be educated about the correct procedures that must be followed to connect to the VPN, the risks associated with connecting from unsecured networks, and the importance of regularly updating and patching their devices.

## Consider the Real World Scenario

* In the context of endpoint security, how do network access control (NAC) solutions add an extra layer of protection before granting devices access to the VPN?
* How critical is user training in ensuring the safe and secure use of VPNs and what kind of topics should be covered in such training sessions?

## Knowledge Check

Which security consideration is most relevant to prevent unauthorized users from gaining access to a VPN and the internal network? (Select all that apply)

A. Authentication

B. Protocols

C. Access Control

D. Network Configuration

<details><summary>Answer</summary>
  <pre>
  A & C
  </pre>
</details>

When using a VPN for personal use, the risks are primarily focused on privacy rather than security.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* In business scenarios, VPN risks revolve around security, including protocol vulnerabilities, unauthorized access, misconfigured permissions, and software vulnerabilities.
* The risks associated with using personal VPNs lean towards privacy concerns, including logging and data retention by VPN providers, DNS leaks, and potential eavesdropping on the VPN server.
* Security considerations for VPNs emphasize robust authentication mechanisms, using trusted protocols and access controls to restrict unauthorized connections.
* Additional measures for securing VPNs include ensuring correct network configurations, maintaining endpoint security through anti-malware solutions and patch management, and considering solutions like network access control (NAC).
* Monitoring activities such as logging, using intrusion detection systems, and conducting user training sessions are essential for optimizing VPN security and user awareness.

# Remote Access Service

A remote access service (RAS) is a collection of services and protocols that enable users to access resources on a network from a distant location as if they were directly connected to the network. RAS is available on Windows servers and allows the administrator to set up a VPN server, manage how users authenticate, and the network rules that will apply.

## RAS Setup Flow

The complexity of the setup will likely vary depending on the configuration, protocols, and authentication used; however, the steps generally include the following:
1. Role Installation: Add the "Remote Access" role via the Server Manager.
2. Service Selection: Choose the "DirectAccess and VPN (RAS)" service for typical remote access functionality.
3. VPN Configuration: Define how the server will handle incoming VPN connections, including network topology, interface selection, and authentication methods.
4. Address Assignment: Determine the method for IP address allocation to connected clients, either through DHCP or a static pool.
5. Routing Configuration: Enable and define the server's routing capabilities.
6. Security Setup: Finalize encryption, authentication settings, and ensure firewall compatibility.
7. Client Configuration: Prepare to guide remote users in setting up their devices to connect to the newly established VPN server.
8. Testing: Verify the setup's functionality by testing remote VPN connections.

## Role Installation

On Windows you can use the "Add Roles and Features Wizard" in the Server Manager to install the "Remote Access" role. The setup wizard will guide you through most of the configuration and available options.

![Role Installation](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/Role%20Installation.png)

## Service Selection

After installing the "Remote Access" role, you'll be prompted to choose a role service. For typical remote access, you'll need to choose the following options:
* DirectAccess and VPN (RAS)
* Routing

![Service Selection](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/Service%20Selection.png)

## VPN Configuration

Once installation is complete, Windows will run the "Getting Started Wizard" which will guide you through setting up access. This will cover:
* Selecting the tunneling protocol to use.
* Specifying a network interface for incoming connections.
* Setting up authentication methods.

![VPN Configuration](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/VPN%20Configurations.png)

![VPN Configuration](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/VPN%20Configurations%202.png)

## Address Assignment and Routing Configuration

Next, you'll need to decide how IP addresses will be assigned to connected clients. You can choose to have them assigned automatically using DHCP or set up a static address pool.

![Address Assignment and Routing Configuration](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/Address%20Assignment%20and%20Routing%20Configuration.png)

## Security Setup

Lastly, you'll need to choose the encryption, configure the users which will have access, and implement any necessary firewall rules to allow VPN traffic as traffic should be blocked by default.

![Security Setup](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/Security%20Setup.png)

## Client Configuration

Once the server is set up, you'll need to configure client devices to connect to the VPN. As mentioned, Windows provides the ability to enter the server's address and authentication details directly from the system setting under networking.

![Client Configuration](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/Client%20Configuration.png)

## Testing

It's important to test the VPN connection from a remote location to ensure everything is working as expected. Several things can affect the setup, such as improper firewall! configuration or a split tunnel configuration.

![Testing](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week3/Testing.png)

## Consider the Real World Scenario

* When considering security setup for RAS, what considerations need to be made to balance user accessibility with the protection of sensitive data?
* What are the key considerations and potential implications of choosing static addressing over DHCP addressing, and vice versa, in the context of address assignment?

## Knowledge Check

In the RAS setup flow, which step involves deciding the method for IP address allocation to connected clients?

A. Address Assignment

B. Service Selection

C. VPN Configuration

D. Role Installation

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

Which of the following is NOT a function of RAS?

A. Access network resources remotely.

B. Set up VPN servers.

C. Manage network authentication.

D. Optimize website loading speeds.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

## Summary

* A remote access service (RAS) is a collection of services and protocols on Windows servers that allow users to access network resources remotely, acting similarly to a VPN.
* Setting up RAS involves several stages, starting with role installation where the "Remote Access" role is added, followed by service selection, specifically choosing "Direct Access and VPN (RAS)" for typical remote access.
* The VPN configuration uses a "Getting Started Wizard" to guide administrators through setup, such as choosing a tunneling protocol and defining authentication methods.
* Address assignment in RAS decides how IP addresses will be allocated to clients, either automatically via DHCP or using a static address pool.
* Security setup is crucial and involves determining encryption methods, configuring user access, and implementing firewall rules.
* Client devices require configuration post-server setup to connect to the VPN.
* A testing phase is essential to ensure that everything is set up correctly, identifying and rectifying issues like firewall misconfigurations or split tunneling challenges.