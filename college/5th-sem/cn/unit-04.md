
---


# **UNIT 4 – TRANSPORT, SESSION & PRESENTATION LAYERS**

Computer Networks · University Exam Notes · Concise, Complete & Exam-Oriented

These notes cover all topics mentioned in your syllabus. They focus on important definitions, working, diagrams, differences and examples that you can understand and reproduce in your university examination.

## **UNIT 4 – Syllabus**

1. Transport Layer – Design Issues
    
2. Transport Layer – Connection Management
    
3. Session Layer – Design Issues
    
4. Remote Procedure Call (RPC)
    
5. Presentation Layer – Design Issues
    
6. Data Compression Techniques
    
7. Cryptography
    
8. TCP – Window Management
    

# **1. TRANSPORT LAYER**

## **1.1 Definition**

The **Transport Layer is Layer 4 of the OSI model**. It provides end-to-end communication between application processes running on different computers.

It ensures that data is delivered to the correct application and provides services such as segmentation, reassembly, flow control and error control, depending on the transport protocol.

### **Position in OSI Model**

```
┌──────────────────────────┐
│ 7. Application Layer     │
├──────────────────────────┤
│ 6. Presentation Layer    │
├──────────────────────────┤
│ 5. Session Layer         │
├══════════════════════════┤
│ 4. Transport Layer       │ ← Current topic
├──────────────────────────┤
│ 3. Network Layer         │
├──────────────────────────┤
│ 2. Data Link Layer       │
├──────────────────────────┤
│ 1. Physical Layer        │
└──────────────────────────┘
```

## **1.2 Functions of Transport Layer**

1. **Process-to-process delivery:** Delivers data to the correct application using port numbers.
    
2. **Segmentation and reassembly:** Divides large data into smaller segments and reconstructs it at the destination.
    
3. **Connection control:** Establishes, maintains and terminates connections when using connection-oriented services.
    
4. **Flow control:** Prevents a fast sender from overwhelming a slow receiver.
    
5. **Error control:** Handles lost, damaged or duplicated data using mechanisms such as acknowledgements and retransmissions.
    
6. **Multiplexing and demultiplexing:** Allows multiple applications to use the network simultaneously and delivers incoming data to the correct application.
    
7. **Congestion control:** Helps regulate transmission to avoid overwhelming the network.
    

### **Working Diagram**

```
         SENDER
            |
            v
    Application Data
            |
            v
    Transport Layer
            |
      Segmentation
            |
            v
     Segments Sent
            |
            v
        NETWORK
            |
            v
         RECEIVER
            |
            v
    Transport Layer
            |
       Reassembly
            |
            v
    Original Data
```

## **1.3 Transport Layer Protocols**

Two important transport protocols are TCP and UDP.

|TCP|UDP|
|---|---|
|Transmission Control Protocol|User Datagram Protocol|
|Connection-oriented|Connectionless|
|Reliable, ordered delivery|No guarantee of delivery or order|
|Uses acknowledgements and retransmission|No TCP-style acknowledgements or retransmission|
|Has flow and congestion control|No built-in TCP-style flow or congestion control|
|Higher protocol overhead|Lower protocol overhead|
|Used in web communication, email, file transfer|Used in DNS queries, streaming and real-time applications|

**Exam point:** TCP provides reliable communication, whereas UDP provides a simpler, connectionless transport service.

# **2. TRANSPORT LAYER – DESIGN ISSUES**

## **Definition**

Design issues are the important problems and requirements that must be considered while designing the Transport Layer to provide efficient and reliable communication between application processes.

### **Major Design Issues**

**1. Addressing**

The Transport Layer uses port numbers to identify applications on a computer.

Example:

```
IP Address : Port Number

192.168.1.5 : 443
```

The IP address identifies the destination host, while the port number identifies the destination application process.

**2. Connection Establishment**

In connection-oriented communication, a connection must be established before transferring data.

**3. Connection Release**

After communication is completed, the connection must be terminated properly.

**4. Flow Control**

Controls the rate of transmission so that the receiver is not overloaded.

**5. Error Control**

Detects and handles lost, damaged and duplicate segments.

**6. Multiplexing**

Allows multiple application processes to share transport services.

**7. Buffering**

Temporarily stores data before transmission or after reception.

**8. Crash Recovery**

The transport protocol must handle unexpected failures, such as system crashes and broken connections, as appropriately as possible.

### **Remember**

The main transport-layer design issues are:

> Addressing, Connection Establishment, Connection Release, Flow Control, Error Control, Multiplexing, Buffering and Crash Recovery.

# **3. CONNECTION MANAGEMENT**

## **3.1 Definition**

**Connection management is the process of establishing, maintaining and terminating a logical connection between two communicating transport-layer endpoints.**

In TCP, connection management involves three main stages:

```
Connection Management
         |
    ┌────┼────┐
    v    v    v
 Establish Maintain Release
```

## **3.2 Connection Establishment – Three-Way Handshake**

TCP uses a **three-way handshake** to establish a connection between a client and a server.

### **Diagram**

```
       CLIENT                  SERVER
          |                       |
          |------ SYN ----------->|
          |                       |
          |<--- SYN + ACK --------|
          |                       |
          |------ ACK ----------->|
          |                       |
          |   CONNECTION READY    |
```

### **Three Steps**

**Step 1: SYN**

The client sends a SYN segment to the server to request a connection and communicate its initial sequence number.

**Step 2: SYN + ACK**

The server responds with SYN + ACK, acknowledging the client's sequence number and providing its own initial sequence number.

**Step 3: ACK**

The client sends an acknowledgement to confirm the server's sequence number.

Now the TCP connection is established, and data transmission can begin.

### **Exam definition**

> Three-way handshake is the TCP connection-establishment process in which SYN, SYN-ACK and ACK segments are exchanged between client and server to establish a reliable connection and synchronize sequence numbers.

## **3.3 Connection Termination – Four-Way Handshake**

TCP generally uses a four-step exchange to close a connection gracefully because communication is full-duplex.

### **Diagram**

```
       CLIENT                  SERVER
          |                       |
          |------ FIN ----------->|
          |                       |
          |<----- ACK ------------|
          |                       |
          |<----- FIN ------------|
          |                       |
          |------ ACK ----------->|
          |                       |
          |   CONNECTION CLOSED   |
```

### **Steps**

1. **FIN:** Client sends FIN to indicate that it has finished sending data.
    
2. **ACK:** Server acknowledges the FIN.
    
3. **FIN:** Server sends its own FIN when it has finished sending data.
    
4. **ACK:** Client acknowledges the server's FIN.
    

The connection is then closed after the required TCP state transitions. The active closer generally enters the TIME-WAIT state temporarily to handle delayed segments and possible retransmission of the final acknowledgement.

### **Three-Way vs Four-Way Handshake**

|Three-Way Handshake|Four-Way Handshake|
|---|---|
|Establishes TCP connection|Terminates TCP connection|
|Uses SYN, SYN-ACK, ACK|Uses FIN, ACK, FIN, ACK|
|Synchronizes sequence numbers|Closes both directions of communication|
|Occurs before data transfer|Occurs when communication ends|

# **4. SESSION LAYER – DESIGN ISSUES**

## **4.1 Definition**

The **Session Layer is Layer 5 of the OSI model**. It is responsible for establishing, managing and terminating communication sessions between applications.

A session is a logical conversation between two communicating applications.

### **Functions of Session Layer**

**1. Session Establishment**

Creates a communication session between two applications.

**2. Session Maintenance**

Maintains the session during communication.

**3. Session Termination**

Properly closes the session after communication.

**4. Dialog Control**

Controls the direction of communication between two devices.

It supports:

- Half-duplex: Communication takes place in one direction at a time.
    
- Full-duplex: Communication takes place in both directions simultaneously.
    

**5. Token Management**

Uses tokens to control access to certain operations and prevent conflicting simultaneous actions.

**6. Synchronization**

Introduces checkpoints during data transfer so communication can resume from a suitable point after a failure.

### **Session Layer Diagram**

```
        Application A
              |
              v
        Session Layer
              |
              | Establish Session
              |
       Communication
              |
              v
        Session Layer
              |
              v
        Application B
```

## **4.2 Important Design Issues of Session Layer**

|Design Issue|Explanation|
|---|---|
|Session establishment|Starts communication between applications.|
|Dialog control|Manages half-duplex and full-duplex communication.|
|Token management|Controls access to shared operations.|
|Synchronization|Creates checkpoints during communication.|
|Session release|Terminates communication properly.|
|Recovery|Helps resume communication from a checkpoint after interruption.|

### **Synchronization Example**

Suppose a file contains 1,000 pages. A checkpoint is created after every 100 pages.

```
Pages 1–100   → Checkpoint 1
Pages 101–200 → Checkpoint 2
Pages 201–300 → Checkpoint 3
       |
       v
    Failure
       |
       v
Resume from last checkpoint
```

This avoids restarting the entire transfer from the beginning.

# **5. REMOTE PROCEDURE CALL (RPC)**

## **5.1 Definition**

**Remote Procedure Call (RPC) is a communication mechanism that allows a program on one computer to execute a procedure or function on another computer as if it were a local function call.**

It hides many low-level communication details from the programmer.

### **Example**

Suppose Computer A wants to calculate the sum of two numbers using a function located on Computer B.

Instead of manually sending network messages, Computer A calls:

```
result = add(10, 20)
```

The remote computer executes the function and returns:

```
result = 30
```

## **5.2 RPC Architecture**

```
       CLIENT COMPUTER
    +-------------------+
    | Client Application|
    +-------------------+
             |
             v
    +-------------------+
    |   Client Stub     |
    +-------------------+
             |
             v
       Network Request
             |
=============NETWORK=============
             |
             v
    +-------------------+
    |   Server Stub     |
    +-------------------+
             |
             v
    +-------------------+
    | Server Procedure  |
    +-------------------+
             |
             v
        Result Returned
```

## **5.3 Working of RPC**

1. The client application calls a remote procedure.
    
2. The client stub receives the procedure call and its parameters.
    
3. The parameters are converted into a transferable representation. This is called **marshalling**.
    
4. The request is sent over the network.
    
5. The server stub receives the request and performs **unmarshalling**.
    
6. The server procedure executes the requested operation.
    
7. The result is returned to the client through the reverse process.
    

## **5.4 Important RPC Terms**

**Client Stub:** Acts as a local representative of the remote procedure on the client side.

**Server Stub:** Receives requests and passes the parameters to the actual server procedure.

**Marshalling:** Converting parameters and data into a format suitable for transmission.

**Unmarshalling:** Reconstructing the original parameters and data from the received representation.

**Binding:** Identifying and locating the remote service that the client wants to call.

### **Advantages of RPC**

1. Simplifies distributed programming.
    
2. Hides low-level network communication details.
    
3. Enables communication between computers.
    
4. Promotes modularity and code reuse.
    

### **Disadvantages of RPC**

1. Network failures can interrupt procedure calls.
    
2. Remote calls are slower than local function calls.
    
3. Data-format differences can create compatibility problems.
    
4. Handling timeouts and duplicate requests is difficult.
    
5. Requires suitable security and authentication mechanisms.
    

**Important exam point:** RPC is generally implemented as an application-level mechanism, although it is commonly taught alongside the Session Layer because of its role in managing remote interactions.

# **6. PRESENTATION LAYER – DESIGN ISSUES**

## **6.1 Definition**

The **Presentation Layer is Layer 6 of the OSI model**. It is responsible for representing, translating and formatting data so that the receiving system can understand it.

It acts as a translator between different data representations.

### **Main Functions / Design Issues**

**1. Data Translation**

Converts data between different formats or representations.

Example: Converting character encoding between ASCII and Unicode.

**2. Data Compression**

Reduces the size of data to decrease storage and transmission requirements.

**3. Data Encryption**

Converts readable information into an unreadable form to protect confidentiality.

**4. Data Decryption**

Converts encrypted data back into its original readable form.

**5. Data Formatting**

Ensures that the data is represented in a form understood by the receiving system.

### **Diagram**

```
       SENDER
          |
          v
    Application Data
          |
          v
    Presentation Layer
          |
    Translation / Compression
          |
        Encryption
          |
          v
       Network
          |
          v
       RECEIVER
          |
          v
    Presentation Layer
          |
      Decryption
          |
    Decompression
          |
     Translation
          |
          v
    Application Data
```

# **7. DATA COMPRESSION TECHNIQUES**

## **7.1 Definition**

**Data compression is the process of reducing the size of data by removing or representing redundant information more efficiently.**

It helps:

- Reduce storage requirements.
    
- Reduce transmission time.
    
- Save network bandwidth.
    
- Improve data transfer efficiency.
    

There are two main types:

```
           DATA COMPRESSION
                  |
         ┌────────┴────────┐
         v                 v
      Lossless           Lossy
     Compression       Compression
```

## **7.2 Lossless Compression**

**Definition:** Lossless compression reduces data size without losing any original information.

The original data can be reconstructed exactly after decompression.

### **Important Techniques**

**1. Run-Length Encoding (RLE)**

RLE replaces consecutive repeated symbols with a symbol and its repetition count.

Example:

```
Original:  AAAABBBBCCCCC

Compressed: 4A 4B 5C
```

Advantages:

- Simple.
    
- Useful when data contains long runs of repeated values.
    

Limitation:

- May not reduce size when repetition is low.

**2. Huffman Coding**

Huffman coding assigns shorter binary codes to frequently occurring symbols and longer codes to less frequent symbols.

Example:

```
Frequent character → Short code
Rare character     → Long code
```

It uses a variable-length, prefix-free code and is widely used in compression systems.

**3. LZW (Lempel-Ziv-Welch)**

LZW is a dictionary-based compression technique.

It builds a dictionary of repeated patterns and replaces these patterns with shorter dictionary codes.

Example:

Repeated patterns in text are stored in a dictionary and represented by codes instead of being repeatedly transmitted.

### **Lossless Compression Applications**

- ZIP files
    
- PNG images
    
- Text files
    
- Some audio formats
    

## **7.3 Lossy Compression**

**Definition:** Lossy compression reduces data size by permanently removing information that is considered less important or less noticeable.

The original data cannot be recovered exactly.

### **Important Techniques**

**1. JPEG**

- Commonly used for digital photographs.
    
- Reduces image size by discarding selected visual information.
    
- Provides adjustable compression levels.
    

**2. MPEG**

- Used for digital video and multimedia compression.
    
- Reduces the amount of data required to store or transmit video.
    

**3. MP3**

- Used for audio compression.
    
- Removes audio information that is less perceptible to human hearing.
    

### **Lossy Compression Applications**

- Digital photographs.
    
- Video streaming.
    
- Online music.
    
- Multimedia applications.
    

## **7.4 Lossless vs Lossy Compression**

|Lossless|Lossy|
|---|---|
|No information is lost|Some information is permanently lost|
|Original data can be recovered exactly|Exact original data cannot be recovered|
|Compression may be lower|Often achieves higher compression|
|Used in text and important files|Used in images, audio and video|
|Examples: ZIP, PNG, Huffman|Examples: JPEG, MP3, MPEG|

**Remember:**

> Lossless = No data loss.

> Lossy = Some information is lost to achieve greater compression.

# **8. CRYPTOGRAPHY**

## **8.1 Definition**

**Cryptography is the technique of securing information by converting readable data into an unreadable form so that unauthorized persons cannot understand it.**

It protects information during storage and transmission.

### **Important Terms**

|Term|Meaning|
|---|---|
|Plaintext|Original readable message|
|Ciphertext|Encrypted unreadable message|
|Encryption|Converting plaintext into ciphertext|
|Decryption|Converting ciphertext into plaintext|
|Key|Information used by an encryption/decryption algorithm|

### **Basic Diagram**

```
      SENDER
         |
         v
      Plaintext
         |
         v
      Encryption
         |
       Key
         |
         v
      Ciphertext
         |
       NETWORK
         |
         v
      Decryption
         |
       Key
         |
         v
      Plaintext
      RECEIVER
```

## **8.2 Objectives of Cryptography**

**1. Confidentiality:** Ensures that only authorized persons can read the information.

**2. Integrity:** Helps ensure that information has not been altered without authorization.

**3. Authentication:** Verifies the identity of communicating parties.

**4. Non-repudiation:** Provides evidence that supports the origin or approval of a message, commonly using digital signatures.

## **8.3 Types of Cryptography**

There are two main types of encryption systems:

### **A. Symmetric-Key Cryptography**

In symmetric encryption, the **same secret key** is used for encryption and decryption.

### **Diagram**

```
Plaintext
    |
    v
Encryption
    |
 Secret Key
    |
    v
Ciphertext
    |
    v
Decryption
    |
Same Secret Key
    |
    v
Plaintext
```

Examples:

- AES
    
- DES (older and insecure by modern standards)
    

**Advantages:**

- Fast encryption and decryption.
    
- Suitable for large amounts of data.
    
- Requires relatively less computational effort.
    

**Disadvantages:**

- Secret key must be shared securely.
    
- Key distribution is difficult.
    
- Key management becomes challenging with many users.
    

### **B. Asymmetric-Key Cryptography**

In asymmetric encryption, **two different but mathematically related keys** are used:

1. Public Key
    
2. Private Key
    

The public key can be shared, whereas the private key must remain secret.

### **Diagram**

```
        Public Key
             |
             v
        Encryption
             |
        Plaintext
             |
             v
         Ciphertext
             |
             v
        Decryption
             |
        Private Key
             |
             v
        Plaintext
```

This diagram illustrates encryption for confidentiality: the sender encrypts using the receiver's public key, and the receiver decrypts using their private key.

Examples:

- RSA
    
- ECC-based cryptography
    

**Advantages:**

- Easier public-key distribution.
    
- Supports digital signatures.
    
- Useful for secure key exchange and authentication.
    

**Disadvantages:**

- Slower than symmetric encryption for bulk data.
    
- Requires more computational resources.
    
- Public keys need authentication to prevent impersonation.
    

## **8.4 Symmetric vs Asymmetric Cryptography**

|Symmetric|Asymmetric|
|---|---|
|One shared secret key|Public and private key pair|
|Same key encrypts and decrypts|Different related keys are used|
|Faster|Generally slower|
|Key distribution is challenging|Public key can be shared openly|
|Example: AES|Example: RSA|

## **8.5 Hashing**

A cryptographic hash function converts input data into a fixed-length hash value.

Example algorithms:

- SHA-256
    
- SHA-3
    

**Important characteristics:**

- One-way operation in normal use.
    
- Small input changes produce significantly different hash outputs.
    
- Used for integrity checking and password-storage systems when combined with appropriate password hashing methods.
    

**Important distinction:** Hashing is not encryption. A hash is not decrypted to recover the original message.

## **8.6 Digital Signature**

A digital signature is a cryptographic technique used to verify the authenticity and integrity of digital information.

### **Working**

1. Sender generates a hash of the message.
    
2. Sender signs the hash using their private key.
    
3. Receiver verifies the signature using the sender's public key.
    
4. Receiver compares the verified hash with a newly calculated hash.
    

### **Diagram**

```
         SENDER
            |
       Original Data
            |
            v
       Hash Function
            |
            v
        Message Hash
            |
            v
      Private-Key Signing
            |
            v
      Digital Signature
            |
         NETWORK
            |
            v
         RECEIVER
            |
      Public-Key Verification
            |
            v
     Authenticity Check
```

**Uses:**

- Verifies the sender's identity, provided the public key is trusted.
    
- Detects unauthorized modification.
    
- Supports non-repudiation.
    

### **Important exam point**

Modern secure communication commonly combines both approaches:

- Asymmetric cryptography for authentication and key establishment.
    
- Symmetric cryptography for fast encryption of actual data.
    

This is called **hybrid cryptography** and is used in protocols such as TLS.

# **9. TCP – WINDOW MANAGEMENT**

Very important exam topic

## **9.1 Definition**

TCP window management is a mechanism that controls how much data a sender can transmit before receiving acknowledgements.

It uses a **sliding window mechanism** to provide flow control and improve transmission efficiency.

In TCP, the window is measured in bytes rather than in complete segments.

## **9.2 Why is Window Management Required?**

Without window management:

- A fast sender may overwhelm a slow receiver.
    
- Receiver buffers may become full.
    
- Packets may be lost due to buffer overflow.
    
- Network transmission may become inefficient.
    

Window management helps control data transmission according to the receiver's available buffer capacity.

## **9.3 Sliding Window Concept**

Suppose the sender is allowed to send 4 units of data before waiting for acknowledgement.

```
Sequence Numbers:

 1    2    3    4    5    6    7
┌────────────────┐
│ 1  2  3  4     │
└────────────────┘
     Send Window
```

The sender sends data units 1, 2, 3 and 4.

When acknowledgement for unit 1 arrives, the window moves forward.

```
 1    2    3    4    5    6    7
      ┌────────────────┐
      │ 2  3  4  5     │
      └────────────────┘
          New Window
```

Now the sender can send unit 5.

This movement is called **sliding of the window**.

## **9.4 TCP Window Management Working**

1. The sender sends data to the receiver.
    
2. The receiver acknowledges the received bytes.
    
3. The receiver advertises its available buffer space using the Window field in the TCP header.
    
4. The sender uses this information to decide how much more data it can transmit.
    
5. When acknowledgements arrive, the sending window advances.
    
6. The process continues until the complete data is transferred.
    

### **Diagram**

```
        SENDER                     RECEIVER
           |                           |
           |-------- Data ------------>|
           |                           |
           |<------ ACK + Window ------|
           |                           |
           |-------- More Data ------->|
           |                           |
           |<------ ACK + Window ------|
           |                           |
           v                           v
       Window Slides              Buffer Updates
```

## **9.5 Important TCP Window Terms**

**1. Sender Window**

Represents the range of bytes that the sender is currently permitted to transmit without waiting for further acknowledgement.

**2. Receiver Window (rwnd)**

Represents the amount of buffer space the receiver advertises as available.

**3. Acknowledgement Number**

In TCP, the acknowledgement number usually identifies the next byte expected by the receiver.

**4. Sliding Window**

The window advances as acknowledgements are received.

**5. Zero Window**

When the receiver has no available buffer space, it can advertise a zero window. The sender temporarily stops normal data transmission and uses window probes to discover when the receiver can accept more data.

## **9.6 Example of TCP Window Management**

Suppose the receiver advertises a window of 4,000 bytes.

The sender can transmit up to 4,000 unacknowledged bytes, subject to other limits.

```
Receiver Advertised Window = 4000 bytes

Sender:
┌─────────────────────────────┐
│ 4000 bytes allowed          │
└─────────────────────────────┘
              |
              v
       Data transmitted
              |
              v
       ACK received
              |
              v
       Window moves forward
```

If the receiver acknowledges the first 1,000 bytes and continues advertising a 4,000-byte window, the sender can advance its transmission range and send additional bytes.

## **9.7 Flow Control vs Congestion Control in TCP**

TCP considers two important window limits:

**1. Receiver Window (rwnd):** Protects the receiver from buffer overflow.

**2. Congestion Window (cwnd):** Controls the amount of unacknowledged data allowed according to network congestion conditions.

The effective sending limit is:

\[ \boxed{\text{Effective Window}=\min(rwnd,cwnd)} \]

This means the sender must respect both the receiver's available capacity and the network's congestion-control limit.

## **9.8 Advantages of TCP Window Management**

1. Provides flow control.
    
2. Prevents receiver-buffer overflow.
    
3. Allows multiple bytes to be transmitted without waiting for every acknowledgement.
    
4. Improves link utilization.
    
5. Supports efficient and reliable data transfer.
    

## **9.9 TCP Window Size**

The TCP Window field is 16 bits long.

Without the Window Scale option, the maximum value that can be advertised is:

\[ 2^{16}-1=65,535\text{ bytes} \]

TCP Window Scaling allows larger effective receive windows and is useful for high-bandwidth, high-delay networks.

# **10. IMPORTANT COMPARISONS FOR EXAM**

These tables are useful for short-answer and difference-based questions.

### **A. Transport Layer vs Session Layer**

|Transport Layer|Session Layer|
|---|---|
|OSI Layer 4|OSI Layer 5|
|Process-to-process delivery|Session management|
|Uses port numbers|Manages logical sessions|
|Segmentation and reassembly|Dialog control and synchronization|
|TCP and UDP are examples|Session services include token and checkpoint management|

### **B. Session Layer vs Presentation Layer**

|Session Layer|Presentation Layer|
|---|---|
|Layer 5|Layer 6|
|Establishes and manages sessions|Translates and formats data|
|Dialog control|Data compression|
|Token management|Encryption and decryption|
|Synchronization|Data representation|

### **C. Lossy vs Lossless Compression**

|Lossy|Lossless|
|---|---|
|Some information is removed|No information is lost|
|Original cannot be exactly recovered|Original can be exactly recovered|
|JPEG, MP3, MPEG|ZIP, PNG, Huffman|

### **D. Symmetric vs Asymmetric Cryptography**

|Symmetric|Asymmetric|
|---|---|
|Same secret key|Public and private keys|
|Faster|Slower|
|Key sharing is difficult|Public key can be shared|
|AES|RSA|

# **11. IMPORTANT DEFINITIONS FOR QUICK REVISION**

|Term|Definition|
|---|---|
|Transport Layer|Provides end-to-end process communication.|
|Connection Management|Establishes, maintains and terminates connections.|
|Three-Way Handshake|TCP connection-establishment process using SYN, SYN-ACK and ACK.|
|Four-Way Handshake|TCP connection-termination process using FIN and ACK exchanges.|
|Session Layer|Establishes, manages and terminates communication sessions.|
|Dialog Control|Controls the direction of communication.|
|Token Management|Controls access to certain shared operations.|
|RPC|Allows a program to call a procedure on another computer.|
|Marshalling|Converts parameters into a transferable representation.|
|Presentation Layer|Handles data translation, formatting, encryption and compression.|
|Data Compression|Reduces the size of data.|
|Lossless Compression|Compression without information loss.|
|Lossy Compression|Compression with some permanent information loss.|
|Cryptography|Protects information using cryptographic techniques.|
|Encryption|Converts plaintext into ciphertext.|
|Decryption|Converts ciphertext into plaintext.|
|TCP Window Management|Controls the amount of data that can be sent before acknowledgement.|
|Sliding Window|A mechanism that advances the transmission window as acknowledgements arrive.|

# **12. IMPORTANT QUESTIONS FOR UNIVERSITY EXAM**

Based on the topics in your syllabus, prepare these questions.

|Priority|Question|Important contents|
|---|---|---|
|1|Explain Transport Layer and its design issues.|Definition, functions, ports, flow/error control|
|2|Explain TCP connection establishment and termination.|Three-way and four-way handshake diagrams|
|3|Explain Session Layer and its design issues.|Dialog control, token management, synchronization|
|4|Explain Remote Procedure Call (RPC) with diagram.|Client stub, server stub, marshalling|
|5|Explain Presentation Layer and its design issues.|Translation, compression, encryption|
|6|Explain data compression techniques.|Lossless, lossy, RLE, Huffman, JPEG|
|7|Explain cryptography and its types.|Symmetric, asymmetric, encryption, decryption|
|8|Differentiate symmetric and asymmetric cryptography.|Key differences and examples|
|9|Explain TCP window management with diagram.|Sliding window, receiver window, ACK|
|10|Explain flow control and congestion control in TCP.|rwnd, cwnd, effective window|

# **13. LAST-MINUTE REVISION SHEET**

**1. TRANSPORT LAYER – Layer 4**

Process-to-process delivery, port numbers, segmentation, reassembly, flow control, error control.

TCP = Connection-oriented; UDP = Connectionless.

**2. CONNECTION MANAGEMENT**

- Establishment → SYN → SYN-ACK → ACK.
    
- Termination → FIN → ACK → FIN → ACK.
    

**3. SESSION LAYER – Layer 5**

- Session establishment and termination.
    
- Dialog control.
    
- Token management.
    
- Synchronization and checkpoints.
    

**4. RPC**

- Remote Procedure Call.
    
- Client stub and server stub.
    
- Marshalling and unmarshalling.
    
- Remote function execution.
    

**5. PRESENTATION LAYER – Layer 6**

- Data translation.
    
- Data formatting.
    
- Encryption and decryption.
    
- Data compression.
    

**6. DATA COMPRESSION**

- Lossless → Original data recovered exactly.
    
- Lossy → Some information permanently removed.
    
- RLE → Repeated characters.
    
- Huffman → Variable-length codes.
    
- LZW → Dictionary-based.
    
- JPEG → Image.
    
- MP3 → Audio.
    
- MPEG → Video.
    

**7. CRYPTOGRAPHY**

- Plaintext → Original data.
    
- Ciphertext → Encrypted data.
    
- Symmetric → Same secret key, AES.
    
- Asymmetric → Public/private key, RSA.
    
- Hashing → One-way operation.
    
- Digital signature → Authentication and integrity.
    

**8. TCP WINDOW MANAGEMENT**

- Uses sliding window.
    
- Controls outstanding data.
    
- Receiver Window → rwnd.
    
- Congestion Window → cwnd.
    
- Effective Window = min(rwnd, cwnd).
    
- Zero Window → Receiver has no available buffer space.
    

## **My recommendation for your exam preparation**

Since you have limited time, study in this order:

1. **TCP connection management** – Learn both handshake diagrams.
    
2. **TCP window management** – Understand sliding window, rwnd and cwnd.
    
3. **Transport Layer design issues** – Learn all eight points.
    
4. **Cryptography** – Understand symmetric and asymmetric encryption.
    
5. **Data compression** – Learn lossless/lossy and their examples.
    
6. **Session Layer and RPC** – Practise the RPC architecture diagram.
    
7. **Presentation Layer** – Revise its four main functions.
    

**Most important:** Practise drawing the three-way handshake, four-way termination, RPC architecture, cryptography process and TCP sliding-window diagrams. These will make your answers clearer and easier to structure in the examination.