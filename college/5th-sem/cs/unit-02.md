
---

# **Unit 2: Securing Web Applications, Services and Servers**

Exam-oriented notes

8 Hours syllabus

These notes cover all the topics mentioned in your syllabus. The explanations are in simple English, with technical terms, examples, comparisons and exam-ready definitions.

# **🔥 Most Important Topics — Highest Exam Priority**

Study these topics first. They are particularly suitable for 5–10 mark questions.

|Priority|Topic|What to prepare|
|---|---|---|
|Very High|Intrusion Detection and Prevention|Meaning, working, techniques|
|Very High|Types of Firewalls|Definition, types, working, differences|
|Very High|Identity Management|Definition, components, working|
|Very High|Authorization Patterns|Types, examples, differences|
|Very High|Malware Infection|Types, causes, prevention|
|High|Basic Security for HTTP Applications|HTTP security mechanisms|
|High|Network-Based IDS|Working, advantages, limitations|
|High|Anti-Malware Software|Working, features, limitations|
|High|User Management|User lifecycle, roles, permissions|
|High|Security Considerations and Challenges|Major issues and solutions|
|High|Intrusion, Physical Theft, Abuse of Privileges|Definitions, examples, prevention|

**Especially prepare these comparisons:**

1. Authentication vs Authorization
    
2. IDS vs IPS
    
3. HIDS vs NIDS
    
4. Stateless vs Stateful Firewall
    
5. Packet Filtering vs Proxy Firewall
    
6. Virus vs Worm vs Trojan Horse
    
7. Identification vs Authentication vs Authorization
    

# **1. Introduction to Securing Web Applications, Services and Servers**

## **Definition**

**Web Application Security** is the practice of protecting web applications, web services, servers and their data from unauthorized access, attacks, misuse and damage.

In simple words:

It means protecting websites, applications and servers from hackers and other security threats.

### **Understand the three important terms**

**1. Web Application**

A software application that runs through a web browser or web interface.

Examples:

- Online banking website
    
- Amazon
    
- College management portal
    
- Gmail
    

**2. Web Services**

Web services allow different applications or systems to communicate and exchange data over a network.

Example:

A shopping website communicates with a payment gateway to process payments.

**3. Web Server**

A web server is a system or software that receives HTTP/HTTPS requests and delivers web content or responses.

Examples:

- Apache HTTP Server
    
- Nginx
    
- Microsoft IIS
    

[Back-End Web Architecture in Web Development - DEV Community](https://images.openai.com/static-rsc-4/trcIJMtIj51uUoipseWrddXY-5-G9CysXsqAL6TgHOPzxb17vlAGS53RhdIgbC5jZ0ou-FcL7ZyxLs-Ki8Nz8K6tENV-H5q7yAmH19ZrbiAYT0rC08Y5BEyVu2TOj1UTmnL5uy3CiY47ZHfWh3Kf6RhhE6GxGw5tmtrGRTLkLds?purpose=inline)

[dev.to](https://dev.to/timvandort7291/back-end-web-architecture-in-web-development-4alk?utm_source=chatgpt.com)

## **Why is security required?**

1. **Data protection:** Protect personal and confidential information.
    
2. **Authentication:** Ensure users are genuine.
    
3. **Authorization:** Ensure users access only permitted resources.
    
4. **Availability:** Keep applications accessible.
    
5. **Integrity:** Prevent unauthorized modification of data.
    
6. **Privacy:** Protect sensitive user information.
    
7. **Business protection:** Prevent financial loss and reputational damage.
    

### **Example**

Consider an online banking application.

- Authentication ensures that the correct customer logs in.
    
- Authorization ensures that the customer can access only their own account.
    
- Encryption protects communication.
    
- Firewall filters unwanted network traffic.
    
- IDS detects suspicious activities.
    

# **2. Basic Security for HTTP Applications and Services**

## **What is HTTP?**

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol used for communication between a client (usually a browser) and a web server.

Example:

When you open a website, your browser sends an HTTP request, and the server sends an HTTP response.

[A Guide to HTTP Live Streaming (HLS) | Uploadcare](https://images.openai.com/static-rsc-4/DNq49p8u5ngDJV2Vpy0WxnQZNI96sMpTxYh4YUlZsDlEgRK0xX8upMR2UeGjkvUfdBNZRN6LTgcPQESS6WBj4mRwhVXBfdUEvV9mLwmFwOO5ljCXvyEFMiDKWyy4xT7DvhkALuTzAPTNGv5sHLSpgGR5NGezqwXXHelPsOyXGZQ?purpose=inline)

[uploadcare.com](https://uploadcare.com/blog/hls-guide/?utm_source=chatgpt.com)

### **How HTTP works**

1. User enters a website URL.
    
2. Browser sends an HTTP request.
    
3. Web server receives the request.
    
4. Server processes the request.
    
5. Server sends an HTTP response.
    
6. Browser displays the result.
    

## **What is HTTPS?**

**HTTPS (Hypertext Transfer Protocol Secure)** is the secure version of HTTP that uses TLS (Transport Layer Security) to protect communication between a client and a server.

### **HTTP vs HTTPS**

|HTTP|HTTPS|
|---|---|
|Communication is not encrypted by default|Communication is encrypted using TLS|
|Uses plain HTTP|Uses HTTP over TLS|
|Vulnerable to interception and modification|Helps protect against interception and modification|
|No TLS-based server authentication|Uses digital certificates for server authentication|
|Default port 80|Default port 443|

## **Basic Security Mechanisms for HTTP Applications**

### **1. HTTPS / TLS**

Encrypts communication between the browser and server.

It provides:

- Confidentiality
    
- Integrity
    
- Server authentication
    

### **2. Authentication**

Verifies the identity of a user before allowing access.

Examples:

- Username and password
    
- OTP
    
- Multi-factor authentication
    

### **3. Authorization**

Determines what an authenticated user is allowed to access.

Example:

A student can view marks but cannot modify them.

### **4. Input Validation**

Checks user input before processing it.

Example:

A registration form should reject invalid email addresses and unexpected input.

It helps reduce attacks such as:

- SQL Injection
    
- Cross-Site Scripting (XSS)
    

### **5. Secure Session Management**

A session maintains the user's authenticated state across multiple requests.

Security practices:

- Use unpredictable session identifiers.
    
- Set cookies as HttpOnly.
    
- Use Secure cookies with HTTPS.
    
- Apply appropriate SameSite settings.
    
- Expire inactive sessions.
    
- Regenerate session IDs after authentication.
    

### **6. Password Security**

- Store passwords using secure password hashing algorithms such as Argon2id or bcrypt.
    
- Never store plaintext passwords.
    
- Enforce reasonable password policies.
    
- Use MFA where appropriate.
    
- Protect password reset processes.
    

### **7. Security Headers**

HTTP security headers help browsers enforce security policies.

Important examples:

|Header|Purpose|
|---|---|
|Content-Security-Policy|Helps reduce XSS risks|
|Strict-Transport-Security|Enforces HTTPS connections|
|X-Content-Type-Options|Prevents MIME-type sniffing|
|X-Frame-Options|Helps prevent clickjacking|

### **8. Error Handling**

Applications should not expose sensitive technical information through error messages.

For example, avoid displaying:

- Database passwords
    
- Internal server paths
    
- Stack traces
    
- Database query details
    

### **9. Regular Updates**

Keep servers, frameworks, libraries and applications updated to fix known security vulnerabilities.

**Remember:** HTTP application security mainly focuses on secure communication, authentication, authorization, input validation, session management and safe error handling.

# **3. Identity Management and Web Services**

## **Definition of Identity Management**

**Identity Management (IdM)** is the process of creating, maintaining, managing and controlling digital identities of users and determining their access to systems and resources.

In simple words:

It manages who a user is and what access that user should receive.

### **Example**

In a college management system:

- Student has a student identity.
    
- Teacher has a teacher identity.
    
- Administrator has an administrator identity.
    

Each identity receives different permissions.

## **Main Components of Identity Management**

### **1. Identity Creation**

Creating a digital identity for a new user.

Example: Creating a student account.

### **2. Authentication**

Verifying that the user is genuine.

Example: Password or OTP.

### **3. Authorization**

Determining which resources the user can access.

Example: A student can view marks but cannot modify them.

### **4. Identity Storage**

Storing user identity information securely.

Examples:

- Username
    
- Email
    
- User ID
    
- Role
    
- Permissions
    

### **5. Identity Lifecycle Management**

Managing identities throughout their existence.

It includes:

- User registration
    
- Account activation
    
- Updating user details
    
- Changing permissions
    
- Account suspension
    
- Account deletion
    

### **6. Single Sign-On (SSO)**

**SSO** allows a user to access multiple related applications using one login session.

Example:

You log in once using your Google account and access multiple supported applications without separately entering your password each time.

### **7. Multi-Factor Authentication (MFA)**

MFA requires two or more different authentication factors.

Common factors:

- Something you know: Password or PIN.
    
- Something you have: Phone or security key.
    
- Something you are: Fingerprint or face.
    

Example:

Password + OTP.

## **Identity Management in Web Services**

Web services need a secure method to identify users and applications communicating with them.

Common technologies include:

|Technology|Purpose|
|---|---|
|OAuth 2.0|Delegated authorization|
|OpenID Connect (OIDC)|Authentication and identity information|
|SAML|Exchange of authentication and authorization-related assertions|
|API Keys|Identify and control access to API clients|
|JWT|Compact token format used to carry claims|

**Important distinction:** OAuth 2.0 is primarily an authorization framework, whereas OpenID Connect adds an authentication layer on top of OAuth 2.0.

# **4. Authorization Patterns**

## **Definition**

**Authorization** is the process of determining whether an authenticated user or system is permitted to access a particular resource or perform a specific action.

Example:

A logged-in student can view marks but cannot delete student records.

## **Important Authorization Patterns**

### **1. Role-Based Access Control (RBAC)**

In RBAC, permissions are assigned to roles, and users are assigned those roles.

Example:

|Role|Permissions|
|---|---|
|Admin|Manage all users|
|Teacher|Add and update marks|
|Student|View marks|

**Advantages:**

- Easy to manage
    
- Suitable for organizations
    
- Simplifies permission assignment
    

**Disadvantage:**

Too many roles may make management complicated.

### **2. Attribute-Based Access Control (ABAC)**

In ABAC, access is granted based on attributes of the user, resource, action and environment.

Example:

A teacher can access student marks only if:

- The teacher belongs to that department.
    
- The requested action is permitted.
    
- The request is made under allowed conditions.
    

**Advantages:**

- Flexible
    
- Supports complex access rules
    
- Considers multiple conditions
    

**Disadvantage:**

More complex to configure and manage.

### **3. Discretionary Access Control (DAC)**

In DAC, the owner of a resource decides who can access it.

Example:

A file owner gives another user permission to read or edit a file.

**Advantages:**

- Flexible
    
- Resource owners control sharing
    

**Disadvantage:**

Permissions can become difficult to manage.

### **4. Mandatory Access Control (MAC)**

In MAC, access is controlled by a central authority using predefined security policies and classifications.

Example:

Government information may be classified as:

- Confidential
    
- Secret
    
- Top Secret
    

Users can access information only if their security clearance permits it.

**Advantages:**

- Strong centralized security
    
- Suitable for highly sensitive environments
    

**Disadvantage:**

Less flexible for ordinary users.

## **Comparison of Authorization Patterns**

|Basis|RBAC|ABAC|DAC|MAC|
|---|---|---|---|---|
|Full form|Role-Based|Attribute-Based|Discretionary|Mandatory|
|Access based on|Roles|Attributes|Owner's decision|Security policy/labels|
|Control|Role permissions|Rules and conditions|Resource owner|Central authority|
|Flexibility|Medium|High|High|Low|
|Example|College roles|Department + time|File sharing|Classified documents|

Exam tip: RBAC and ABAC are especially important to understand with examples.

# **5. Security Considerations and Challenges**

## **Definition**

**Security considerations** are the important factors that must be evaluated while designing, developing, deploying and maintaining secure web applications and servers.

## **Major Security Considerations**

### **1. Confidentiality**

Sensitive information should only be accessible to authorized users.

### **2. Integrity**

Data should not be modified without permission.

### **3. Availability**

Applications should remain accessible to legitimate users.

### **4. Authentication**

Verify user identities.

### **5. Authorization**

Provide only necessary permissions.

### **6. Encryption**

Protect sensitive data during transmission and storage.

### **7. Secure Coding**

Follow secure programming practices to avoid vulnerabilities.

### **8. Regular Updates**

Install security patches and updates.

### **9. Backup and Recovery**

Maintain backups to recover from attacks and failures.

### **10. Monitoring**

Monitor logs and activities to identify suspicious behavior.

## **Major Security Challenges**

1. **Cyber attacks:** Applications are continuously targeted by attackers.
    
2. **Zero-day vulnerabilities:** Unknown or unpatched vulnerabilities may be exploited.
    
3. **Weak passwords:** Easily guessed or reused passwords increase risk.
    
4. **Insider threats:** Employees or authorized users may misuse access.
    
5. **Data breaches:** Sensitive user information may be exposed.
    
6. **Misconfiguration:** Incorrect server or database settings can create weaknesses.
    
7. **Third-party risks:** External libraries and services may introduce vulnerabilities.
    
8. **Rapid technology changes:** New technologies create new security risks.
    
9. **Lack of awareness:** Users may fall victim to phishing and social engineering.
    

# **6. Intrusion**

## **Definition**

**Intrusion** is an unauthorized attempt to access, enter, manipulate or misuse a computer system, network or application.

In simple words:

When someone enters or tries to enter a system without permission, it is called intrusion.

### **Examples**

- Unauthorized login
    
- Hacking a website
    
- Accessing confidential files
    
- Installing malicious software
    
- Exploiting a server vulnerability
    

## **Types of Intrusion**

### **1. External Intrusion**

An attacker outside the organization tries to access its systems.

Example: An outsider hacks a company server.

### **2. Internal Intrusion**

An employee or authorized user misuses their access privileges.

Example: An employee steals confidential company data.

## **Prevention Techniques**

- Strong authentication
    
- Firewalls
    
- Intrusion Detection Systems
    
- Intrusion Prevention Systems
    
- Access control
    
- Regular updates
    
- Security monitoring
    
- Network segmentation
    

# **7. Physical Theft**

## **Definition**

**Physical theft** refers to the unauthorized physical stealing of computers, servers, storage devices or other hardware containing sensitive information.

### **Examples**

- Stealing a company laptop.
    
- Stealing a server from a data center.
    
- Theft of USB drives containing confidential files.
    
- Stealing backup storage devices.
    

## **Effects**

1. Loss of valuable hardware.
    
2. Exposure of confidential information.
    
3. Financial loss.
    
4. Business disruption.
    
5. Identity theft if personal information is exposed.
    

## **Prevention**

1. Use CCTV cameras.
    
2. Install biometric or card-based access systems.
    
3. Keep servers in locked rooms.
    
4. Use disk encryption.
    
5. Maintain backups.
    
6. Use laptop tracking and remote-wipe features.
    
7. Restrict physical access to authorized people.
    

**Important:** Physical security is also a part of cybersecurity because attackers can steal or directly access the hardware containing digital information.

# **8. Abuse of Privileges**

## **Definition**

**Abuse of privileges** occurs when an authorized user misuses the permissions granted to them to access, modify, steal or damage information.

In simple words:

A person has permission to access a system but uses that permission for an unauthorized purpose.

### **Example**

A database administrator has permission to access customer records.

The administrator copies confidential customer information and sells it.

This is abuse of privileges.

## **Types**

### **1. Intentional Abuse**

A user deliberately misuses their access.

Example: An employee steals company data.

### **2. Unintentional Abuse**

A user accidentally exposes or damages information due to carelessness.

Example: An employee mistakenly shares confidential files publicly.

## **Prevention**

- Principle of Least Privilege (PoLP)
    
- Role-Based Access Control
    
- Activity monitoring
    
- Audit logs
    
- Separation of duties
    
- Regular permission reviews
    
- Employee awareness training
    

### **Principle of Least Privilege**

Every user should receive only the minimum permissions required to perform their job.

Example:

A student should not receive administrator access to the college database.

# **9. Malware Infection**

## **Definition**

**Malware (Malicious Software)** is any software intentionally designed to damage, disrupt, spy on, steal information from or gain unauthorized access to computer systems.

In simple words:

Malware is harmful software that performs unwanted or malicious activities.

## **Types of Malware**

### **1. Virus**

A virus is malware that attaches itself to a legitimate file or program and spreads when the infected host is executed.

Example: An infected file damages other files when opened.

### **2. Worm**

A worm is malware that can self-replicate and spread across systems or networks without attaching itself to a host file.

Example: A worm spreads automatically through vulnerable computers on a network.

### **3. Trojan Horse**

A Trojan horse is malicious software that disguises itself as legitimate or useful software to trick users into installing or running it.

Example: A fake software installer secretly installs malware.

### **4. Ransomware**

Ransomware locks access to files or systems, commonly by encrypting data, and demands payment to restore access.

Example: A company cannot access its files because they have been encrypted by ransomware.

### **5. Spyware**

Spyware secretly monitors user activities and collects information without proper authorization.

Example: Software secretly collects browsing or personal information.

### **6. Adware**

Adware displays unwanted advertisements, sometimes while also tracking user activity or introducing security risks.

### **7. Rootkit**

A rootkit is malware designed to hide malicious activity and maintain privileged access to a system.

### **8. Keylogger**

A keylogger records keyboard input and may be used to steal passwords or other sensitive information.

## **Comparison of Malware**

|Malware|Main characteristic|
|---|---|
|Virus|Attaches to host files/programs|
|Worm|Self-replicates and spreads|
|Trojan|Disguises itself as legitimate software|
|Ransomware|Locks/encrypts data for ransom|
|Spyware|Secretly collects information|
|Adware|Displays unwanted advertisements|
|Rootkit|Hides malicious activity|
|Keylogger|Records keyboard input|

### **How does malware infect a system?**

Common infection methods:

1. Opening infected email attachments.
    
2. Downloading software from untrusted websites.
    
3. Clicking malicious links.
    
4. Using infected USB devices.
    
5. Exploiting outdated software.
    
6. Installing fake applications.
    
7. Visiting compromised websites.
    

## **Prevention of Malware Infection**

- Install trusted anti-malware software.
    
- Keep operating systems updated.
    
- Avoid suspicious links and attachments.
    
- Download software from trusted sources.
    
- Scan removable storage devices.
    
- Use firewalls.
    
- Maintain regular backups.
    
- Avoid using unauthorized software.
    

# **10. Intrusion Detection and Prevention Techniques**

This is one of the most important topics in the unit.

## **What is Intrusion Detection?**

**Intrusion Detection** is the process of monitoring computer systems and networks to identify unauthorized access, suspicious activities or security attacks.

In simple words:

It means identifying when someone is trying to attack or misuse a system.

## **What is Intrusion Prevention?**

**Intrusion Prevention** is the process of detecting and automatically taking action to stop or block malicious activities before they cause damage.

### **Difference between Detection and Prevention**

|Intrusion Detection|Intrusion Prevention|
|---|---|
|Identifies suspicious activities|Detects and blocks malicious activities|
|Generates alerts|Takes preventive action|
|Mainly monitors activity|Monitors and actively controls activity|
|Does not necessarily stop attacks|Attempts to stop attacks|
|Example: IDS|Example: IPS|

## **Important Intrusion Detection Techniques**

### **1. Signature-Based Detection**

It detects attacks by comparing system or network activity with a database of known attack patterns called signatures.

**Example:**

An IDS recognizes a known malware pattern and generates an alert.

Advantages:

- Effective against known attacks.
    
- Usually provides accurate detection for recognized patterns.
    
- Easy to understand and maintain when signatures are updated.
    

Disadvantages:

- Cannot reliably detect completely new attacks without known signatures.
    
- Requires regular signature updates.
    

### **2. Anomaly-Based Detection**

It detects suspicious activities by comparing current behavior with previously established normal behavior.

**Example:**

A user normally downloads 10 MB of data daily but suddenly downloads 10 GB of confidential data.

The system may identify this unusual activity as suspicious.

Advantages:

- Can detect previously unknown attacks.
    
- Identifies unusual behavior.
    

Disadvantages:

- May generate false alarms.
    
- Requires a reliable baseline of normal behavior.
    

### **3. Heuristic-Based Detection**

It uses predefined rules, characteristics or behavioral indicators to identify suspicious activities, rather than relying only on exact known signatures.

Example:

A security system identifies a program as suspicious because it exhibits behaviors commonly associated with malware.

### **4. Behavior-Based Detection**

It observes how a program or user behaves and identifies potentially malicious actions.

Example:

An application suddenly tries to modify many system files without authorization.

## **Intrusion Prevention Techniques**

1. **Firewall:** Blocks unauthorized network traffic.
    
2. **IPS:** Detects and blocks suspicious network activities.
    
3. **Access Control:** Restricts access to authorized users.
    
4. **Authentication:** Verifies user identity.
    
5. **Encryption:** Protects sensitive information.
    
6. **Security Patching:** Fixes known vulnerabilities.
    
7. **Network Segmentation:** Separates networks to limit attack spread.
    
8. **Anti-Malware:** Detects and removes malicious software.
    
9. **Monitoring:** Continuously monitors system activities.
    

## **IDS vs IPS**

[Insight | Insight | Cyber Security | 資安監控中心（SOC）](https://images.openai.com/static-rsc-4/DIKf8RF8ogUTxnodyGcEVuoB-GIGJoPfTzuX_s37tVRpLPF4-4hhXb5nNKnPU5KKYSiensJOZa2lmY42Zw3LY8Zoi8O8L_oth6sY0qnMrZ37dSfxzV7K0BQnEdDbuJbbzUIsPndUQxreqNCgKjyhCRPGDaMZ8XrUDZrL-jWOHuk?purpose=inline)

[cybersecurity-hk.com](https://www.cybersecurity-hk.com/soc.html?utm_source=chatgpt.com)

|IDS|IPS|
|---|---|
|Intrusion Detection System|Intrusion Prevention System|
|Detects suspicious activities|Detects and blocks suspicious activities|
|Primarily monitors and alerts|Monitors and actively prevents|
|Generally works passively|Generally placed inline with traffic|
|Does not necessarily block attacks|Can block malicious traffic|
|Example: Alerting about an attack|Example: Dropping malicious packets|

**Memory trick:**

- IDS = Identify and Inform.
    
- IPS = Identify and Prevent.
    

# **11. Anti-Malware Software**

## **Definition**

**Anti-Malware Software** is a security program designed to detect, prevent, quarantine and remove malicious software from computers and networks.

In simple words:

It protects a computer from harmful software such as viruses, worms, spyware, ransomware and Trojans.

Examples:

- Microsoft Defender
    
- Malwarebytes
    
- Bitdefender
    
- ESET
    

## **Main Functions of Anti-Malware Software**

### **1. Malware Detection**

Identifies malicious software present in a system.

### **2. Real-Time Protection**

Continuously monitors files, programs and activities to detect threats.

### **3. Malware Removal**

Removes detected malicious software from the system.

### **4. Quarantine**

Isolates suspicious files so they cannot easily harm the system.

### **5. Scheduled Scanning**

Scans the system automatically at predefined times.

### **6. Automatic Updates**

Updates malware signatures and detection capabilities to identify newer threats.

### **7. Web Protection**

Helps block malicious websites and dangerous downloads.

## **Working of Anti-Malware Software**

[All About Antivirus: Benefits, Working, Future Trends & More | Virtual Codes Vault](https://images.openai.com/static-rsc-4/KuiJmFEPvl355wRddvLiXDGZ6vTKXKj5DY7zJPACnRxKVGwzfM4_9uMZUF_TLoRjv3p1KjI9sqOniPWQ7cDmB2Alx9ifcHG7yY8kegIq8tOja_A7ttmR3Mxcq8Y0xejl0zmzwo7hkRmYL4aOmJzrf3DlsDT9DDIZS2ihQFnyzG0?purpose=inline)

[virtualcodes.net](https://virtualcodes.net/blog/antivirus-guide?utm_source=chatgpt.com)

**Step 1:** Scans files, programs and system activities.

**Step 2:** Checks for suspicious characteristics or known malware signatures.

**Step 3:** Identifies potentially malicious files.

**Step 4:** Alerts the user and may quarantine the suspicious file.

**Step 5:** Removes or blocks the threat.

## **Types of Malware Detection Used**

1. Signature-based detection
    
2. Heuristic detection
    
3. Behavior-based detection
    
4. Cloud-based detection
    

## **Advantages**

- Protects against malware infections.
    
- Detects harmful files.
    
- Provides real-time protection.
    
- Helps prevent data theft.
    
- Improves overall system security.
    

## **Limitations**

- Cannot guarantee protection against every new threat.
    
- May sometimes generate false positives.
    
- Requires regular updates.
    
- Can consume system resources.
    
- Cannot replace safe user behavior and regular backups.
    

# **12. Network-Based Intrusion Detection System (NIDS)**

## **Definition**

A **Network-Based Intrusion Detection System (NIDS)** is a security system that monitors network traffic to detect suspicious activities, unauthorized access and potential attacks.

In simple words:

NIDS watches the network and identifies suspicious traffic.

## **Working of NIDS**

[Intrusion Detection System (IDS): What It Is and Why It Matters](https://images.openai.com/static-rsc-4/bjOy_OnBIV2PeCZqnGvD708l5j3l21pI4RBY2ifOR7ML95e3zfpTG194N9kVL1j1KhgQFSQTAfm7rBx5VzTONlvZPs0FSEpt8KCVmTm9zZnAhqNhLxhESOsjNVPSzsl9sfn96rbTARrEdeFLAOa3O9WICcSoU-bWfo3j7yW-lYk?purpose=inline)

[g2.com](https://www.g2.com/articles/intrusion-detection-system?utm_source=chatgpt.com)

1. NIDS receives a copy of network traffic through a monitoring point.
    
2. It analyzes packets and network activities.
    
3. It compares traffic against known attack signatures or normal behavior.
    
4. It identifies suspicious activities.
    
5. It generates alerts for the security administrator.
    
6. The administrator investigates and takes appropriate action.
    

## **Features of NIDS**

- Monitors network traffic.
    
- Detects suspicious communication.
    
- Identifies known attack patterns.
    
- Helps detect unauthorized network activities.
    
- Generates security alerts.
    
- Provides network security monitoring.
    

## **Advantages**

1. Monitors multiple devices on a network.
    
2. Detects suspicious network traffic.
    
3. Helps identify network attacks.
    
4. Does not usually require installation on every computer.
    
5. Provides centralized network monitoring.
    

## **Disadvantages**

1. Encrypted traffic may limit inspection of its contents.
    
2. High traffic volumes may affect performance.
    
3. May generate false positives.
    
4. Cannot always identify attacks that occur entirely within an individual host.
    
5. Usually detects and alerts rather than automatically blocking attacks.
    

## **NIDS vs HIDS**

|NIDS|HIDS|
|---|---|
|Network-Based IDS|Host-Based IDS|
|Monitors network traffic|Monitors an individual host|
|Usually deployed at network monitoring points|Installed on individual computers or servers|
|Detects suspicious network communication|Detects suspicious system activities|
|Monitors multiple devices' traffic|Monitors a specific device|
|Example: Detecting suspicious network packets|Example: Detecting unauthorized file modification|

**Memory trick:**

- NIDS = Network Watchman.
    
- HIDS = Host/Computer Watchman.
    

# **13. Overview of Firewalls**

## **Definition**

A **Firewall** is a network security system that monitors and controls incoming and outgoing network traffic according to predefined security rules.

In simple words:

A firewall acts like a security guard between a trusted network and an untrusted network.

### **Example**

When an organization connects its internal network to the Internet, a firewall helps control which network connections are allowed or blocked.

[How the Internet Gets to Your App: A Tour Through Networking Hardware - DEV Community](https://images.openai.com/static-rsc-4/HB6bfwSKbWzUrBuAZDThQgAOwRqrPDX_yhNzg33qFAtO9pgh_v44133p2P5P-tWW4fu3G56zL9Sas59nenPaxax-NH69cBDha8XB2WGdQoS3guP4kqSuGBRZanqcco5rYPc4YS5w70dhCs91ERzqD_SMVeBqdd8Deu0piYG1pT0?purpose=inline)

[dev.to](https://dev.to/dev_avi/how-the-internet-gets-to-your-app-a-tour-through-networking-hardware-12eg?utm_source=chatgpt.com)

## **Main Functions of Firewall**

### **1. Traffic Filtering**

Allows or blocks network traffic based on security rules.

### **2. Access Control**

Prevents unauthorized network connections.

### **3. Network Protection**

Helps protect internal networks from external threats.

### **4. Monitoring**

Maintains logs of network traffic and security events.

### **5. Application Control**

Some advanced firewalls can inspect and control application-level traffic.

### **6. Network Segmentation**

Helps separate different network zones and control communication between them.

## **14. Types of Firewalls**

This is a very important long-answer question.

### **1. Packet Filtering Firewall**

**Definition:** A packet filtering firewall examines individual network packets and allows or blocks them based on predefined rules.

It checks information such as:

- Source IP address
    
- Destination IP address
    
- Source port
    
- Destination port
    
- Protocol
    

**Example:**

A firewall blocks incoming traffic from a particular IP address.

Advantages:

- Simple.
    
- Fast.
    
- Requires relatively fewer resources.
    

Disadvantages:

- Does not deeply inspect application data.
    
- Cannot understand the complete context of a connection.
    

### **2. Stateful Inspection Firewall**

**Definition:** A stateful firewall monitors the state of active network connections and makes decisions based on the connection context.

It maintains a state table containing information about active connections.

Example:

When an internal user initiates a permitted connection to a website, the firewall recognizes the returning traffic as part of that established connection.

Advantages:

- More secure than basic stateless packet filtering.
    
- Understands connection states.
    
- Provides better traffic control.
    

Disadvantages:

- Uses more resources.
    
- Requires maintaining connection-state information.
    

### **3. Proxy Firewall (Application-Level Gateway)**

**Definition:** A proxy firewall acts as an intermediary between a client and a destination server and can inspect application-level communication.

Working:

**Client → Proxy Firewall → Internet Server**

The client communicates with the proxy, and the proxy communicates with the destination server.

Advantages:

- Can inspect application-level traffic.
    
- Hides internal client details from external servers.
    
- Can enforce application-level security rules.
    

Disadvantages:

- May introduce latency.
    
- Requires more configuration.
    
- May need application-specific support.
    

### **4. Circuit-Level Gateway**

**Definition:** A circuit-level gateway monitors and controls network connections by checking whether a session or connection is established according to security rules.

It generally does not deeply inspect the application data itself.

Example:

It checks whether a permitted TCP connection has been established.

Advantages:

- Controls connection establishment.
    
- Can hide internal network details.
    
- Relatively lightweight compared with deep application inspection.
    

Disadvantages:

- Does not deeply inspect application content.
    
- Cannot detect every application-level attack.
    

### **5. Next-Generation Firewall (NGFW)**

**Definition:** A Next-Generation Firewall is an advanced firewall that combines traditional firewall functions with additional security capabilities such as deep packet inspection, application awareness and intrusion prevention.

Features:

- Application-level awareness.
    
- Deep packet inspection.
    
- Intrusion prevention.
    
- Malware detection capabilities.
    
- User-based access policies.
    

Advantages:

- Advanced threat detection.
    
- Better application control.
    
- Combines multiple security capabilities.
    

Disadvantages:

- Expensive.
    
- Complex configuration.
    
- Requires skilled administration.
    

### **Comparison of Firewall Types**

|Type|Main working|Important feature|
|---|---|---|
|Packet Filtering|Checks packet headers|IP, port, protocol|
|Stateful Inspection|Tracks connections|Connection state|
|Proxy Firewall|Acts as intermediary|Application-level inspection|
|Circuit-Level Gateway|Checks sessions/connections|Connection establishment|
|NGFW|Advanced traffic inspection|IPS and application awareness|

### **Important distinction: Hardware vs Software Firewall**

|Hardware Firewall|Software Firewall|
|---|---|
|Dedicated physical device or appliance|Program installed on a computer/server|
|Protects a network or network segment|Protects an individual host|
|Commonly used in organizations|Commonly used on personal computers and servers|
|Centralized network-level control|Host-level traffic control|

# **15. User Management**

## **Definition**

**User Management** is the process of creating, maintaining, controlling and removing user accounts and managing their permissions in a computer system or network.

In simple words:

User management decides who can use a system and what they can do inside it.

### **Example**

In a college management system:

- Admin can manage all accounts.
    
- Teacher can manage marks.
    
- Student can view their own marks.
    

Each user has a different role and permission.

## **Main Activities of User Management**

### **1. User Registration**

Creating a new user account.

Example: A student registers on the college portal.

### **2. User Authentication**

Verifying the identity of a user.

Example: Login using username and password.

### **3. User Authorization**

Determining the resources and actions a user can access.

Example: A student cannot access the administrator dashboard.

### **4. Role Assignment**

Assigning roles according to the user's responsibilities.

Examples:

- Administrator
    
- Teacher
    
- Student
    
- Manager
    
- Employee
    

### **5. Permission Management**

Giving or removing permissions according to job requirements.

Example:

A teacher can update marks, but a student can only view marks.

### **6. Password Management**

Managing password creation, reset and security.

Security practices:

- Strong password requirements.
    
- Secure password storage.
    
- Password reset verification.
    
- Multi-factor authentication.
    

### **7. Account Monitoring**

Monitoring user activities to identify suspicious behavior.

### **8. Account Deactivation and Deletion**

Disabling or removing accounts when users leave an organization or no longer need access.

## **User Management Lifecycle**

[Top 5 Identity and Access Management (IAM) Best Practices - Businesstechweekly.com](https://images.openai.com/static-rsc-4/9fC_v41nyUaB77jGx2-yqdnPhysXmtPmDeBUpjLUIQHWbWEpe6MUs2XjJBbIKYdv2K7zuBbPeCdV6m3MeQPP2MSYtDZYsayqNdg7A5NiM-Q0Hte_LIBjkFhBpX5B1thlfJ3w04rPgWYG6t4I5yHMS0eJ4Demcf6fqadoR8gqWJ0?purpose=inline)

[businesstechweekly.com](https://www.businesstechweekly.com/cybersecurity/data-security/identity-and-access-management-iam-best-practices/?utm_source=chatgpt.com)

**Step 1: User Creation**

Create a new account.

↓

**Step 2: Authentication Setup**

Set up login credentials and MFA.

↓

**Step 3: Role and Permission Assignment**

Provide the required access.

↓

**Step 4: Monitoring**

Monitor account activities.

↓

**Step 5: Access Review**

Check whether permissions are still required.

↓

**Step 6: Deactivation**

Remove access when the user leaves or no longer requires it.

## **Best Practices for User Management**

1. Apply the Principle of Least Privilege.
    
2. Use strong authentication.
    
3. Enable MFA.
    
4. Assign role-based permissions.
    
5. Regularly review user accounts.
    
6. Remove inactive accounts.
    
7. Monitor user activities.
    
8. Maintain audit logs.
    
9. Avoid sharing user accounts.
    
10. Immediately revoke access when employees leave.
    

# **16. Important Differences for Exam Revision**

These comparisons are particularly useful for short-answer and long-answer questions.

## **A. Authentication vs Authorization**

|Authentication|Authorization|
|---|---|
|Verifies user identity|Determines user permissions|
|Checks who you are|Checks what you can do|
|Happens before authorization|Happens after authentication|
|Example: Password|Example: Admin permission|

**Remember:** Authentication = Identity, Authorization = Permission.

## **B. Virus vs Worm vs Trojan**

|Virus|Worm|Trojan|
|---|---|---|
|Attaches to a host file|Does not need a host file|Disguises itself as legitimate software|
|Usually spreads when infected file runs|Self-replicates and spreads|Tricks users into installing/running it|
|Can damage files|Can spread rapidly across networks|Can steal data or provide unauthorized access|

## **C. IDS vs IPS**

|IDS|IPS|
|---|---|
|Detects attacks|Detects and prevents attacks|
|Generates alerts|Takes blocking action|
|Mainly monitoring|Active prevention|
|Example: NIDS|Example: Network IPS|

## **D. NIDS vs HIDS**

|NIDS|HIDS|
|---|---|
|Monitors network traffic|Monitors individual host|
|Detects network attacks|Detects host-level attacks|
|Monitors network segments|Monitors system files, logs and processes|
|Network-based|Host-based|

## **E. RBAC vs ABAC**

|RBAC|ABAC|
|---|---|
|Access based on roles|Access based on attributes|
|Simpler to manage|More flexible|
|Example: Teacher role|Example: Teacher + department + time|
|Role-based permissions|Attribute-based policies|

## **F. Firewall vs Anti-Malware**

|Firewall|Anti-Malware|
|---|---|
|Controls network traffic|Detects malicious software|
|Protects network connections|Protects files and systems|
|Allows or blocks traffic|Detects, quarantines and removes malware|
|Example: Network firewall|Example: Microsoft Defender|

# **17. Important Technical Terms to Remember**

|Term|Meaning|
|---|---|
|HTTP|Protocol for web communication|
|HTTPS|Secure HTTP using TLS|
|TLS|Protocol providing secure communication|
|SSL|Older predecessor of TLS|
|API|Interface allowing software systems to communicate|
|SSO|Single Sign-On|
|MFA|Multi-Factor Authentication|
|RBAC|Role-Based Access Control|
|ABAC|Attribute-Based Access Control|
|IDS|Intrusion Detection System|
|IPS|Intrusion Prevention System|
|NIDS|Network-Based Intrusion Detection System|
|HIDS|Host-Based Intrusion Detection System|
|Malware|Malicious software|
|Firewall|System that controls network traffic|
|PoLP|Principle of Least Privilege|

# **18. Complete Unit 2 — Quick Revision Sheet**

Read this section twice before entering the examination hall.

**1. Web Application Security**

Protects websites, services, servers and their data.

**2. HTTP Security**

HTTPS, TLS, authentication, authorization, input validation, secure sessions and security headers.

**3. Identity Management**

Creates, maintains and manages digital identities.

**4. Authorization Patterns**

- RBAC → Role
    
- ABAC → Attributes
    
- DAC → Owner's decision
    
- MAC → Central security policy
    

**5. Security Considerations**

CIA, authentication, authorization, encryption, updates and monitoring.

**6. Intrusion**

Unauthorized access to a system.

**7. Physical Theft**

Stealing hardware or storage devices.

**8. Abuse of Privileges**

Misusing authorized access.

**9. Malware**

- Virus → Attaches to files
    
- Worm → Self-replicates
    
- Trojan → Disguises itself
    
- Ransomware → Locks/encrypts data
    
- Spyware → Spies on users
    
- Adware → Unwanted advertisements
    
- Rootkit → Hides malicious activity
    
- Keylogger → Records keystrokes
    

**10. Intrusion Detection**

- Signature → Known attack patterns
    
- Anomaly → Unusual behavior
    
- Heuristic → Suspicious characteristics
    

**11. Intrusion Prevention**

Detects and blocks malicious activities.

**12. Anti-Malware**

Detects, quarantines and removes malware.

**13. NIDS**

Monitors network traffic.

**14. Firewalls**

- Packet Filtering → Checks packets
    
- Stateful → Tracks connections
    
- Proxy → Intermediary
    
- Circuit-Level → Checks sessions
    
- NGFW → Advanced inspection and protection
    

**15. User Management**

User creation → Authentication → Permissions → Monitoring → Access review → Deactivation.

# **19. Most Expected University Exam Questions**

I recommend preparing these questions in the following order.

## **Very high priority — Prepare full answers**

1. What is Identity Management? Explain its components and role in web services.
    
2. Explain different Authorization Patterns (RBAC, ABAC, DAC and MAC).
    
3. What is Intrusion Detection and Prevention? Explain different detection techniques.
    
4. Explain different types of malware with examples.
    
5. What is a Firewall? Explain its different types with diagrams.
    
6. Explain Network-Based Intrusion Detection System (NIDS), its working, advantages and disadvantages.
    
7. What is Anti-Malware Software? Explain its working and functions.
    

## **High priority — Prepare 5-mark answers**

8. Explain basic security mechanisms for HTTP applications and services.
    
9. Explain security considerations and challenges in web applications.
    
10. Explain intrusion and its prevention techniques.
    
11. What is physical theft? Explain its effects and prevention.
    
12. Explain abuse of privileges with examples.
    
13. Explain User Management and its lifecycle.
    
14. Differentiate between IDS and IPS.
    
15. Differentiate between NIDS and HIDS.
    
16. Differentiate between authentication and authorization.
    

## **Short-answer questions — 2 marks**

17. Define HTTP and HTTPS.
    
18. What is TLS?
    
19. Define SSO.
    
20. What is MFA?
    
21. Define RBAC.
    
22. What is ransomware?
    
23. What is a Trojan horse?
    
24. Define NIDS.
    
25. What is a stateful firewall?
    
26. What is the Principle of Least Privilege?
    

_These are syllabus-based revision priorities, not predictions based on your university's actual previous-paper frequency._

# **20. Last-Minute Study Plan (2.5–3 Hours)**

If you have limited time, follow this sequence.

## **Your revision schedule**

**Session 1 — 40 minutes**

Highest priority

- Identity Management
    
- Authorization Patterns
    
- Authentication vs Authorization
    

**Session 2 — 35 minutes**

- Malware types
    
- Intrusion
    
- Physical Theft
    
- Abuse of Privileges
    

**Session 3 — 40 minutes**

- IDS and IPS
    
- Detection techniques
    
- NIDS vs HIDS
    
- Anti-Malware
    

**Session 4 — 35 minutes**

- Firewall definition
    
- All five firewall types
    
- Firewall comparisons
    

**Session 5 — 25 minutes**

- HTTP and HTTPS security
    
- Security considerations
    
- User Management
    

**Final revision — 15 minutes**

- Read quick revision sheet.
    
- Recall definitions without looking.
    
- Revise comparison tables.
    

# **21. Test Yourself Before the Exam**

Try answering these without looking at the notes. This will help you check whether you actually remember the concepts.

**Unit 2 MCQ Practice**

0/8 answered

**Q****1****.** **Which authorization model assigns permissions according to user roles?**

ABAC

RBAC

DAC

MAC

**Q****2****.** **Which protocol provides secure HTTP communication?**

FTP

HTTP

HTTPS

SMTP

**Q****3****.** **Which malware can self-replicate without attaching to a host file?**

Virus

Worm

Trojan

Spyware

**Q****4****.** **Which system monitors network traffic to detect suspicious activities?**

HIDS

NIDS

Anti-malware

Proxy

**Q****5****.** **Which security system actively blocks detected malicious traffic?**

IDS

IPS

HIDS only

Log monitor

**Q****6****.** **Which firewall tracks active network connections?**

Packet filtering

Stateful inspection

Circuit-level only

Basic proxy

**Q****7****.** **What does the Principle of Least Privilege mean?**

Give everyone admin access

Give minimum required permissions

Disable all accounts

Share passwords

**Q****8****.** **Which technology allows one login to access multiple applications?**

NIDS

SSO

IPS

TLS

Submit answers

**My final advice:** Don't just memorize definitions. For every major topic, remember four things: **Definition → Working → Example → Advantages/Disadvantages or Prevention.** This structure will help you write complete 5–10 mark answers even if the question is phrased differently.

Best of luck for your semester examination!