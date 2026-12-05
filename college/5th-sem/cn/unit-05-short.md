---
title: "Unit 05 – Application Layer"
subject: "Computer Networks"
unit: "05"
syllabus_hours: 7
tags:
  - computer-networks
  - unit-05
  - application-layer
  - exam-notes
  - obsidian
status: exam-revision
---

# Unit 05 – Application Layer

> [!info] Exam focus
> **Syllabus:** Application Layer; File Transfer, Access and Management; Electronic Mail; Virtual Terminals; Other Applications; Example Networks – Internet and Public Networks.
>
> These notes are organised for university answers: definition, working, diagram, key functions, comparison and revision. Priorities are a preparation guide, not a prediction of guaranteed questions.

## 1. Examination priorities

### Priority 1 – Very Important

| Topic | Prepare thoroughly |
|---|---|
| Electronic mail | Architecture, working, SMTP, POP3, IMAP, MIME |
| File transfer | FTAM meaning/services; FTP architecture, connections and working |
| Virtual terminals | Virtual terminal concept, NVT, Telnet working and limitations |
| Internet | Definition, architecture, characteristics and services |

### Priority 2 – Important

| Topic | Prepare |
|---|---|
| Other application protocols | HTTP/HTTPS, DNS, DHCP and SNMP |
| Public networks | Meaning, examples such as PSTN, cellular and public data networks |
| Public vs private networks | Differences and examples |
| FTP modes | Active vs passive mode |

### Priority 3 – Additional / Short-answer preparation

- MIME and email attachments.
- Telnet vs SSH.
- Internet vs World Wide Web (WWW).
- Intranet and extranet.
- Common application-layer port numbers.
- FTP vs FTAM.

### Diagrams to practise

1. FTP client–server architecture showing separate control and data connections.
2. Email architecture showing sender, SMTP, receiver mail server, mailbox and POP3/IMAP.
3. Virtual terminal / Telnet architecture with NVT conversion.
4. HTTP request–response model.
5. DNS name-resolution flow.
6. DHCP DORA process.
7. Internet as a network of interconnected networks.

### Important comparisons

- FTAM vs FTP.
- SMTP vs POP3 vs IMAP.
- Telnet vs SSH.
- Internet vs WWW.
- Public network vs private network.
- HTTP vs HTTPS.

### Formulas and numericals

This unit is mainly conceptual; the listed syllabus does not contain a major calculation-based numerical topic. Practise protocol identification, port-number questions and tracing the sequence of messages in FTP, email and DHCP instead.

---

# 2. Application Layer

## 2.1 Definition

The **Application Layer is Layer 7, the topmost layer of the OSI model.** It provides network services and protocols through which user applications communicate over a network.

It supports services such as file transfer, electronic mail, remote login, web access, name resolution and network management.

### Position in the OSI model

```text
+----------------------------+
| 7. Application Layer       |  <- Current unit
+----------------------------+
| 6. Presentation Layer      |
+----------------------------+
| 5. Session Layer           |
+----------------------------+
| 4. Transport Layer         |
+----------------------------+
| 3. Network Layer           |
+----------------------------+
| 2. Data Link Layer         |
+----------------------------+
| 1. Physical Layer          |
+----------------------------+
```

## 2.2 Main functions

1. **File transfer:** Transfers files between computers.
2. **Email:** Sends, transfers and accesses electronic messages.
3. **Remote access:** Allows a user to log in to and operate a remote computer.
4. **Web access:** Retrieves web pages and other web resources.
5. **Name service:** Resolves domain names into IP addresses through DNS.
6. **Network management:** Monitors and manages network devices through protocols such as SNMP.

> [!important] Remember
> The Application Layer is not the user application itself. It provides the protocols and services used by applications. For example, a web browser uses HTTP or HTTPS to communicate with a web server.

---

# 3. File Transfer, Access and Management (FTAM)

## 3.1 Definition

**File Transfer, Access and Management (FTAM) is an OSI application-layer protocol/service that provides facilities to transfer files between systems and to access and manage files on remote systems.**

FTAM is the OSI file-service standard. It should not be confused with FTP, which is an Internet application protocol in the TCP/IP protocol suite.

## 3.2 Main functions of FTAM

1. **File transfer:** Transfers a file between two computer systems.
2. **File access:** Allows a user or application to access a remote file and perform supported operations on its contents.
3. **File management:** Supports operations such as creating, deleting, renaming, opening and closing files, and managing file attributes.
4. **File selection:** Identifies the file on which an operation is to be performed.

## 3.3 Basic FTAM model

FTAM involves two communicating systems:

- **Initiator:** The system that requests a file operation.
- **Responder:** The system that provides the requested file service.
- **Virtual filestore:** A standardised logical view of files and file operations presented by the remote system.

```text
+--------------------+           +--------------------+
| Initiator system   |           | Responder system   |
|                    |           |                    |
| User / Application |           | File system        |
|        |           |           |        |           |
|   FTAM entity      |<--------->|   FTAM entity      |
+--------------------+  Network  +--------------------+
        Request                       File service
```

## 3.4 Typical file operations

- Create and delete a file.
- Open and close a file.
- Read and write file contents.
- Select a file.
- Read or modify file attributes, subject to permissions.

## 3.5 FTP – File Transfer Protocol

**FTP is an application-layer protocol used to transfer files between a client and a server over a TCP/IP network.** It supports operations such as uploading, downloading and listing files.

### FTP architecture

FTP uses two separate TCP connections:

1. **Control connection:** Carries commands and server replies. The server normally listens on TCP port **21**.
2. **Data connection:** Carries file contents and directory listings. Its port and connection direction depend on the FTP mode.

```text
       FTP CLIENT                         FTP SERVER
+----------------------+            +----------------------+
| User / FTP program   |            | FTP server process   |
|        |             |            |         |            |
| Control process      |<---------->| Control process      |
+----------------------+  TCP 21    +----------------------+
          |                                      |
          |                                      |
          +========== Data connection ===========+
                  File / directory data
```

### Working of FTP

1. The client establishes a TCP control connection to the FTP server (normally port 21).
2. The user may authenticate with a username and password, unless the server allows another access method.
3. The client sends FTP commands; the server returns replies.
4. A separate data connection is established when a file or directory listing must be transferred.
5. The file is uploaded or downloaded.
6. The data connection is closed after the transfer; the control connection can remain open for further commands.

### FTP modes

**Active mode:** The client provides a data endpoint, and the server initiates the data connection from its data port (traditionally TCP port 20) to the client.

**Passive mode:** The server advertises a data port, and the client initiates the data connection to that server port. Passive mode is commonly easier to use through client-side firewalls and NAT.

> [!warning] Security point
> Traditional FTP does not encrypt usernames, passwords or file contents. Use a secure alternative on untrusted networks. **FTPS** is FTP protected with TLS; **SFTP** is the SSH File Transfer Protocol and is not simply FTP with encryption.

### Advantages of FTP

- Transfers files between different systems.
- Supports upload and download operations.
- Supports directory listing and file-management commands.
- Uses separate control and data connections.

### Limitations of FTP

- Traditional FTP sends credentials and data without encryption.
- Active-mode connections can be difficult through firewalls or NAT.
- Separate data connections add connection-management complexity.

## 3.6 FTAM vs FTP

| FTAM | FTP |
|---|---|
| OSI application-layer file-service standard | Internet application-layer file-transfer protocol |
| Covers file transfer, access and management | Primarily used for transferring files and related directory operations |
| Belongs to the OSI protocol family | Belongs to the TCP/IP protocol suite |
| Uses the FTAM model and services | Uses separate control and data connections |
| Mainly important as an OSI standard in networking syllabi | Widely known as a traditional file-transfer protocol |

---

# 4. Electronic Mail (E-mail)

## 4.1 Definition

**Electronic mail is an application-layer service that allows users to send, receive and store digital messages over a computer network.** Messages may contain text and, with MIME, attachments such as images and documents.

## 4.2 Main components

1. **User Agent (UA):** Software used to compose, send, receive and read email. Examples include Gmail and Outlook clients.
2. **Mail server:** Accepts, transfers and stores messages for users.
3. **Mail Transfer Agent (MTA):** Transfers email between mail servers using SMTP.
4. **Mailbox:** Stores messages for a recipient.
5. **Mail access protocol:** Allows a user agent to access stored messages, commonly using POP3 or IMAP.

## 4.3 E-mail architecture

```text
       SENDER                                      RECEIVER
+------------------+                         +------------------+
| User Agent       |                         | User Agent       |
+--------+---------+                         +--------+---------+
         | SMTP submission                            ^
         v                                            | POP3 / IMAP
+------------------+      SMTP transfer      +--------+---------+
| Sender mail      |------------------------->| Receiver mail    |
| server (MTA)     |                          | server / mailbox |
+------------------+                          +------------------+
```

## 4.4 Working of E-mail

1. The sender composes a message using a user agent.
2. The message is submitted to the sender's mail server.
3. SMTP transfers the message to the recipient's mail server. DNS mail-routing information (MX records) helps identify the destination mail server.
4. The receiver's mail server stores the message in the recipient's mailbox.
5. The receiver accesses the message using POP3 or IMAP, or through a webmail service.
6. The receiver reads the message using a user agent.

## 4.5 Important e-mail protocols

### A. SMTP – Simple Mail Transfer Protocol

**SMTP is an application-layer protocol used to submit and transfer outgoing email messages between clients and mail servers or between mail servers.**

Functions:
- Sends email from a client to a mail server.
- Transfers email between mail servers.
- Uses TCP.

Common ports:
- TCP **25** – server-to-server mail transfer (SMTP relay).
- TCP **587** – message submission, commonly with STARTTLS.
- TCP **465** – message submission using implicit TLS.

### B. POP3 – Post Office Protocol Version 3

**POP3 is an application-layer protocol used by an email client to retrieve messages from a mail server, commonly by downloading them to the client.**

Characteristics:
- Simple message retrieval.
- Supports offline reading after download.
- Depending on client settings, downloaded messages may be deleted from the server or retained.

Common ports:
- TCP **110** – POP3.
- TCP **995** – POP3 over TLS.

### C. IMAP – Internet Message Access Protocol

**IMAP is an application-layer protocol that allows a client to access and manage messages and mailboxes stored on a mail server.**

Characteristics:
- Messages and folders are primarily managed on the server.
- Synchronises message status and folders across devices.
- Supports searching and selective fetching of messages.
- Can resynchronise an offline client with the server.

Common ports:
- TCP **143** – IMAP.
- TCP **993** – IMAP over TLS.

## 4.6 SMTP vs POP3 vs IMAP

| Feature | SMTP | POP3 | IMAP |
|---|---|---|---|
| Main purpose | Send/transfer email | Retrieve/download email | Access and manage server-stored email |
| Typical direction | Sender to mail server / mail server to mail server | Mail server to client | Client accesses mail server |
| Server storage | Transfers message onward | Often downloads for local storage | Keeps mailbox synchronised on server |
| Multiple-device use | Not its main purpose | Less convenient for synchronisation | Well suited to multiple devices |
| Common port | 25 / 587 / 465 | 110 / 995 | 143 / 993 |

> [!important] Easy memory
> **SMTP = Send. POP3 = Download. IMAP = Access and synchronise.** SMTP does not retrieve incoming mail; POP3 and IMAP are retrieval/access protocols.

## 4.7 MIME – Multipurpose Internet Mail Extensions

**MIME is an extension to the Internet email format that allows email messages to contain non-ASCII text and different content types, including file attachments.**

MIME supports:
- Images, audio and video.
- Documents and other attachments.
- Different character sets.
- Multipart messages containing text and attachments.

MIME uses headers such as `Content-Type` and `Content-Transfer-Encoding`. Base64 is commonly used to represent binary data as text-safe characters for email transport.

> [!note] Do not confuse
> MIME is a message-format extension. It does not itself encrypt email or guarantee secure delivery.

## 4.8 Advantages and limitations of E-mail

**Advantages**
- Fast and low-cost communication.
- Supports attachments.
- Can reach users worldwide.
- Messages can be stored and searched.

**Limitations**
- Spam and phishing.
- Malware may arrive through attachments or links.
- Privacy risks if messages are not adequately protected.
- Requires network access to send or synchronise messages.

---

# 5. Virtual Terminals

## 5.1 Definition

**A virtual terminal is a software-based terminal service that allows a user on one computer to interact with a remote computer through a network as if using a local terminal.**

It enables remote login and command execution.

## 5.2 Network Virtual Terminal (NVT)

NVT is a standard terminal representation used by Telnet. Different computers may use different character codes, keyboard controls and display conventions. NVT provides a common representation so that the systems can communicate.

### Virtual terminal architecture

```text
+--------------------+                 +--------------------+
| Local computer     |                 | Remote computer    |
|                    |                 |                    |
| User terminal      |                 | Remote application |
|        |           |                 |        ^           |
| NVT conversion     |<--- Network --->| NVT conversion     |
+--------------------+                 +--------------------+
```

## 5.3 TELNET

**Telnet is an application-layer protocol that provides remote terminal access by allowing a user to log in to and execute commands on a remote computer.**

Characteristics:
- Supports remote login and terminal interaction.
- Uses TCP.
- Uses the Network Virtual Terminal concept.
- Traditional Telnet uses TCP port **23**.
- Negotiates terminal options between client and server.

### Working of Telnet

1. The user starts a Telnet client and specifies the remote host.
2. The client establishes a TCP connection to the remote Telnet server (normally port 23).
3. Client and server negotiate supported terminal options.
4. The user's keystrokes/commands are transmitted to the remote system.
5. The remote system processes commands and returns output.
6. The output is displayed in the user's terminal.

### Limitation and secure alternative

Traditional Telnet sends data, including login credentials, without encryption. It is therefore unsafe on untrusted networks.

**SSH (Secure Shell)** is the usual secure alternative for remote login. SSH encrypts the communication and commonly uses TCP port **22**.

## 5.4 Telnet vs SSH

| Telnet | SSH |
|---|---|
| Remote terminal access | Secure remote terminal access |
| Traditional traffic is plaintext | Communication is encrypted |
| TCP port 23 | TCP port 22 |
| Unsafe on untrusted networks | Suitable for secure remote administration when configured correctly |

---

# 6. Other Application-Layer Applications

The Application Layer includes many protocols beyond file transfer, email and virtual terminals. The following are the most useful examples for this syllabus.

## 6.1 HTTP – Hypertext Transfer Protocol

**HTTP is an application-layer protocol used to transfer web resources between a client (usually a browser) and a web server.** It follows a request–response model.

### Working

1. The client identifies the server, usually after DNS resolution.
2. The client establishes the required transport/security connection.
3. The browser sends an HTTP request, such as `GET` or `POST`.
4. The server returns a response containing a status code, headers and, where applicable, a message body.
5. The browser processes and displays the resource.

```text
+-------------+       HTTP Request       +-------------+
| Web browser |------------------------->| Web server  |
|   Client    |<-------------------------|             |
+-------------+       HTTP Response      +-------------+
```

Important methods:
- `GET` – retrieve a resource.
- `POST` – submit data for processing or resource creation.
- `PUT` – create or replace a resource at a specified URI.
- `DELETE` – request deletion of a resource.

Common ports:
- HTTP: TCP **80** (traditional default).
- HTTPS: TCP **443** (HTTP over TLS; HTTP/3 uses QUIC over UDP).

## 6.2 HTTPS – HTTP Secure

HTTPS is HTTP protected by TLS. It provides encryption, integrity protection and server authentication when certificates are correctly validated.

## 6.3 DNS – Domain Name System

**DNS is a distributed, hierarchical naming system that translates domain names into IP addresses and provides other domain-related records.**

Example:

```text
www.example.com
       |
       v
      DNS
       |
       v
  IP address returned
       |
       v
Browser connects to server
```

### Basic DNS resolution

1. The client checks its local/cache information.
2. If needed, it sends a query to a DNS resolver.
3. The resolver obtains the answer from cached data or by querying the DNS hierarchy.
4. The resolver returns the answer to the client.
5. The client uses the IP address to contact the server.

Important records:
- **A:** Name to IPv4 address.
- **AAAA:** Name to IPv6 address.
- **MX:** Mail server for a domain.
- **CNAME:** Alias for another domain name.

DNS commonly uses UDP port **53** for ordinary queries and TCP port **53** for operations such as zone transfers and cases requiring TCP.

## 6.4 DHCP – Dynamic Host Configuration Protocol

**DHCP automatically provides IP configuration to devices when they join a network.** It can supply an IP address, subnet mask/prefix, default gateway and DNS-server information.

### DHCP DORA process

```text
       CLIENT                         DHCP SERVER
          |                                |
          |-------- DISCOVER ------------->|
          |<--------- OFFER ---------------|
          |-------- REQUEST -------------->|
          |<---------- ACK ----------------|
          |                                |
          v                                v
             Client receives configuration
```

DORA means:
1. **Discover:** Client searches for DHCP servers.
2. **Offer:** Server offers an IP configuration.
3. **Request:** Client requests the offered configuration.
4. **Acknowledgement (ACK):** Server confirms the lease.

DHCP for IPv4 uses UDP port **67** on the server and UDP port **68** on the client.

## 6.5 SNMP – Simple Network Management Protocol

**SNMP is an application-layer protocol used to monitor and manage network devices such as routers, switches, servers and printers.**

Main components:
- **Manager:** Monitoring/management system.
- **Agent:** Software on the managed device that provides management information.
- **MIB (Management Information Base):** Organised collection/definition of managed objects.

```text
+------------------+
| Network Manager  |
+--------+---------+
         | SNMP requests / responses
         v
+------------------+
| Managed device   |
| SNMP agent       |
| MIB information  |
+------------------+
```

Common UDP ports:
- **161:** Queries and responses.
- **162:** Notifications/traps (and informs are received by a manager).

## 6.6 Quick table of other applications

| Protocol | Main purpose | Common default port |
|---|---|---:|
| HTTP | Web communication | TCP 80 |
| HTTPS | Secure web communication | TCP 443 |
| DNS | Domain-name resolution | UDP/TCP 53 |
| DHCP | Automatic IPv4 configuration | UDP 67/68 |
| SNMP | Network monitoring/management | UDP 161/162 |
| SSH | Secure remote login | TCP 22 |
| Telnet | Traditional remote login | TCP 23 |

---

# 7. Example Networks – Internet and Public Networks

## 7.1 Internet

**The Internet is a global system of interconnected networks that communicate using the Internet Protocol suite (TCP/IP).** It connects private, public, academic, business and government networks around the world.

### Simplified Internet architecture

```text
     HOME / OFFICE LAN                 UNIVERSITY NETWORK
   +-------------------+              +-------------------+
   | PCs / phones      |              | PCs / servers     |
   +---------+---------+              +---------+---------+
             |                                  |
          Router                             Router
             |                                  |
             +---------------+------------------+
                             |
                       ISP / Internet
                             |
                 +-----------+-----------+
                 |                       |
             Web server              Mail server
```

### Characteristics of the Internet

1. **Global connectivity:** Connects networks across countries and continents.
2. **Network of networks:** Consists of many interconnected networks operated by different organisations.
3. **TCP/IP based:** Uses common Internet protocols for communication.
4. **Decentralised operation:** No single organisation owns or controls the entire Internet.
5. **Resource sharing:** Supports access to remote information, services and computing resources.
6. **Scalability:** Can expand by interconnecting additional networks.

### Services provided by the Internet

- World Wide Web (WWW).
- Electronic mail.
- File transfer.
- Remote access.
- Voice and video communication.
- Cloud services and online applications.
- Online education and e-commerce.

## 7.2 World Wide Web (WWW)

**The World Wide Web is a system of interlinked web pages and resources that users access over the Internet using web browsers and protocols such as HTTP and HTTPS.**

### Internet vs WWW

| Internet | World Wide Web |
|---|---|
| Global network infrastructure | One service that operates over the Internet |
| Connects networks and devices | Provides interlinked web resources |
| Supports many services, including email and file transfer | Primarily provides websites and web applications |
| Uses the TCP/IP protocol suite | Mainly uses HTTP/HTTPS for web transfer |

> [!important] Remember
> The Internet and WWW are not the same. The WWW is one of the services available through the Internet.

## 7.3 Public Networks

**A public network is a communication network made available to the general public or to subscribers through a service provider.** It provides shared communication infrastructure for voice or data services.

### Examples / types of public networks

**1. PSTN – Public Switched Telephone Network**
- Traditional public telephone network.
- Connects telephone subscribers through switching systems.
- Historically based mainly on circuit switching for voice calls.

**2. Public cellular/mobile networks**
- Operated by mobile network providers.
- Use cellular base stations to provide voice and data connectivity.
- Examples include 4G LTE and 5G networks.

**3. Public data networks**
- Provider-operated networks that offer data communication services to customers or organisations.
- May use technologies such as leased lines or provider-managed packet networks.

**4. Internet access networks**
- Internet service providers connect customers to the wider Internet using broadband, fibre, mobile or other access technologies.

### Characteristics of public networks

- Infrastructure is generally operated by a telecommunications or network service provider.
- Services are available to the public or subscribed customers.
- Multiple customers may share provider infrastructure.
- Coverage may extend across cities, countries or internationally.
- Users generally have less control over the underlying infrastructure than on a private network.

## 7.4 Public Network vs Private Network

| Public Network | Private Network |
|---|---|
| Available to the public or subscribers | Access restricted to authorised users |
| Commonly operated by a service provider | Commonly controlled by an organisation or individual |
| Provider infrastructure may be shared | Resources are managed for a defined group |
| Examples: Internet access, PSTN, cellular network | Office LAN, college internal network |
| Less direct control over provider infrastructure | Greater control over access and internal policies |

## 7.5 Intranet and Extranet (related terms)

- **Intranet:** A private network that uses Internet technologies to provide information and services to members of an organisation.
- **Extranet:** A controlled extension of an organisation's intranet that provides selected access to external parties such as suppliers or business partners.

These are private-access environments; they are not the same as the public Internet.

---

# 8. Important comparison tables

## 8.1 FTAM vs FTP

| FTAM | FTP |
|---|---|
| OSI file-service standard | TCP/IP file-transfer protocol |
| Transfer, access and management | Mainly file transfer and related commands |
| OSI protocol family | Internet protocol suite |
| FTAM model/services | Separate control and data connections |

## 8.2 SMTP vs POP3 vs IMAP

| SMTP | POP3 | IMAP |
|---|---|---|
| Sends/transfers email | Downloads email | Accesses and synchronises server mailboxes |
| Outgoing mail transfer | Incoming mail retrieval | Incoming mail access/management |
| TCP 25, 587 or 465 depending on use | TCP 110 / 995 | TCP 143 / 993 |

## 8.3 Telnet vs SSH

| Telnet | SSH |
|---|---|
| Traditional remote terminal protocol | Secure remote login protocol |
| Plaintext by default | Encrypted communication |
| TCP 23 | TCP 22 |
| Not safe on untrusted networks | Preferred for secure administration |

## 8.4 Internet vs WWW

| Internet | WWW |
|---|---|
| Network of interconnected networks | Web service operating over the Internet |
| Provides underlying connectivity | Provides linked pages and resources |
| Carries email, web, file transfer and more | Mainly uses HTTP/HTTPS |

---

# 9. Important exam questions

These are revision questions based on the syllabus coverage and answer potential. They are not guaranteed examination questions.

## 9.1 Long-answer questions (5–10 marks)

### Priority 1

1. Define the Application Layer and explain its main functions.
2. Explain File Transfer, Access and Management (FTAM). Describe its functions and basic model.
3. Explain FTP architecture and working with a labelled diagram. Describe control and data connections.
4. Explain the architecture and working of an electronic mail system with a diagram.
5. Explain SMTP, POP3 and IMAP. Differentiate between them.
6. Explain virtual terminals, Network Virtual Terminal (NVT) and Telnet with a diagram.
7. Explain the Internet, its characteristics and major services.

### Priority 2

8. Explain MIME and its role in electronic mail.
9. Explain HTTP and the request–response model.
10. Explain DNS and the process of name resolution.
11. Explain DHCP and the DORA process with a diagram.
12. Explain SNMP architecture and its components.
13. Explain public networks with examples such as PSTN and cellular networks.
14. Differentiate public and private networks.
15. Differentiate the Internet and the World Wide Web.

## 9.2 Short-answer questions (2–3 marks)

1. Define Application Layer.
2. What is FTAM?
3. Differentiate FTAM and FTP.
4. What are the two FTP connections?
5. What is active FTP mode?
6. What is passive FTP mode?
7. Define electronic mail.
8. What is SMTP?
9. What is POP3?
10. What is IMAP?
11. What is MIME?
12. What is a mailbox?
13. Define virtual terminal.
14. What is Network Virtual Terminal (NVT)?
15. What is Telnet?
16. Why is Telnet considered insecure?
17. What is HTTP?
18. What is HTTPS?
19. Define DNS.
20. What are A, AAAA and MX records?
21. What is DHCP? Expand DORA.
22. What is SNMP? Define MIB.
23. Define the Internet.
24. Differentiate Internet and WWW.
25. What is PSTN?
26. Define public and private networks.
27. What are intranet and extranet?

## 9.3 Numericals / practical questions

No major mathematical numerical is specified in this unit. Prepare these protocol-based questions instead:

- Identify the protocol from a given function (e.g. sending email → SMTP).
- Identify standard ports for FTP, Telnet, SSH, SMTP, DNS, HTTP and HTTPS.
- Trace an email from sender to recipient and identify where SMTP, POP3/IMAP are used.
- Trace FTP control and data connections in active and passive modes.
- Write the four DHCP DORA messages in correct order.

---

# 10. Diagrams to practise

1. **Application Layer in the OSI model** – show Layer 7 and its position.
2. **FTAM initiator–responder model** – show two systems and the network.
3. **FTP architecture** – show control connection (TCP 21) and separate data connection.
4. **Email architecture** – sender user agent, SMTP, receiving mail server/mailbox, POP3 or IMAP.
5. **Virtual terminal architecture** – client, NVT conversion, network and remote system.
6. **HTTP request–response** – browser request and server response.
7. **DNS resolution** – client, resolver, DNS hierarchy and returned IP address.
8. **DHCP DORA** – Discover, Offer, Request, Acknowledgement.
9. **SNMP architecture** – manager, agent and MIB.
10. **Internet architecture** – multiple networks connected through routers/ISPs.

---

# 11. Last-minute revision sheet

## 11.1 Important definitions

| Term | One-line meaning |
|---|---|
| Application Layer | Top OSI layer providing network services to applications. |
| FTAM | OSI protocol for file transfer, access and management. |
| FTP | TCP/IP application protocol for transferring files. |
| Electronic mail | Service for sending, receiving and storing digital messages. |
| SMTP | Protocol for submitting and transferring outgoing email. |
| POP3 | Protocol for retrieving/downloading email from a server. |
| IMAP | Protocol for accessing and managing server-stored email. |
| MIME | Email extension for multimedia, attachments and non-ASCII content. |
| Virtual terminal | Software terminal for interacting with a remote computer. |
| NVT | Standard terminal representation used by Telnet. |
| Telnet | Traditional remote terminal-access protocol. |
| HTTP | Protocol for transferring web resources. |
| DNS | Distributed system that maps domain names to IP information. |
| DHCP | Protocol that automatically supplies IP configuration. |
| SNMP | Protocol for monitoring and managing network devices. |
| Internet | Global system of interconnected networks using TCP/IP. |
| WWW | Interlinked web resources accessed over the Internet. |
| Public network | Communication network available to the public or subscribers. |
| PSTN | Public Switched Telephone Network. |

## 11.2 Full forms

| Abbreviation | Full form |
|---|---|
| OSI | Open Systems Interconnection |
| FTAM | File Transfer, Access and Management |
| FTP | File Transfer Protocol |
| SMTP | Simple Mail Transfer Protocol |
| POP3 | Post Office Protocol Version 3 |
| IMAP | Internet Message Access Protocol |
| MIME | Multipurpose Internet Mail Extensions |
| NVT | Network Virtual Terminal |
| HTTP | Hypertext Transfer Protocol |
| HTTPS | Hypertext Transfer Protocol Secure |
| DNS | Domain Name System |
| DHCP | Dynamic Host Configuration Protocol |
| SNMP | Simple Network Management Protocol |
| MTA | Mail Transfer Agent |
| MIB | Management Information Base |
| PSTN | Public Switched Telephone Network |
| SSH | Secure Shell |

## 11.3 Important port numbers

| Protocol / service | Common port |
|---|---:|
| FTP control | TCP 21 |
| FTP active-mode data (traditional) | TCP 20 at server side |
| SSH | TCP 22 |
| Telnet | TCP 23 |
| SMTP relay | TCP 25 |
| DNS | UDP/TCP 53 |
| DHCP server / client | UDP 67 / 68 |
| HTTP | TCP 80 |
| POP3 | TCP 110 |
| IMAP | TCP 143 |
| HTTPS | TCP 443 |
| SMTP submission | TCP 587 |
| SMTP submission over implicit TLS | TCP 465 |
| POP3 over TLS | TCP 995 |
| IMAP over TLS | TCP 993 |
| SNMP queries/responses | UDP 161 |
| SNMP traps/notifications | UDP 162 |

> [!note] Port-number caution
> These are common standard defaults. Secure variants and modern implementations may use additional transport or connection mechanisms. FTP passive-mode data ports are negotiated and are not fixed at TCP 20.

## 11.4 Protocols to remember

```text
FTP       → File transfer
SMTP      → Send / transfer email
POP3      → Download email
IMAP      → Access and synchronise email
MIME      → Email attachments and multimedia
Telnet    → Traditional remote terminal
SSH       → Secure remote terminal
HTTP      → Web communication
HTTPS     → Secure web communication
DNS       → Domain name resolution
DHCP      → Automatic IP configuration
SNMP      → Network monitoring and management
```

## 11.5 Key differences to remember

- **FTAM vs FTP:** FTAM is the OSI file-service standard; FTP is the TCP/IP file-transfer protocol.
- **SMTP vs POP3 vs IMAP:** SMTP sends; POP3 downloads; IMAP accesses and synchronises server mailboxes.
- **Telnet vs SSH:** Telnet is plaintext by default; SSH encrypts the connection.
- **Internet vs WWW:** Internet is the network infrastructure; WWW is a service that runs over it.
- **Public vs private network:** Public networks serve the public/subscribers; private networks restrict access to authorised users.

---

# 12. Final study order

If time is limited, study in this order:

1. **Electronic mail:** Architecture, working, SMTP, POP3, IMAP and MIME.
2. **FTP and FTAM:** Definitions, FTP architecture, two connections and active/passive modes.
3. **Virtual terminal:** NVT, Telnet working and Telnet vs SSH.
4. **Internet and public networks:** Definitions, characteristics, services and comparisons.
5. **Other applications:** HTTP/HTTPS, DNS, DHCP and SNMP.
6. **Final revision:** Port numbers, diagrams and short definitions.

> [!tip] Answer-writing pattern
> For a 5–10 mark answer, write: **Definition → labelled diagram → working/steps → important functions or characteristics → advantages/limitations (where relevant) → short conclusion.**

**Core memory line:** Application Layer provides services for **file transfer, email, remote terminal access, web access, naming, configuration and network management**.

---

# References for protocol accuracy

These standards are useful for checking protocol roles and terminology. The notes above are written at university examination level rather than reproducing standards text.

- [FTP – RFC 959](https://www.rfc-editor.org/rfc/rfc959)
- [SMTP – RFC 5321](https://www.rfc-editor.org/rfc/rfc5321)
- [POP3 – RFC 1939](https://www.rfc-editor.org/rfc/rfc1939)
- [IMAP4rev2 – RFC 9051](https://www.rfc-editor.org/rfc/rfc9051)
- [Telnet – RFC 854](https://www.rfc-editor.org/rfc/rfc854)
- [HTTP Semantics – RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
- [DNS Concepts and Facilities – RFC 1034](https://www.rfc-editor.org/rfc/rfc1034)
- [DHCP for IPv4 – RFC 2131](https://www.rfc-editor.org/rfc/rfc2131)
- [MIME Part One – RFC 2045](https://www.rfc-editor.org/rfc/rfc2045)
