
---

# **UNIT 5 – APPLICATION LAYER**

Computer Networks · University Exam Notes · Complete & Exam-Oriented

These notes cover all the topics in your syllabus with important definitions, diagrams, working procedures, examples and comparison tables. The focus is on material you can understand, remember and reproduce in your examination without unnecessary length.

## **Syllabus Covered**

1. Application Layer
    
2. File Transfer, Access and Management
    
3. Electronic Mail
    
4. Virtual Terminals
    
5. Other Applications
    
6. Example Networks – Internet and Public Networks
    

# **1. APPLICATION LAYER**

## **1.1 Definition**

The **Application Layer is Layer 7 (the topmost layer) of the OSI model**. It provides network services and an interface through which user applications communicate over a network.

It allows users to access services such as file transfer, email, remote login and web browsing.

### **Position in OSI Model**

```
┌──────────────────────────────┐
│ 7. APPLICATION LAYER         │ ← Current topic
├──────────────────────────────┤
│ 6. Presentation Layer        │
├──────────────────────────────┤
│ 5. Session Layer             │
├──────────────────────────────┤
│ 4. Transport Layer           │
├──────────────────────────────┤
│ 3. Network Layer             │
├──────────────────────────────┤
│ 2. Data Link Layer           │
├──────────────────────────────┤
│ 1. Physical Layer            │
└──────────────────────────────┘
```

## **1.2 Functions of Application Layer**

1. **File Transfer:** Allows users to transfer files between computers.
    
2. **Electronic Mail:** Provides services for sending and receiving emails.
    
3. **Remote Login:** Allows users to access computers remotely.
    
4. **Web Services:** Provides access to websites and web applications.
    
5. **Name Services:** Converts domain names into IP addresses using DNS.
    
6. **Network Management:** Allows monitoring and management of network devices.
    

### **Examples of Application Layer Protocols**

|Protocol|Full Form / Purpose|
|---|---|
|HTTP|Hypertext Transfer Protocol|
|HTTPS|HTTP Secure|
|FTP|File Transfer Protocol|
|SMTP|Simple Mail Transfer Protocol|
|POP3|Post Office Protocol Version 3|
|IMAP|Internet Message Access Protocol|
|DNS|Domain Name System|
|Telnet|Remote terminal access|
|SSH|Secure Shell|
|DHCP|Dynamic Host Configuration Protocol|
|SNMP|Simple Network Management Protocol|

**Important:** The Application Layer provides services to applications; it is not the application software itself. For example, a browser uses HTTP or HTTPS to communicate with web servers.

# **2. FILE TRANSFER, ACCESS AND MANAGEMENT (FTAM)**

## **2.1 Definition**

**File Transfer, Access and Management (FTAM)** is an OSI application-layer service that allows users to transfer, access and manage files stored on remote computer systems.

It provides facilities for handling files between different computer systems.

### **Main Functions of FTAM**

**1. File Transfer**

Transfers files from one computer to another.

**2. File Access**

Allows users to access files stored on remote systems.

**3. File Management**

Allows operations such as:

- Creating files.
    
- Deleting files.
    
- Renaming files.
    
- Reading and writing files.
    
- Modifying file attributes.
    

## **2.2 Working of File Transfer**

Suppose Computer A wants to transfer a file to Computer B.

```
       COMPUTER A
            |
            v
      Select File
            |
            v
      File Transfer
        Protocol
            |
            v
         NETWORK
            |
            v
       COMPUTER B
            |
            v
      Receive File
            |
            v
       Store File
```

### **Steps**

1. The sender establishes communication with the receiver.
    
2. The required file is selected.
    
3. The file is transferred through the network.
    
4. The receiver accepts the file.
    
5. The file is stored at the destination.
    

## **2.3 FTP – File Transfer Protocol**

**FTP is an application-layer protocol used to transfer files between a client and a server over a TCP/IP network.**

It supports uploading and downloading files.

### **FTP Architecture**

```
       FTP CLIENT              FTP SERVER
     +------------+          +------------+
     | User       |          | File       |
     | Interface  |          | System     |
     +------------+          +------------+
            |                       |
     Control Connection (TCP 21)
            |=======================|
            |                       |
     Data Connection (TCP)
            |=======================|
            |                       |
       Upload/Download Files
```

### **Working of FTP**

1. The client connects to the FTP server.
    
2. The user authenticates when required.
    
3. The client sends commands to the server.
    
4. A separate data connection is used to transfer files or directory listings.
    
5. The connection is closed after communication.
    

### **FTP Connections**

FTP uses two separate connections:

|Connection|Purpose|
|---|---|
|Control Connection|Sends commands and receives responses|
|Data Connection|Transfers files and directory listings|

The traditional control connection uses TCP port **21**. The data connection depends on the FTP mode.

### **FTP Modes**

**1. Active Mode:** The server initiates the data connection toward the client.

**2. Passive Mode:** The client initiates the data connection to a server-selected port.

### **Advantages of FTP**

- Transfers files between different computers.
    
- Supports uploading and downloading.
    
- Supports file and directory operations.
    
- Useful for transferring large files.
    

### **Limitations of FTP**

- Traditional FTP does not encrypt credentials or file contents.
    
- Plain FTP is insecure on untrusted networks.
    
- Firewall configuration can be complicated.
    

**Important:** SFTP (SSH File Transfer Protocol) and FTPS (FTP over TLS) are secure alternatives, but they are different protocols/mechanisms.

## **2.4 FTAM vs FTP**

|FTAM|FTP|
|---|---|
|OSI file-management application protocol|TCP/IP file-transfer protocol|
|Supports file transfer, access and management|Primarily provides file transfer and related operations|
|Based on OSI standards|Based on TCP/IP|
|More extensive file-management model|Commonly used for practical file transfer|

**Exam point:** FTAM is the formal OSI application-layer standard, whereas FTP is the widely used TCP/IP file-transfer protocol.

# **3. ELECTRONIC MAIL (E-MAIL)**

## **3.1 Definition**

**Electronic Mail (E-mail) is an application-layer service that allows users to send and receive digital messages over a computer network or the Internet.**

It supports the exchange of text, documents, images and other attachments.

Examples: Gmail, Outlook and Yahoo Mail.

## **3.2 Components of E-mail System**

**1. User Agent (UA)**

Software used by users to compose, send, receive and read emails.

Examples: Gmail application and Outlook.

**2. Mail Transfer Agent (MTA)**

Transfers email messages between mail servers using SMTP.

**3. Mailbox**

Stores incoming email messages for users.

**4. Mail Access Agent**

Allows users to retrieve and access stored messages, commonly using POP3 or IMAP.

## **3.3 E-mail Architecture**

```
         SENDER
            |
            v
      User Agent (UA)
            |
            v
      Sender Mail Server
            |
            | SMTP
            v
      Receiver Mail Server
            |
            v
      Receiver Mailbox
            |
        POP3 / IMAP
            |
            v
      Receiver User Agent
            |
            v
      READ EMAIL
```

## **3.4 Working of E-mail**

1. Sender composes an email using a user agent.
    
2. The email is submitted to the sender's mail server.
    
3. SMTP is used to transfer the email toward the receiver's mail server.
    
4. The receiver's mail server stores the email in the mailbox.
    
5. The receiver retrieves or accesses the email using POP3 or IMAP.
    
6. The receiver reads the email.
    

## **3.5 E-mail Protocols**

Three important protocols are:

### **A. SMTP – Simple Mail Transfer Protocol**

SMTP is used for **sending and transferring email messages**.

Functions:

- Sends emails from a client to a mail server.
    
- Transfers emails between mail servers.
    
- Uses TCP.
    
- Common ports: 25 (server-to-server transfer), 587 (message submission), and 465 (message submission over implicit TLS).
    

### **B. POP3 – Post Office Protocol Version 3**

POP3 is used by an email client to retrieve messages from a mail server.

Functions:

- Downloads emails from the server.
    
- Often used for offline email access.
    
- May delete messages from the server depending on client settings.
    

Common ports:

- 110 (unencrypted)
    
- 995 (POP3 over TLS)
    

### **C. IMAP – Internet Message Access Protocol**

IMAP allows users to access and manage emails stored on a mail server.

Functions:

- Keeps emails on the server.
    
- Synchronizes email across multiple devices.
    
- Supports folders and message management.
    
- Allows users to access messages without downloading everything permanently.
    

Common ports:

- 143 (unencrypted)
    
- 993 (IMAP over TLS)
    

## **3.6 SMTP vs POP3 vs IMAP**

Very important exam comparison

|Feature|SMTP|POP3|IMAP|
|---|---|---|---|
|Purpose|Sending emails|Receiving emails|Accessing/managing emails|
|Main function|Transfers messages|Downloads messages|Synchronizes messages|
|Storage|Transfers messages|Often local after download|Primarily on server|
|Multiple devices|Not its main purpose|Less suitable|Highly suitable|
|Common secure port|465 / 587|995|993|

**Remember:**

- SMTP = Send
    
- POP3 = Download
    
- IMAP = Synchronize and access
    

## **3.7 MIME – Multipurpose Internet Mail Extensions**

MIME is an extension to the basic Internet email format that allows email messages to carry different types of content.

It supports:

- Images.
    
- Audio.
    
- Video.
    
- Documents.
    
- Non-ASCII text.
    
- File attachments.
    

### **Example**

```
Email Message
     |
     ├── Text
     ├── Image
     ├── PDF File
     └── Audio Attachment
```

**Exam definition:**

> MIME is an email extension that enables the transmission of multimedia content and attachments through electronic mail.

## **3.8 Advantages of E-mail**

1. Fast communication.
    
2. Low cost.
    
3. Supports file attachments.
    
4. Can reach users worldwide.
    
5. Messages can be stored for future reference.
    

## **3.9 Disadvantages of E-mail**

1. Spam and unwanted messages.
    
2. Phishing and email fraud.
    
3. Malware may be delivered through attachments.
    
4. Requires Internet/network access.
    
5. Privacy risks if messages are not properly protected.
    

# **4. VIRTUAL TERMINALS**

## **4.1 Definition**

A **Virtual Terminal is a software-based terminal that allows a user to access and interact with a remote computer through a network as if using a local terminal.**

It enables remote login and command execution.

### **Example**

Suppose a user is sitting at Computer A and wants to operate Computer B remotely.

```
      USER COMPUTER A
      +-------------+
      |   Terminal  |
      +-------------+
             |
             | Network
             |
      +-------------+
      | Remote      |
      | Computer B  |
      +-------------+
```

The user can enter commands on Computer A, and they are executed on Computer B.

## **4.2 Network Virtual Terminal (NVT)**

NVT is a standard representation used by Telnet to allow different types of computer terminals to communicate.

Different computers may use different character formats, keyboard controls and display formats.

NVT provides a common representation so that they can communicate.

### **Working**

```
      Client System
            |
            v
      Local Terminal
            |
            v
      NVT Conversion
            |
            v
         NETWORK
            |
            v
      NVT Conversion
            |
            v
      Remote System
```

## **4.3 TELNET**

**TELNET is an application-layer protocol that allows users to log in to and control a remote computer through a virtual terminal.**

### **Features**

- Provides remote login.
    
- Supports command execution on a remote machine.
    
- Uses TCP.
    
- Traditional Telnet uses port **23**.
    
- Uses the Network Virtual Terminal concept.
    

### **Working**

1. The user starts a Telnet client.
    
2. The client establishes a TCP connection with the remote computer.
    
3. The client and server negotiate terminal options.
    
4. User commands are transmitted through the connection.
    
5. The remote computer executes the commands.
    
6. The output is returned to the user's terminal.
    

### **Limitations of Telnet**

- Sends data in plaintext.
    
- Passwords can be intercepted.
    
- Not secure for use on untrusted networks.
    

**SSH (Secure Shell)** is generally used as a secure replacement for Telnet. It encrypts communication and commonly uses TCP port 22.

## **4.4 Telnet vs SSH**

|Telnet|SSH|
|---|---|
|Remote login protocol|Secure remote login protocol|
|Generally unencrypted|Encrypted communication|
|TCP port 23|TCP port 22|
|Less secure|More secure|
|Older protocol|Widely used today|

# **5. OTHER APPLICATION-LAYER APPLICATIONS**

Apart from file transfer, email and virtual terminals, the Application Layer provides many other services.

## **5.1 HTTP – Hypertext Transfer Protocol**

HTTP is an application-layer protocol used for communication between web browsers and web servers.

### **Working**

```
       WEB CLIENT
        (Browser)
            |
            | HTTP Request
            v
        WEB SERVER
            |
            | HTTP Response
            v
       WEB CLIENT
```

**Functions:**

- Transfers web pages.
    
- Transfers images and other web resources.
    
- Supports communication between browsers and servers.
    

Common ports:

- HTTP → 80
    
- HTTPS → 443
    

**HTTPS** uses HTTP over a secure TLS connection.

## **5.2 DNS – Domain Name System**

DNS translates human-readable domain names into IP addresses.

Example:

```
www.google.com
       |
       v
      DNS
       |
       v
IP Address
```

**Functions:**

- Resolves domain names.
    
- Helps users access websites without remembering IP addresses.
    
- Uses a distributed, hierarchical naming system.
    

Common ports:

- UDP 53 for many ordinary DNS queries.
    
- TCP 53 for other DNS operations, including zone transfers and some responses.
    

## **5.3 DHCP – Dynamic Host Configuration Protocol**

DHCP automatically assigns network configuration information to devices.

It can provide:

- IP address.
    
- Subnet mask/prefix information.
    
- Default gateway.
    
- DNS server address.
    

### **DHCP Working – DORA Process**

```
       CLIENT              DHCP SERVER
          |                     |
          |---- Discover ------>|
          |                     |
          |<---- Offer ---------|
          |                     |
          |---- Request ------->|
          |                     |
          |<---- ACK -----------|
          |                     |
          v                     v
      IP Configuration
```

DORA stands for:

1. Discover
    
2. Offer
    
3. Request
    
4. Acknowledgement
    

## **5.4 SNMP – Simple Network Management Protocol**

SNMP is used to monitor and manage network devices such as routers, switches and servers.

### **Functions**

- Monitors network performance.
    
- Collects device information.
    
- Detects network problems.
    
- Helps administrators manage network devices.
    

### **SNMP Architecture**

```
     Network Manager
            |
            | SNMP
            |
      Managed Device
            |
         SNMP Agent
            |
            v
           MIB
```

**Important terms:**

- Manager: Controls and monitors network devices.
    
- Agent: Software running on a managed device.
    
- MIB: Management Information Base, which organizes managed information.
    

## **5.5 Other Examples**

|Application|Purpose|
|---|---|
|FTP|File transfer|
|HTTP/HTTPS|Web communication|
|DNS|Domain-name resolution|
|DHCP|Automatic IP configuration|
|SMTP|Sending emails|
|POP3/IMAP|Receiving and accessing emails|
|SSH|Secure remote access|
|SNMP|Network management|

# **6. EXAMPLE NETWORKS – INTERNET AND PUBLIC NETWORKS**

## **6.1 INTERNET**

### **Definition**

The **Internet is a worldwide system of interconnected computer networks that communicate using the TCP/IP protocol suite.**

It allows users around the world to exchange information and access online services.

### **Diagram**

```
       NETWORK A
       /       \
      PC       PC
       \       /
        ROUTER
           |
           |
      +---------+
      | INTERNET|
      +---------+
           |
        ROUTER
       /      \
      /        \
  SERVER A   NETWORK B
                 |
              Computers
```

### **Main Characteristics of Internet**

1. **Global Connectivity:** Connects networks across the world.
    
2. **Decentralized Structure:** No single organization owns or controls the entire Internet.
    
3. **TCP/IP Based:** Uses the TCP/IP protocol suite.
    
4. **Resource Sharing:** Supports sharing of information and services.
    
5. **Distributed Architecture:** Consists of many interconnected networks.
    

### **Services Provided by Internet**

- World Wide Web (WWW).
    
- Electronic mail.
    
- File transfer.
    
- Online communication.
    
- Video conferencing.
    
- Cloud services.
    
- Online education.
    
- E-commerce.
    

## **6.2 WORLD WIDE WEB (WWW)**

The **World Wide Web is a collection of interlinked web pages and resources accessible over the Internet using web browsers and protocols such as HTTP and HTTPS.**

### **Working**

1. User enters a website address.
    
2. DNS resolves the domain name.
    
3. Browser establishes communication with the web server.
    
4. Browser sends an HTTP/HTTPS request.
    
5. Server returns the requested resource.
    
6. Browser displays the web page.
    

### **Internet vs WWW**

|Internet|World Wide Web|
|---|---|
|Global network of networks|Service that operates over the Internet|
|Provides the infrastructure|Provides access to interlinked web resources|
|Uses TCP/IP protocols|Mainly uses HTTP/HTTPS|
|Supports email, file transfer, web and other services|Primarily provides web pages and web applications|

**Important:** The Internet and WWW are not the same thing. The WWW is one service available through the Internet.

# **7. PUBLIC NETWORKS**

## **7.1 Definition**

A **Public Network is a communication network made available for use by the general public or authorized subscribers through a service provider.**

It enables individuals and organizations to communicate and exchange information over shared network infrastructure.

### **Examples**

1. Internet.
    
2. Public Switched Telephone Network (PSTN).
    
3. Public cellular/mobile networks.
    
4. Public data communication networks.
    

## **7.2 Types of Public Networks**

### **A. PSTN – Public Switched Telephone Network**

PSTN is the traditional worldwide telephone network used for voice communication.

**Characteristics:**

- Uses telephone switching systems.
    
- Connects telephone subscribers.
    
- Traditionally uses circuit switching.
    
- Supports voice communication.
    

### **B. Public Cellular Network**

A mobile communication network that provides wireless voice and data services to subscribers.

Examples:

- 4G LTE.
    
- 5G networks.
    

**Characteristics:**

- Uses cellular towers/base stations.
    
- Provides mobile connectivity.
    
- Supports voice and Internet services.
    

### **C. Public Data Network**

A communication network operated by a service provider that provides data communication services to customers.

It may use technologies such as leased lines or provider-managed packet networks.

## **7.3 Public Network vs Private Network**

|Public Network|Private Network|
|---|---|
|Made available to the public or subscribers|Restricted to authorized users|
|Usually operated by service providers|Usually controlled by an organization or individual|
|Shared infrastructure is common|Access is limited|
|Examples: Internet, PSTN, cellular network|Office LAN, college internal network|

## **7.4 Advantages of Public Networks**

1. Wide geographical coverage.
    
2. Connects users from different locations.
    
3. Reduces the need to build a complete communication infrastructure independently.
    
4. Supports communication and resource sharing.
    

## **7.5 Disadvantages of Public Networks**

1. Security and privacy risks.
    
2. Dependence on network service providers.
    
3. Performance can vary with network traffic.
    
4. Less direct control over the underlying infrastructure.
    

# **8. IMPORTANT COMPARISONS FOR EXAM**

### **A. FTP vs HTTP**

|FTP|HTTP|
|---|---|
|Used mainly for file transfer|Used for web communication|
|Has separate control and data connections|Uses request-response communication|
|Traditionally uses TCP port 21 for control|Uses TCP port 80 for HTTP|
|Supports file upload/download|Transfers web resources|

### **B. SMTP vs POP3 vs IMAP**

|SMTP|POP3|IMAP|
|---|---|---|
|Sends email|Downloads email|Accesses and synchronizes email|
|Message transfer|Message retrieval|Server-based message management|

### **C. Internet vs WWW**

|Internet|WWW|
|---|---|
|Global network infrastructure|Web service on Internet|
|Uses TCP/IP|Uses HTTP/HTTPS|
|Supports many services|Provides web pages and applications|

### **D. Telnet vs SSH**

|Telnet|SSH|
|---|---|
|Plaintext communication|Encrypted communication|
|Port 23|Port 22|
|Less secure|More secure|
|Remote login|Secure remote login|

# **9. IMPORTANT PORT NUMBERS FOR EXAM**

|Protocol|Port Number|Purpose|
|---|---|---|
|FTP|21 (control)|File transfer|
|SSH|22|Secure remote login|
|Telnet|23|Remote login|
|SMTP|25|Email transfer|
|DNS|53|Domain-name resolution|
|DHCP Server|67|IP configuration|
|DHCP Client|68|IP configuration|
|HTTP|80|Web communication|
|POP3|110|Email retrieval|
|IMAP|143|Email access|
|HTTPS|443|Secure web communication|
|SMTP Submission|587|Email submission|

Port numbers are standard defaults; secure and alternative configurations may use additional ports.

# **10. IMPORTANT DEFINITIONS – QUICK REVISION**

|Term|Definition|
|---|---|
|Application Layer|Topmost OSI layer providing network services to applications.|
|FTAM|OSI protocol for file transfer, access and management.|
|FTP|Protocol used to transfer files between computers.|
|E-mail|Electronic service for sending and receiving messages.|
|SMTP|Protocol used to send and transfer emails.|
|POP3|Protocol used to download emails from a server.|
|IMAP|Protocol used to access and synchronize emails on a server.|
|MIME|Extension supporting attachments and multimedia email content.|
|Virtual Terminal|Software-based terminal for remote computer access.|
|Telnet|Protocol for remote login and terminal access.|
|NVT|Network Virtual Terminal representation used by Telnet.|
|HTTP|Protocol used for web communication.|
|DNS|Converts domain names into IP addresses.|
|DHCP|Automatically provides IP configuration to devices.|
|SNMP|Protocol used for network monitoring and management.|
|Internet|Global network of interconnected networks.|
|WWW|Collection of interlinked web resources accessible over the Internet.|
|Public Network|Network infrastructure available to the public or subscribers.|
|PSTN|Public Switched Telephone Network.|

# **11. IMPORTANT QUESTIONS FOR UNIVERSITY EXAM**

Prepare these questions first. They cover the complete syllabus.

|Priority|Question|What to Prepare|
|---|---|---|
|1|Explain Application Layer and its functions.|Definition and functions|
|2|Explain File Transfer, Access and Management.|FTAM and FTP diagrams|
|3|Explain FTP and its working.|Control and data connections|
|4|Explain Electronic Mail architecture.|Components and working|
|5|Explain SMTP, POP3 and IMAP.|Functions and comparison|
|6|Explain Virtual Terminal and Telnet.|NVT and working|
|7|Explain RPC/other application services only if included in related syllabus.|Relevant protocol concepts|
|8|Explain HTTP, DNS, DHCP and SNMP.|Definitions and functions|
|9|Explain the Internet and its characteristics.|Diagram and services|
|10|Differentiate Internet and WWW.|Comparison table|
|11|Explain Public Networks with examples.|PSTN, cellular and public data networks|
|12|Differentiate Public and Private Networks.|Comparison table|

# **12. LAST-MINUTE REVISION SHEET**

**1. APPLICATION LAYER – Layer 7**

Provides network services to applications.

Examples: HTTP, FTP, SMTP, DNS, DHCP, SNMP.

**2. FILE TRANSFER**

- FTAM → File Transfer, Access and Management (OSI).
    
- FTP → File Transfer Protocol (TCP/IP).
    
- FTP port 21 → Control connection.
    
- FTP data connection → Separate connection.
    

**3. E-MAIL**

- SMTP → Sending.
    
- POP3 → Downloading.
    
- IMAP → Synchronization and access.
    
- MIME → Attachments and multimedia.
    

**4. VIRTUAL TERMINAL**

- Remote computer access.
    
- NVT → Common terminal representation.
    
- Telnet → Port 23.
    
- SSH → Port 22, encrypted alternative.
    

**5. OTHER APPLICATIONS**

- HTTP → Web communication.
    
- HTTPS → Secure web communication.
    
- DNS → Domain to IP.
    
- DHCP → Automatic IP configuration.
    
- SNMP → Network management.
    

**6. INTERNET**

- Global network of networks.
    
- Based on TCP/IP.
    
- WWW is a service of the Internet, not the Internet itself.
    

**7. PUBLIC NETWORKS**

- PSTN → Telephone network.
    
- Cellular → Mobile communication.
    
- Public Data Network → Data communication services.
    
- Public Network → Available to public/subscribers.
    

## **Final preparation strategy**

Since your examination is today, study in this order:

1. **Electronic Mail** – Learn architecture, working and SMTP/POP3/IMAP differences.
    
2. **FTP and FTAM** – Understand file transfer and the two FTP connections.
    
3. **Virtual Terminal** – Learn NVT, Telnet and SSH.
    
4. **Internet and Public Networks** – Prepare definitions, diagrams and comparisons.
    
5. **Other Applications** – Memorize HTTP, DNS, DHCP and SNMP.
    

**Most useful diagrams to practise:** FTP architecture, E-mail architecture, Virtual Terminal, DHCP DORA process and Internet architecture.

These notes cover the complete listed Unit 5 syllabus without going unnecessarily deep into implementation details.