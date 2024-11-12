# Network Security Models

## The Concept of Zero Trust

Zero trust is a cybersecurity approach built on "never trust, always verify". This approach:
* Challenges traditional security perimeters, recognizing both external and internal threats.
* Prioritizes continuous user, device, and behavior verification, regardless of location.
* Incorporates new tools and practices for robust access control and ongoing monitoring.

## Zero Trust Key Principles

* Verification: Is the practice of confirming the identity and legitimacy of users and devices.
* Least Privilege: Emphasizes granting users and devices only the minimum level of access necessary to fulfill their tasks.
* Micro-Segmentation: Is the practice of dividing the network into segments to limit lateral movement by attackers.
* Continuous Monitoring: Is the practice of observing user and device behavior for anomalies.
* Identity and Access Management (1AM): Is the practice of implementing strong authentication and centralized identity management.
* Data Encryption: Encryption is utilized to secure data.

## Defense in Depth (DiD)

Defense in depth (DiD) is a cybersecurity approach that involves layering security measures for maximum protection, much like the layers of an onion. This approach:
* Improves resilience by bolstering the system's ability to withstand threats.
* Prevents attacks proactively by anticipating and thwarting breaches.
* Enhances the ability to promptly identify security incidents and respond effectively.
* Layered Security: Use multiple security layers to cover various protection aspects.
* Redundancy: Duplicate critical security measures for backup in case of failure.
* Isolation: Segregate sensitive systems to limit breach impact.
* Monitoring and Response: Continuously watch for suspicious activity and respond rapidly.
* Testing and Evaluation: Regularly assess security through penetration tests and evaluations.

## Zero Trust vs DiD - Key Differences

| Aspect | Defense in Depth (DiD) | Zero Trust |
| :---         | :---         | :---         |
| Primary Goal | Diverse defense strategy | Limited attack surface |
| Focus | Multiple security layers | Continuous verification |
| Trust Approach | Trust after entry | Verify trust before action |
| Access Control | Broad application | Strict access control |
| Monitoring | Limited behavior monitoring | Constant behavior check |
| Segmentation | Segments for isolation | Emphasis on segments |
| Response to Breach | Detection across layers | Focus on prevention |
| Complexity | Can be complex due to many layers | complex due to careful checking |

## Consider the Real World Scenario

* At DataGuard Solutions, how can defense in depth enhance network security by utilizing layered security and redundancy to protect sensitive data?
* How does zero trust's continuous verification benefit the confidentiality and integrity of proprietary algorithms at DataGuard Solutions compared to defense in depth?

## Knowledge Check

What is the primary purpose of micro-segmentation in the context of zero trust?

A. Centralizing network resources for easy access.

B. Creating a single security layer to prevent all attacks.

C. Dividing the network into segments to limit lateral movement.

D. Enhancing user authentication through biometric methods.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Defense in Depth (DiD) relies on a single layer of security controls to prevent cyberthreats.

<details><summary>Answer</summary>
  <pre>
  False - DiD is a cybersecurity approach that involves deploying multiple layers of security to protect against various cyberthreats. Each layer provides a barrier against potential threats.
  </pre>
</details>

## Summary

* Zero trust challenges traditional security, focusing on continuous verification.
* Zero trust principles include verification, least privilege, micro-segmentation, continuous monitoring, IAM, and data encryption.
* Defense in depth involves layered security, redundancy, isolation, monitoring, response, testing, and evaluation.
* Defense in depth can be compared to the layers of an onion, making attacks harder.
* Zero trust and DiD have different approaches but can complement each other.

# Cryptography Overview

Cryptography is the science of securing information, allowing only authorized users to access and comprehend it.
* Encryption: Transforms readable data into unreadable ciphertext.
* Decryption: Reverts encrypted data to its original form, called plaintext.
* Data Security Assurance: Protects information during transmission or storage, ensuring secure transformation and restoration for interpretation.

## Cryptographic Methods

* Hiding: Concealing data using unconventional methods, such as steganography.
* Obfuscation: Jumbling text to render it unreadable.
* Transformation: Altering the sequence of letters.
* Switching: Exchanging/replacing characters with other characters.
* Symmetric: One key for both encryption and decryption.
* Asymmetric: One key for encryption, another key for decryption.

The chart below is a simplified flow of how each of the above methods is related:

![Cryptographic Methods](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Cryptographic%20Methods.png)

## Main Cryptographic Techniques

In modern cryptography, four primary techniques are used:
* Encoding
* Hashing
* Symmetric Encryption
* Asymmetric Encryption

These methods are often combined in various ways.

## Encoding & Decoding

Encoding is the process of converting data from one format to another, while decoding is the process of converting encoded data back to its original format. Character encoding is the process of converting binary signals, which are used by computers to represent information, into human-readable text. 
For example, ASCII encodes 'a' as binary 01100001 and 'A' as binary 0100001.

## Encoding Methods

Base64: Converts text into a computer-readable format to represent numbers and letters.
* Example: Original Text: "Hello, World!" Base64 Encoded: "SGVsbG8slFdvcmxklQ=="

ASCII-Hex: Transforms characters into hexadecimal values.
* Example: Original Text: "123abc" ASCII-Hex Encoded: "313233616263"

Morse Code: Represents letters and numbers with short and long signals (dots and dashes).
* Example: Original Text: "SOS" Morse Code: " ... --- ... "

## Base64 Character Set

Base64 employs 6-bit groups to represent a set of 64 distinct characters, ensuring a uniform encoding scheme. Base64 is not a form of encryption; anyone with access can effortlessly decode the data back into its readable form.

![Base64 Character Set](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Base64%20Character%20Set.png)

## Base64 Python

In Python, you can automatically encode and decode data. The Base64 library in Python has functions specifically designed to handle encoding and decoding tasks.

![Base64 Python](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Base64%20Python.png)

## Consider the Real World Scenario

* Why are encoding and obfuscation often considered insufficient as stand-alone security measures?
* How can encoding and decoding be used by DataGuard Solutions regardless of confidentiality and security?

## Knowledge Check

What does Base64 encoding use to represent data?

A. 16 characters

B. 32 characters

C. 64 characters

D. 128 characters

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Base64 encoding is a form of encryption that cannot be easily reversed by anyone who has access to the data.

<details><summary>Answer</summary>
  <pre>
  False - Base64 is not a form of encryption; it can be easily reversed by anyone with access to the data.
  </pre>
</details>

## Summary

* Cryptography is a mathematical field that secures data by converting it from readable (plaintext) to unreadable (ciphertext) and vice versa.
* Encryption transforms data into ciphertext, while decryption reverses the process to reveal plaintext.
* Various methods like hiding, obfuscation, transformation, and switching are used in cryptography.
* Encoding is about converting data from one format to another for transmission and anyone can reverse it as the methods are public knowledge.
* Base64 is a common encoding method used for computer interpretation with a table of 64 characters representing binary data.
* Python's Base64 library simplifies encoding and decoding tasks.

# Hash Algorithms

A hash algorithm is a mathematical process that converts input data into a fixed-length string, often in hexadecimal or binary format. Key aspects:
* Data Integrity: Hashing creates unique hash values, ensuring data integrity.
* Alteration Detection: Changes in files are detected through hash value changes, indicating potential security breaches.
* One-Way Process: Hashing is a one-way process, thereby resisting reverse-engineering.

## Common Algorithms

* MD5: 128-bit key, commonly used but less secure due to vulnerabilities.
* SHA 1: 160-bit key, widely adopted but considered weak from a security perspective.
* SHA256: 256-bit key, stronger security than MD5 and SHA 1.
* SHA384: 384-bit key, higher security than previous algorithms.
* SHA512: 512-bit key, even higher security.
* NT Hash: 128-bit key (NTLM hash), used by Windows OS for user credentials.

## Hashes in Technology

Hashing is integral across various industries and technologies:
* LSASS: In Windows, it secures system access by storing and validating user credentials as hashes.
* Hash Tables: These tables, or hash maps, reflate characters to their hash results.
* Digital Forensics: Essential for validating evidence and maintaining the integrity of a chain of custody in court.

## Salt and Pepper

"Salt" and "Pepper" are two security techniques used in hashing to make passwords more secure.
* Salt is a random string added to a password before hashing that is stored alongside the password. When a user logs in, their password is hashed with the same salt for enhanced security against attackers with database access.
* Pepper is a static secret added to all passwords before hashing but is kept in a secure external configuration file, not in the database. This further bolsters password security, even in the face of attackers with database access and knowledge of salt values.

![Salt and Pepper](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Salt%20%26%20Pepper%20Example.png)

* Password + salt + pepper
* Pa$$w0rd+ 286755FAD04869CA523320ACCE0DC6A4 (Password + salt)+ thesecretword (Pepper)

## Rainbow Table

A rainbow table is a precomputed list of hashed values used for reversing hashed data, typically to expedite brute-force attacks. To prevent these attacks, adding salt and pepper to passwords is a protective measure against both brute-force and rainbow table-based threats.

## Rainbow Cracking

Rainbow cracking efficiently cracks password hashes by looking up precomputed hash values in a rainbow table. Creation Process:
* Hash Chain Generation: It begins with creating hash chains-sequences of hashes formed by repeatedly applying a hash function to an initial plaintext.
* Reduction Functions: These functions map hash values to plaintext passwords, shortening hash chain length for efficient storage.
* Table Construction: Rainbow tables are made by generating multiple hash chains, storing their endpoint values, starting points, and reduction values.
* Indexing: Indices are crafted for swift lookups. Rainbow tables often include multiple chains with the same endpoint, enhancing coverage.

## Rainbow Cracking vs Normal Brute-Force

* Time Efficiency: Cracking using rainbow tables is faster due to precomputed hash values, minimizing the need for hashing during the attack.
* Storage Intensive: Creating rainbow tables requires significant storage for hash chains but is efficient once constructed.
* Algorithm Specific: Rainbow tables are specific to hash algorithms, necessitating different tables for various algorithms.
* Susceptibility to Salts: Rainbow tables fail against salted passwords as salts alter hash values, rendering precomputed tables ineffective.

## Consider the Real World Scenario

* How would you strategically implement hash algorithms like MD5, SHA256, and SHA512 to ensure the integrity of sensitive information within 
DataGuard Solutions' databases and networks?
* Explain how incorporating hashing algorithms and salUpepper techniques can strengthen DataGuard Solutions' data security and protect against unauthorized access.

## Knowledge Check

What is the primary function of "salt" in password security? (Select two answers)

A. It adds a secret ingredient to the password.

B. It transforms plaintext passwords into hash values.

C. It prevents rainbow table attacks by introducing randomness.

D. It stores passwords securely in the database.

<details><summary>Answer</summary>
  <pre>
  A & C
  </pre>
</details>

A rainbow table is a precomputed collection of hash values used to reverse-engineer hashed data to its original plaintext form.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Hash algorithms transform data into fixed-length hash values for security and integrity.
* Common hash algorithms include MD5, SHA 1, SHA256, SHA384, SHA512, and NT Hash.
* Hashing is widely used in technology, including in LSASS, hash tables, key whitening, and digital forensics.
* "Salt" and "pepper" are secret ingredients in hashing to enhance password security.
* Salt adds a randomized string to passwords, stored alongside the password in the database.
* Pepper is a secret value added to all passwords in a database before hashing, stored externally.
* Rainbow tables are precomputed tables used to reverse-engineer hashed data and pose a security threat.

# Encryption

* Encryption is the process of concealing the original content of a data message by transforming it into an incomprehensible sequence of characters through a mathematical process.
* Decryption is required to retrieve the original data, which involves using another mathematical process to reverse the encryption process and access the original information.

## Symmetric & Asymmetric Encryption

Two common approaches to encryption are:
* Symmetric encryption uses one key for both encryption and decryption, like a shared secret. It is fast but requires secure key sharing.
* Asymmetric encryption uses a pair of keys: A public key for encryption and a private key for decryption. The public key is freely shared, so anyone can encrypt messages, but only the private key holder can decrypt messages. This makes it slower but more secure.

## XOR Cipher Example

The following is an example of XOR chip encryption:
* Encrypting "HELLO" with the secret key "KEY" using ASCII values.
* Message and Key: Message: 72 69 76 76 79, Key: 75 69 89
* Encryption Process: Perform XOR operation between corresponding values; different values yield 1, and the same values yield 0.
* Encrypted Message: 3 0 21 7 10

To decrypt, use the same secret key "KEY" and repeat the XOR operation.

## Symmetric Ciphers Examples

The following are some commonly known symmetric algorithms:
* Data Encryption Standard (DES): One of the first block ciphers that used a 56-bit key, it has been largely replaced in modern systems due to vulnerabilities to brute-force attacks.
* Triple DES (3DES): An enhancement over DES, it applies the DES algorithm three times to each data block, providing a more secure alternative to the original.
* RC4: Once popular in protocols like SSL/TLS, it's a stream cipher known for its simplicity and speed but has known vulnerabilities.
* Advanced Encryption Standard (AES): Adopted by the U.S. government, it supports key lengths of 128, 192, and 256 bits and is widely considered secure and efficient.
* Blowfish: Widely adopted for its speed and efficiency in computer applications, this encryption algorithm uses variable-length keys.

## Cryptanalysis

Cryptanalysis, also called code breaking, explores cryptographic systems to find weaknesses and hidden patterns.
* It involves decrypting messages or breaking encryption to reveal plaintext or discover keys.
* Techniques like math, stats, and computation expose encryption flaws.
* The aim is to boost security by identifying and fixing vulnerabilities.

## Letter Frequency

Also known as frequency analysis, the relative presence of characters is analyzed and compared to the known frequency of characters in a language in an attempt to decode ciphers.
* The frequency of letters in text is a well-known method of cryptanalysis.
* The table shows the frequency of English language letters in words.
* Using this table and pattern recognition, cryptanalysts can decode a cipher.

![Letter Frequency](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Letter%20Frequency.png)

## Consider the Real World Scenario

* Explain the role of symmetric ciphers like AES and 3DES in enhancing data security at DataGuard Solutions.

## Knowledge Check

How many keys are required for a symmetric encryption?

A. One key

B. Two keys

C. One key and a secret

D. No keys

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

Cryptanalysis involves deciphering encrypted messages and exploiting weaknesses in encryption schemes to gain unauthorized access.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Data confidentiality is ensured by encrypting data with mathematical functions and a key and decrypting it back to its original readable form.
* Symmetric encryption uses a shared key for both encryption and decryption, while asymmetric encryption employs a pair of keys (public and private) for heightened security.
* Symmetric ciphers like XOR, Caesar, RC4, 3DES, and AES offer distinct encryption methods and applications.
* Cryptanalysis aims to uncover encryption weaknesses, ultimately enhancing system security against potential attacks.
* Letter frequency analysis, a cryptanalysis technique, compares character frequencies in text to language patterns to decode ciphers.

# Digital Signatures and Certificates

Digital certificates are tools used to verify digital authenticity and ensure secure data transmission.
* They are issued by trusted certificate authorities (CAs) and contain cryptographic keys and owner details.
* They enable secure protocols for encrypted digital communication.
* They ensure data privacy and integrity, which are fundamental for online security.

Web certificates are a specific use case of digital certificates used specifically for HTTPS traffic.

## Diffie-Hellman Algorithm

The Diffie-Hellman Algorithm was an early method for securely exchanging keys over the internet. It was developed to address the challenge of key distribution, eliminating the need for physical key exchange. This protocol enables two computers to share a key even when communicating over an insecure channel.

## Public Key Infrastructure (PKI)

Public key infrastructure (PKI) manages digital keys and certificates for secure communication over untrusted networks:
* Combines asymmetric and symmetric keys for data protection.
* A certificate authority (CA) validates digital certificates, fostering trust in transactions.
* Trust is established through a trust chain, ensuring secure information exchange.
* The certificate revocation list (CRL) identifies untrustworthy CAs, preserving PKI integrity.

## PKI Infrastructure Flow

PKI infrastructure flow encompasses the entire lifecycle of digital keys and certificates in a public key infrastructure. It involves processes such as:
* Generation: Creating certificates with public keys.
* Signing: Certifying authenticity via the CA's digital signature.
* Distribution: Securely sharing certificates.
* Verification: Validating identity and data integrity using the sender's certificate. Trust Chain: Establishing trust from entity to root CA.
* Revocation: Revoking compromised certificates for security.

## Digital Signing Process

![Digital Signing Process](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Digital%20Signing%20Process.png)

## Verification Process

![Verification Process](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/Verification%20Process.png)

## SSL / TLS Handshake Flow

SSL/TLS is a protocol that encrypts traffic between a client and server. SSL/TLS handshake flow is the process by which a client and server begin secure communications.
* ClientHello: Client begins the handshake, sharing encryption methods.
* ServerHello: Server responds, selects encryption, and shares its certificate.
* Server Certificate Validation: Client checks certificate integrity and extracts server's public key.
* Secret Exchange: Using the public key, the client encrypts a shared secret and sends it to the server.
* Session Key Derivation: Both parties compute session keys using the secret.
* Finished Messages: Parties exchange messages to confirm data integrity.
* Encryption and Data Transfer: Data is encrypted using session keys.

![SSL / TLS Handshake Flow](https://github.com/Justin-Boyd/NSEC/blob/main/Images/Weeks/Week1/SSL%20TLS%20Handshake%20Flow.png)

SSL/TLS uses PKI, Diffie-Hellman, and symmetric encryption to ensure a more powerful encryption method.

## Consider the Real World Scenario

* How does the SSL/TLS handshake validate the security aspects of integrity and confidentiality at DataGuard Solutions?

## Knowledge Check

What role does a certificate authority {CA) play in public key infrastructure {PKI)?

A. CA manages the encryption and decryption keys for secure communication.

B. CA provides trust by validating the authenticity of digital certificates.

C. CA is responsible for generating public and private keys for entities.

D. CA encrypts and decrypts all data exchanged between entities.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

The SSL/TLS Handshake Flow involves the server sending its digital certificate containing its public key, followed by an exchange of information, to establish a shared secret key for a secure connection.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Digital certificates ensure online identity verification and secure web communications.
* The Diffie-Hellman Algorithm enables key exchange over insecure channels.
* Public key infrastructure (PKI) manages digital keys and certificates, facilitated by certificate authorities (CAs).
* Digital certificates authenticate and secure online data exchanges through cryptographic means.
* The PKI certificate process involves key pair generation, certificate requests, issuance, distribution, revocation, and validation.
* The SSL/TLS handshake flow establishes secure connections through client initiation, server response, certificate validation, key exchange, session key derivation, data integrity confirmation, and encryption.