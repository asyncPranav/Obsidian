
---

# **UNIT 4 – TRANSPORT, SESSION & PRESENTATION LAYERS**

Computer Networks · Complete University Exam Notes · Unit 4 (7 Hours)

# **PART 1: EXAMINATION PRIORITY**

Study the following topics according to their conceptual importance, answer-writing potential and syllabus coverage. These priorities are a preparation guide, not a guarantee of examination questions.

## **Priority 1 – Very Important**

Prepare thoroughly

|Topic|Important content|
|---|---|
|TCP Connection Management|Three-way handshake, four-way termination, working and diagrams|
|TCP Window Management|Sliding window, window size, flow control, rwnd, cwnd|
|Remote Procedure Call (RPC)|Architecture, client/server stubs, marshalling, working|
|Data Compression|Lossless, lossy, RLE, Huffman coding, LZW|
|Cryptography|Encryption, decryption, symmetric and asymmetric cryptography|

## **Priority 2 – Important**

Prepare properly

|Topic|Important content|
|---|---|
|Transport Layer Design Issues|Addressing, buffering, flow control, error control, multiplexing|
|Session Layer Design Issues|Dialog control, token management, synchronization, checkpoints|
|Presentation Layer Design Issues|Data translation, formatting, compression and encryption|
|TCP Window Control|Receiver window, congestion window, window scaling|

## **Priority 3 – Additional**

Short-answer preparation

- TCP and UDP differences.
    
- Connection release and TIME-WAIT state.
    
- RPC marshalling and unmarshalling.
    
- Caesar cipher and classical encryption techniques.
    
- Hashing and digital signatures.
    
- Nagle's algorithm and Clark's solution.
    
- Zero-window condition and persist timer.
    
- Advantages and disadvantages of compression techniques.
    

## **Important things to practise**

**Diagrams**

1. TCP three-way handshake.
    
2. TCP four-way connection termination.
    
3. RPC architecture.
    
4. Lossless and lossy compression.
    
5. Encryption and decryption.
    
6. TCP sliding-window mechanism.
    
7. TCP zero-window operation.
    

**Important comparisons**

- TCP vs UDP.
    
- Transport Layer vs Session Layer.
    
- Lossless vs Lossy Compression.
    
- Symmetric vs Asymmetric Cryptography.
    
- TCP receiver window vs congestion window.
    
- TCP connection establishment vs termination.
    

**Numericals and formulas**

- Compression ratio.
    
- Compression percentage.
    
- RLE compression.
    
- Simple Huffman coding.
    
- Caesar cipher encryption/decryption.
    
- TCP window size.
    
- Bandwidth-delay product (BDP).
    
- Effective TCP window calculation.
    

# **PART 2: DETAILED EXAM NOTES**

# **1. TRANSPORT LAYER**

## **1.1 Definition**

The **Transport Layer is Layer 4 of the OSI model**. It provides end-to-end, process-to-process communication between applications running on different computers.

It is responsible for delivering data to the correct application process and provides services such as segmentation, reassembly, flow control and error control.

### **Position in OSI Model**

```
┌─────────────────────────────┐
│ 7. Application Layer        │
├─────────────────────────────┤
│ 6. Presentation Layer       │
├─────────────────────────────┤
│ 5. Session Layer            │
├═════════════════════════════┤
│ 4. Transport Layer          │ ← Current topic
├─────────────────────────────┤
│ 3. Network Layer            │
├─────────────────────────────┤
│ 2. Data Link Layer          │
├─────────────────────────────┤
│ 1. Physical Layer           │
└─────────────────────────────┘
```

## **1.2 Functions of Transport Layer**

**1. Process-to-process delivery:** Delivers data to the correct application using port numbers.

**2. Segmentation and reassembly:** Divides large data into smaller units called segments and reconstructs the original data at the receiver.

**3. Connection control:** Establishes, maintains and terminates connections when using a connection-oriented protocol.

**4. Flow control:** Prevents a fast sender from overwhelming a slow receiver.

**5. Error control:** Handles lost, damaged or duplicate segments using acknowledgements, sequence numbers and retransmissions.

**6. Multiplexing and demultiplexing:** Allows multiple applications to share network communication and delivers received data to the appropriate application.

**7. Congestion control:** Regulates transmission according to network congestion conditions.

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
           Segments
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

The two main transport protocols are TCP and UDP.

|Feature|TCP|UDP|
|---|---|---|
|Full form|Transmission Control Protocol|User Datagram Protocol|
|Connection|Connection-oriented|Connectionless|
|Reliability|Reliable, ordered byte-stream delivery|No guarantee of delivery or ordering|
|Acknowledgement|Uses ACKs|No built-in TCP-style ACKs|
|Retransmission|Supported|Not provided by UDP itself|
|Flow control|Available|No built-in TCP-style flow control|
|Congestion control|Available|No built-in TCP-style congestion control|
|Speed/overhead|More protocol overhead|Less protocol overhead|
|Examples|Web connections, email, file transfer|DNS queries, real-time communication|

**Remember:** TCP provides reliable, ordered communication, whereas UDP provides a simpler, connectionless transport service.

# **2. TRANSPORT LAYER – DESIGN ISSUES**

## **2.1 Definition**

Design issues are the important problems and requirements considered while designing the Transport Layer to provide efficient and reliable communication between application processes.

## **2.2 Major Design Issues**

### **1. Addressing**

The Transport Layer uses **port numbers** to identify the application processes communicating on a computer.

Example:

```
IP Address : Port Number

192.168.1.5 : 443
```

- IP address identifies the host/interface.
    
- Port number identifies the application endpoint.
    

### **2. Connection Establishment**

For connection-oriented communication, a logical connection must be established before data transmission.

It synchronizes communication parameters such as initial sequence numbers.

### **3. Connection Release**

The Transport Layer must terminate a connection properly after communication is completed.

### **4. Flow Control**

It regulates the sender's transmission so that the receiver can process incoming data.

### **5. Error Control**

It handles errors such as:

- Lost segments.
    
- Damaged segments.
    
- Duplicate segments.
    
- Incorrect sequence of data.
    

### **6. Multiplexing and Demultiplexing**

Multiplexing allows multiple applications to use transport services simultaneously.

Demultiplexing delivers incoming segments to the correct application using port information.

### **7. Buffering**

Temporarily stores data before transmission or after reception.

It helps manage differences between the speed of sending and receiving applications.

### **8. Crash Recovery**

The protocol must handle unexpected failures, such as a system crash or interrupted communication.

It must deal with situations where one side cannot determine whether the other side has received or processed previously transmitted data.

### **9. Quality of Service**

Transport communication may need to consider:

- Delay.
    
- Throughput.
    
- Reliability.
    
- Data delivery requirements.
    

### **Quick Revision**

|Design Issue|Main Purpose|
|---|---|
|Addressing|Identify applications|
|Connection establishment|Start communication|
|Connection release|Terminate communication|
|Flow control|Protect receiver|
|Error control|Ensure reliable delivery|
|Multiplexing|Support multiple applications|
|Buffering|Temporarily store data|
|Crash recovery|Handle failures|

# **3. CONNECTION MANAGEMENT**

## **3.1 Definition**

**Connection management is the process of establishing, maintaining and terminating a logical connection between two communicating transport-layer endpoints.**

In TCP, connection management mainly involves:

```
       Connection Management
                 |
        ┌────────┼────────┐
        v        v        v
    Establish  Maintain  Release
    Connection Connection Connection
```

TCP uses a three-way handshake for connection establishment and generally a four-segment exchange for graceful connection termination.

## **3.2 TCP Connection Establishment – Three-Way Handshake**

### **Definition**

A **three-way handshake** is the TCP connection-establishment process in which the client and server exchange SYN, SYN-ACK and ACK segments to establish a connection and synchronize their initial sequence numbers.

### **Diagram**

```
       CLIENT                  SERVER
          |                       |
          |                       |
          |------ SYN ----------->|
          |                       |
          |<---- SYN + ACK -------|
          |                       |
          |------ ACK ----------->|
          |                       |
          |                       |
          |  CONNECTION ESTABLISHED
```

### **Three Steps**

**Step 1: SYN**

The client sends a SYN segment to request a connection.

It also sends its initial sequence number.

Example:

```
Client → Server

SYN = 1
Sequence Number = 100
```

**Step 2: SYN + ACK**

The server responds with SYN + ACK.

It acknowledges the client's sequence number and sends its own initial sequence number.

```
Server → Client

SYN = 1
ACK = 1
Sequence Number = 500
Acknowledgement = 101
```

**Step 3: ACK**

The client sends an acknowledgement of the server's sequence number.

```
Client → Server

ACK = 1
Acknowledgement = 501
```

Now the TCP connection is established.

### **Important point**

SYN consumes one sequence-number position. That is why the acknowledgement numbers are increased by one in this example.

## **3.3 TCP Connection Termination – Four-Way Handshake**

### **Definition**

**TCP connection termination is the process of closing the communication connection between two endpoints after data transmission is completed.**

TCP generally uses four steps because each direction of communication is closed independently.

### **Diagram**

```
       CLIENT                  SERVER
          |                       |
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

### **Four Steps**

1. **FIN:** Client sends FIN to indicate that it has finished sending data.
    
2. **ACK:** Server acknowledges the client's FIN.
    
3. **FIN:** Server sends its own FIN when it has finished transmitting.
    
4. **ACK:** Client acknowledges the server's FIN.
    

The connection then completes the required TCP state transitions.

### **TIME-WAIT State**

The active closer generally enters the TIME-WAIT state before the connection is fully removed.

Its purposes are:

- To allow retransmission of the final ACK if needed.
    
- To allow delayed segments from the old connection to expire.
    

In the traditional TCP model, TIME-WAIT lasts for 2 × Maximum Segment Lifetime (2MSL).

### **Important Exception**

TCP also supports half-close. After one side sends FIN, the other side may continue sending data until it closes its own direction.

The FIN and ACK exchanges may sometimes be combined into fewer segments. Therefore, four-way termination describes the normal conceptual sequence, not an absolute number of packets in every connection.

## **3.4 Connection Establishment vs Connection Termination**

|Establishment|Termination|
|---|---|
|Starts TCP connection|Closes TCP connection|
|Three-way handshake|Normally four-segment exchange|
|SYN, SYN-ACK, ACK|FIN, ACK, FIN, ACK|
|Synchronizes sequence numbers|Closes both directions|
|Occurs before data transfer|Occurs after communication|

# **4. SESSION LAYER – DESIGN ISSUES**

## **4.1 Definition**

The **Session Layer is Layer 5 of the OSI model**. It establishes, manages, synchronizes and terminates communication sessions between applications.

A session is a logical conversation between two communicating applications.

### **Functions of Session Layer**

### **1. Session Establishment**

Creates a communication session between two applications.

### **2. Session Maintenance**

Maintains the session during communication.

### **3. Session Termination**

Properly terminates communication after the work is completed.

### **4. Dialog Control**

Controls the direction of communication between two devices.

Two types are supported:

**Half-Duplex:** Communication takes place in one direction at a time.

**Full-Duplex:** Communication takes place in both directions simultaneously.

```
Half-Duplex:

A ─────────→ B
A ←───────── B
(One direction at a time)

Full-Duplex:

A ←────────→ B
(Both directions simultaneously)
```

### **5. Token Management**

A token is used to control access to certain operations.

It prevents both communicating parties from performing conflicting operations simultaneously.

Example: Only the system holding a particular token can perform a specific shared operation.

### **6. Synchronization**

Introduces checkpoints during data transfer so that communication can resume from a suitable point after a failure.

### **7. Activity Management**

Divides communication into logical activities or units of work and helps manage their progress.

## **4.2 Session Layer – Synchronization Example**

Suppose a system is transferring a file containing 1,000 pages.

It creates checkpoints after every 100 pages.

```
Pages 1–100       → Checkpoint 1
Pages 101–200     → Checkpoint 2
Pages 201–300     → Checkpoint 3
Pages 301–400     → Checkpoint 4
       |
       v
     Failure
       |
       v
Resume from last checkpoint
```

This avoids restarting the entire transfer from the beginning.

## **4.3 Important Design Issues**

|Design Issue|Explanation|
|---|---|
|Session establishment|Starts communication|
|Dialog control|Manages communication direction|
|Token management|Controls access to operations|
|Synchronization|Creates checkpoints|
|Activity management|Manages logical activities|
|Session release|Ends the session|
|Recovery|Supports restarting from a checkpoint|

# **5. REMOTE PROCEDURE CALL (RPC)**

## **5.1 Definition**

**Remote Procedure Call (RPC) is a communication mechanism that allows a program on one computer to execute a procedure on another computer as if it were a local procedure call.**

It hides many low-level network communication details from the programmer.

### **Example**

Suppose Computer A wants to calculate the sum of two numbers using a function located on Computer B.

The client calls:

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
       ┌───────────────────┐
       │ Client Application│
       └─────────┬─────────┘
                 |
                 v
       ┌───────────────────┐
       │   Client Stub     │
       └─────────┬─────────┘
                 |
           Marshalling
                 |
                 v
       ┌───────────────────┐
       │ Network / Transport│
       └─────────┬─────────┘
                 |
                 v
       ┌───────────────────┐
       │   Server Stub     │
       └─────────┬─────────┘
                 |
          Unmarshalling
                 |
                 v
       ┌───────────────────┐
       │ Server Procedure  │
       └───────────────────┘
```

## **5.3 Working of RPC**

1. The client application calls a remote procedure.
    
2. The client stub receives the procedure call and parameters.
    
3. **Marshalling** converts parameters into a format suitable for transmission.
    
4. The request is sent through the network.
    
5. The server stub receives the request.
    
6. **Unmarshalling** reconstructs the original parameters.
    
7. The server procedure executes the requested operation.
    
8. The result is converted into a transferable format and sent back.
    
9. The client stub returns the result to the client application.
    

## **5.4 Important RPC Terms**

**Client Stub:** Acts as a local representative of the remote procedure on the client side.

**Server Stub:** Receives remote requests and passes the parameters to the actual server procedure.

**Marshalling:** Converting parameters and data into a transferable representation.

**Unmarshalling:** Reconstructing the original parameters and data from the received representation.

**Binding:** Identifying and locating the remote service.

### **Advantages of RPC**

1. Simplifies distributed programming.
    
2. Hides low-level network communication.
    
3. Enables communication between different computers.
    
4. Supports modular programming and code reuse.
    

### **Disadvantages of RPC**

1. Remote calls are slower than local function calls.
    
2. Network failures can interrupt communication.
    
3. Data-format differences can create compatibility issues.
    
4. Timeouts and duplicate requests are difficult to handle.
    
5. Requires appropriate authentication and security.
    

### **Important limitation**

A timeout does not necessarily mean the remote operation failed. The server may have completed the operation but its reply may have been lost.

Therefore, RPC systems need suitable retry and duplicate-request handling mechanisms.

**Exam note:** RPC is commonly taught with the Session Layer in networking courses, although practical RPC implementations are generally application-level mechanisms.

RFC Editor

# **6. PRESENTATION LAYER – DESIGN ISSUES**

## **6.1 Definition**

The **Presentation Layer is Layer 6 of the OSI model**. It is responsible for translating, formatting, compressing and encrypting data so that the receiving system can understand and process it correctly.

It acts as a translator between different data representations.

### **Main Functions / Design Issues**

**1. Data Translation**

Converts data between different formats or representations.

Example: Converting character encoding between ASCII and Unicode.

**2. Data Formatting**

Ensures that data is represented in a format understood by the receiving system.

Example: Converting between different data representations or byte orders.

**3. Data Compression**

Reduces the size of data to save storage space and transmission bandwidth.

**4. Data Encryption**

Converts readable data into an unreadable form to protect it from unauthorized access.

**5. Data Decryption**

Converts encrypted data back into its original readable form.

### **Diagram**

```
           SENDER
              |
              v
        Original Data
              |
              v
       PRESENTATION
           LAYER
              |
      ┌───────┼────────┐
      v       v        v
  Translation Compression Encryption
      |       |        |
      └───────┼────────┘
              |
              v
           NETWORK
              |
              v
           RECEIVER
              |
              v
       PRESENTATION
           LAYER
              |
      ┌───────┼────────┐
      v       v        v
  Translation Decompression Decryption
              |
              v
        Original Data
```

### **Additional terminology: Syntax and Transfer Representation**

The Presentation Layer may also deal with the difference between:

- **Abstract syntax:** The logical structure and meaning of information.
    
- **Transfer syntax:** The actual representation used to encode information for communication.
    

For example, the same number may be represented differently by different computer systems.

# **7. DATA COMPRESSION TECHNIQUES**

## **7.1 Definition**

**Data compression is the process of reducing the size of data by representing information more efficiently or removing unnecessary redundancy.**

It reduces:

- Storage requirements.
    
- Transmission time.
    
- Network bandwidth usage.
    

### **Types of Data Compression**

```
              DATA COMPRESSION
                     |
            ┌────────┴────────┐
            v                 v
         LOSSLESS           LOSSY
       COMPRESSION       COMPRESSION
```

## **7.2 Lossless Compression**

### **Definition**

**Lossless compression reduces data size without losing any original information. The original data can be reconstructed exactly after decompression.**

### **Important Techniques**

#### **A. Run-Length Encoding (RLE)**

RLE replaces consecutive repeated symbols with a symbol and its repetition count.

Example:

```
Original:
AAAAABBBCC

Compressed:
5A3B2C
```

Instead of storing every repeated character individually, the technique stores its count and value.

**Advantages:**

- Simple to implement.
    
- Useful when data contains long sequences of repeated values.
    

**Disadvantage:**

- May not reduce size when data has very little repetition.

#### **B. Huffman Coding**

Huffman coding assigns shorter binary codes to frequently occurring symbols and longer codes to less frequent symbols.

### **Working Steps**

1. Calculate the frequency of each symbol.
    
2. Create individual nodes for each symbol.
    
3. Select the two nodes having the lowest frequencies.
    
4. Combine them into a new node whose frequency is their sum.
    
5. Repeat until a single tree remains.
    
6. Assign binary codes by traversing the tree.
    

Example:

```
Character     Frequency
    A              5
    B              2
    C              1
```

One possible Huffman tree:

```
             (8)
            /   \
         A(5)   (3)
               /   \
             B(2)  C(1)
```

Possible codes:

|Character|Huffman Code|
|---|---|
|A|0|
|B|10|
|C|11|

The most frequent character receives the shortest code.

**Advantages:**

- Lossless compression.
    
- Efficient for data with unequal symbol frequencies.
    
- Produces prefix-free codes.
    

**Disadvantage:**

- Requires frequency information and code-tree representation.

#### **C. LZW (Lempel-Ziv-Welch)**

LZW is a dictionary-based lossless compression technique.

**Working:**

1. Starts with an initial dictionary of symbols.
    
2. Finds repeated sequences in the input.
    
3. Adds new sequences to the dictionary.
    
4. Replaces repeated sequences with dictionary codes.
    
5. The receiver reconstructs the original data using the same dictionary-building process.
    

**Advantage:** Useful for compressing data containing repeated patterns.

**Example:** GIF images traditionally use LZW compression.

## **7.3 Lossy Compression**

### **Definition**

**Lossy compression reduces data size by permanently removing some information that is considered less important or less noticeable.**

The original data cannot be recovered exactly after decompression.

### **Important Techniques**

**A. JPEG**

- Commonly used for digital photographs.
    
- Uses transform-based image compression and quantization.
    
- Removes information that may be less noticeable to the human eye.
    

**B. MPEG**

- Used for video compression.
    
- Reduces spatial and temporal redundancy.
    
- Helps reduce the size of video files.
    

**C. MP3**

- Used for audio compression.
    
- Uses perceptual audio coding.
    
- Removes audio information that is less perceptible to human hearing.
    

### **Advantages**

- Produces smaller files.
    
- Saves storage space.
    
- Reduces transmission bandwidth.
    
- Useful for multimedia applications.
    

### **Disadvantages**

- Some original information is permanently lost.
    
- Quality may decrease.
    
- Repeated compression can further reduce quality.
    

## **7.4 Lossless vs Lossy Compression**

Important examination comparison

|Lossless Compression|Lossy Compression|
|---|---|
|No information is lost|Some information is permanently lost|
|Original data recovered exactly|Original data cannot be recovered exactly|
|Usually lower compression for the same content|Often achieves higher compression|
|Used for text and important files|Used for images, audio and video|
|Examples: ZIP, PNG, Huffman|Examples: JPEG, MP3, MPEG|

## **7.5 Compression Numericals**

Two important formulas are:

**1. Compression Ratio**

\[ \boxed{CR=\frac{\text{Original Size}}{\text{Compressed Size}}} \]

**2. Percentage Space Saved**

\[ \boxed{ \text{Saving \%}= \frac{\text{Original Size}-\text{Compressed Size}} {\text{Original Size}}\times100 } \]

### **Solved Example**

A file has an original size of 1000 KB. After compression, its size becomes 400 KB. Calculate the compression ratio and percentage of space saved.

**Step 1: Compression Ratio**

\[ CR=\frac{1000}{400} \]

\[ \boxed{CR=2.5:1} \]

**Step 2: Space Saved**

\[ =\frac{1000-400}{1000}\times100 \]

\[ =\frac{600}{1000}\times100 \]

\[ \boxed{60\%} \]

Final Answer

- Compression ratio = 2.5:1
    
- Space saved = 60%
    

### **Important RLE Example**

Original data:

```
AAAAAAAA BBBB CC
```

Compressed representation:

```
8A 4B 2C
```

Original symbols = 14.

Compressed representation contains 6 symbols, assuming each count and character is stored as one symbol.

\[ CR=\frac{14}{6}=2.33:1 \]

This is an illustrative symbol-count calculation; actual byte compression also depends on how the counts are encoded.

# **8. CRYPTOGRAPHY**

## **8.1 Definition**

**Cryptography is the technique of protecting information by converting readable data into a form that unauthorized persons cannot understand.**

It is used to secure information during storage and transmission.

## **8.2 Important Terminology**

|Term|Meaning|
|---|---|
|Plaintext|Original readable message|
|Ciphertext|Encrypted unreadable message|
|Encryption|Converting plaintext into ciphertext|
|Decryption|Converting ciphertext into plaintext|
|Key|Information used by an encryption/decryption algorithm|
|Cipher|Algorithm used for encryption and decryption|

### **Basic Working**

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

## **8.3 Objectives of Cryptography**

**1. Confidentiality**

Ensures that only authorized persons can read information.

**2. Integrity**

Helps ensure that information has not been modified without authorization.

**3. Authentication**

Verifies the identity of communicating parties.

**4. Non-repudiation**

Provides evidence supporting the origin or approval of a digital message, commonly through digital signatures.

## **8.4 Types of Cryptography**

The two main encryption approaches are:

1. Symmetric-Key Cryptography
    
2. Asymmetric-Key Cryptography
    

### **A. Symmetric-Key Cryptography**

**Definition:** Symmetric-key cryptography is an encryption technique in which the same shared secret key is used for encryption and decryption.

### **Diagram**

```
         SENDER
            |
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
         NETWORK
            |
            v
        Decryption
            |
       Same Secret Key
            |
            v
         Plaintext
         RECEIVER
```

### **Examples**

- AES (Advanced Encryption Standard).
    
- DES (Data Encryption Standard).
    

AES is widely used today. DES is an older algorithm and is not considered secure for modern applications.

### **Advantages**

1. Fast encryption and decryption.
    
2. Suitable for large amounts of data.
    
3. Relatively low computational overhead.
    

### **Disadvantages**

1. The secret key must be shared securely.
    
2. Key distribution is difficult.
    
3. Key management becomes complicated when many users communicate.
    

### **B. Asymmetric-Key Cryptography**

**Definition:** Asymmetric-key cryptography uses two mathematically related keys: a public key and a private key.

- Public Key: Can be shared openly.
    
- Private Key: Must be kept secret.
    

For confidentiality, the sender encrypts using the receiver's public key, and the receiver decrypts using their private key.

### **Diagram**

```
          SENDER
             |
          Plaintext
             |
             v
       Encryption
             |
       Receiver's
        Public Key
             |
             v
         Ciphertext
             |
          NETWORK
             |
             v
         Decryption
             |
       Receiver's
        Private Key
             |
             v
          Plaintext
          RECEIVER
```

### **Examples**

- RSA.
    
- ECC-based cryptography.
    

### **Advantages**

1. Public key can be distributed openly.
    
2. Supports digital signatures.
    
3. Useful for authentication and secure key establishment.
    

### **Disadvantages**

1. Generally slower than symmetric encryption.
    
2. Requires more computational resources.
    
3. Public keys must be authenticated to prevent impersonation.
    

## **8.5 Symmetric vs Asymmetric Cryptography**

|Symmetric Cryptography|Asymmetric Cryptography|
|---|---|
|Uses one shared secret key|Uses public and private keys|
|Same key for encryption and decryption|Different related keys|
|Faster|Generally slower|
|Key distribution is challenging|Public key can be shared openly|
|Suitable for bulk data encryption|Useful for authentication and key establishment|
|Example: AES|Example: RSA|

## **8.6 Classical Cryptography Techniques**

Classical encryption methods are commonly divided into two categories.

### **A. Substitution Technique**

In substitution, each plaintext character is replaced by another character or symbol.

**Example: Caesar Cipher**

Each letter is shifted by a fixed number of positions.

For a shift of 3:

```
Plaintext:   HELLO
Ciphertext:  KHOOR
```

Formula:

\[ E(x)=(x+k)\bmod26 \]

\[ D(x)=(x-k)\bmod26 \]

Where:

- \(x\) = numerical position of the letter.
    
- \(k\) = shift key.
    

**Solved example:**

Encrypt CAT using a shift of 3.

```
C → F
A → D
T → W
```

Answer:

\[ \boxed{FDW} \]

### **B. Transposition Technique**

In transposition, the original characters are not replaced. Instead, their positions are rearranged according to a particular rule or key.

Example:

```
Original:   ABCDE
Rearranged: CADBE
```

The receiver applies the reverse rearrangement to recover the original message.

### **Substitution vs Transposition**

|Substitution|Transposition|
|---|---|
|Replaces characters|Rearranges characters|
|Character identity changes|Character identity remains unchanged|
|Example: Caesar cipher|Example: Rail Fence cipher|

## **8.7 Hashing**

**Hashing is a process that converts input data into a fixed-length hash value using a hash function.**

Examples:

- SHA-256.
    
- SHA-3.
    

### **Characteristics**

- Produces a fixed-length output for a given algorithm.
    
- Designed to be one-way in practical use.
    
- Small changes in input produce significantly different hash values.
    
- Used for integrity checking and secure password-storage systems when combined with suitable password-hashing methods.
    

**Important:** Hashing is not encryption. A hash is not decrypted to recover the original message.

## **8.8 Digital Signature**

A **digital signature** is a cryptographic mechanism used to verify the authenticity and integrity of digital information.

### **Working**

1. Sender creates a hash of the message.
    
2. Sender signs the hash using their private key.
    
3. Receiver verifies the signature using the sender's public key.
    
4. Receiver compares the verified result with a newly calculated message hash.
    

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

### **Uses**

- Authentication.
    
- Integrity verification.
    
- Supporting non-repudiation.
    

## **8.9 Hybrid Cryptography**

Modern secure communication commonly combines symmetric and asymmetric cryptography.

- Asymmetric cryptography helps authenticate parties and establish cryptographic keys.
    
- Symmetric cryptography encrypts the actual communication data efficiently.
    

This combination is called **hybrid cryptography** and is used in TLS-based secure communication.

# **9. TCP – WINDOW MANAGEMENT**

Priority 1 · Prepare thoroughly

## **9.1 Definition**

**TCP Window Management is a mechanism used by TCP to control the amount of data that can be transmitted before receiving acknowledgements.**

It uses a **sliding window mechanism** to provide flow control and improve communication efficiency.

TCP is byte-oriented, so its window is measured in bytes rather than in complete segments.

## **9.2 Why is Window Management Required?**

Without proper window management:

- A fast sender may overwhelm a slow receiver.
    
- Receiver buffers may become full.
    
- Data may be discarded due to buffer overflow.
    
- Network communication becomes inefficient.
    

Window management allows the sender to transmit data according to the receiver's available buffer capacity and network congestion conditions.

## **9.3 Sliding Window Concept**

Suppose the sender is allowed to transmit four units of data before needing further acknowledgement.

```
Sequence Numbers:

 1    2    3    4    5    6    7
 ┌────────────────┐
 │ 1  2  3  4     │
 └────────────────┘
     Sender Window
```

The sender can transmit units 1, 2, 3 and 4.

When acknowledgement for unit 1 arrives, the window moves forward.

```
 1    2    3    4    5    6    7
      ┌────────────────┐
      │ 2  3  4  5     │
      └────────────────┘
          New Window
```

Now the sender can transmit unit 5.

This movement is called **sliding of the window**.

## **9.4 Working of TCP Window Management**

1. The sender transmits data to the receiver.
    
2. The receiver accepts the data and sends an acknowledgement.
    
3. The receiver advertises its available buffer space using the TCP Window field.
    
4. The sender checks the available window before transmitting additional data.
    
5. As acknowledgements arrive, the sending window advances.
    
6. The process continues until the complete data is transmitted.
    

### **Diagram**

```
          SENDER                  RECEIVER
             |                        |
             |------ Data ----------->|
             |                        |
             |<---- ACK + Window -----|
             |                        |
             |------ More Data ------>|
             |                        |
             |<---- ACK + Window -----|
             |                        |
             v                        v
         Window Slides          Buffer Updated
```

## **9.5 Important TCP Window Terms**

### **A. Sender Window**

The sender window represents the range of sequence-numbered bytes that the sender is currently permitted to transmit without waiting for further acknowledgement.

### **B. Receiver Window (rwnd)**

Receiver Window represents the amount of buffer space the receiver advertises as available.

It is used for **flow control**.

### **C. Congestion Window (cwnd)**

Congestion Window represents the amount of outstanding data the sender is allowed to have in the network according to congestion-control rules.

It is used for **congestion control**.

### **D. Acknowledgement Number**

TCP uses cumulative acknowledgements.

The acknowledgement number generally identifies the **next byte expected** by the receiver.

Example:

```
Received bytes: 1000–1999

ACK Number = 2000
```

It means the receiver has received all bytes up to 1999 in order and expects byte 2000 next.

## **9.6 Receiver Window and Congestion Window**

This is a very important concept.

TCP considers two window limits:

**1. Receiver Window (rwnd):** Protects the receiver from buffer overflow.

**2. Congestion Window (cwnd):** Controls the amount of data outstanding according to network congestion.

The effective transmission window is:

\[ \boxed{W=\min(rwnd,cwnd)} \]

Where:

- \(W\) = effective window.
    
- \(rwnd\) = receiver-advertised window.
    
- \(cwnd\) = congestion window.
    

The sender must respect both limits.

### **Example**

Suppose:

\[ rwnd=5000\text{ bytes} \]

\[ cwnd=8000\text{ bytes} \]

Then:

\[ W=\min(5000,8000) \]

\[ \boxed{W=5000\text{ bytes}} \]

Therefore, the effective maximum outstanding data is 5000 bytes.

## **9.7 TCP Window Size Field**

The TCP header contains a **16-bit Window Size field**.

Without window scaling, its maximum advertised value is:

\[ 2^{16}-1=65,535\text{ bytes} \]

This limits the advertised receive window to approximately 64 KB.

For high-bandwidth, high-delay networks, this can restrict throughput.

### **Window Scaling**

TCP uses the Window Scale option to support larger receive windows.

The effective receive window is calculated as:

\[ \boxed{\text{Actual Window}=\text{Window Field}\times2^n} \]

Where \(n\) is the negotiated scaling factor exponent.

Important points:

- Window scaling must be negotiated during the TCP connection establishment.
    
- Both endpoints must support and negotiate the option.
    
- The maximum scaling shift is 14.
    
- It allows a receive window approaching 1 GiB (strictly below \(2^{30}\) bytes).
    

RFC Editor+1

### **Solved Example – Window Scaling**

Suppose:

- Advertised Window Field = 10,000 bytes.
    
- Scaling exponent = 3.
    

Then:

\[ W=10000\times2^3 \]

\[ W=10000\times8 \]

\[ \boxed{W=80,000\text{ bytes}} \]

## **9.8 Zero Window**

A **zero window** occurs when the receiver has no available buffer space and advertises a receive window of zero.

### **Working**

```
       SENDER                  RECEIVER
          |                       |
          |------ DATA ---------->|
          |                       |
          |<--- ACK + Window 0 ---|
          |                       |
          |   STOP NORMAL DATA    |
          |                       |
          |   Window Probe ------>|
          |                       |
          |<--- ACK + Window -----|
          |                       |
          |    Resume Sending     |
```

The sender temporarily stops normal data transmission.

It periodically sends a small window probe to discover when buffer space becomes available.

The receiver must continue responding appropriately, even when advertising a zero window.

This mechanism prevents the connection from remaining permanently blocked because a window-update notification was missed.

RFC Editor

## **9.9 Silly Window Syndrome (SWS)**

### **Definition**

Silly Window Syndrome is a condition in which very small amounts of data or very small window updates cause inefficient TCP transmissions.

It results in excessive protocol overhead and poor performance.

### **Causes**

1. Sender sends very small data segments.
    
2. Receiver advertises very small increases in its available buffer.
    
3. Too many small packets are transmitted.
    
4. Network resources are wasted on headers instead of useful data.
    

### **Solutions**

**A. Nagle's Algorithm (Sender Side)**

It reduces the transmission of very small segments.

Working:

- If previously transmitted data is still unacknowledged, new small data is buffered.
    
- It is sent when the outstanding data is acknowledged or enough data is available to form a full-sized segment.
    

**B. Clark's Solution (Receiver Side)**

The receiver avoids advertising very small increases in its receive window.

It waits until a sufficiently large amount of buffer space becomes available before advertising a larger window.

### **Nagle vs Clark's Solution**

|Nagle's Algorithm|Clark's Solution|
|---|---|
|Works at sender side|Works at receiver side|
|Combines small outgoing data|Avoids advertising tiny window increases|
|Reduces small segments|Prevents small window updates|
|Controls outgoing transmissions|Controls receiver window advertisement|

These are complementary techniques for avoiding Silly Window Syndrome.

RFC Editor+1

## **9.10 Advantages of TCP Window Management**

1. Provides flow control.
    
2. Prevents receiver-buffer overflow.
    
3. Allows multiple bytes to be transmitted without waiting for every acknowledgement.
    
4. Improves network utilization.
    
5. Supports efficient communication over high-delay links.
    

# **10. IMPORTANT COMPARISONS FOR EXAM**

## **A. Transport Layer vs Session Layer**

|Transport Layer|Session Layer|
|---|---|
|OSI Layer 4|OSI Layer 5|
|Process-to-process delivery|Session management|
|Uses port numbers|Manages logical sessions|
|Segmentation and reassembly|Dialog control and synchronization|
|Flow and error control|Token management|

## **B. Session Layer vs Presentation Layer**

|Session Layer|Presentation Layer|
|---|---|
|OSI Layer 5|OSI Layer 6|
|Establishes and manages sessions|Translates and formats data|
|Dialog control|Data compression|
|Token management|Encryption/decryption|
|Synchronization|Data representation|

## **C. Lossless vs Lossy Compression**

|Lossless|Lossy|
|---|---|
|No information is lost|Some information is lost|
|Original recovered exactly|Original cannot be recovered exactly|
|ZIP, PNG, Huffman|JPEG, MP3, MPEG|
|Useful for text and important files|Useful for multimedia|

## **D. Symmetric vs Asymmetric Cryptography**

|Symmetric|Asymmetric|
|---|---|
|Same secret key|Public/private key pair|
|Faster|Generally slower|
|Key sharing is difficult|Public key can be shared|
|AES|RSA|

## **E. Flow Control vs Congestion Control**

|Flow Control|Congestion Control|
|---|---|
|Protects receiver|Protects network|
|Concerned with receiver buffer capacity|Concerned with network traffic and capacity|
|Uses receiver window (rwnd)|Uses congestion window (cwnd) in TCP|

## **F. Receiver Window vs Congestion Window**

|Receiver Window (rwnd)|Congestion Window (cwnd)|
|---|---|
|Advertised by receiver|Maintained by sender|
|Depends on receiver buffer space|Depends on network congestion|
|Provides flow control|Provides congestion control|
|Limits data accepted by receiver|Limits outstanding data allowed by sender|

# **11. IMPORTANT QUESTIONS FOR UNIVERSITY EXAM**

These questions are prioritised according to the syllabus coverage and the amount of explanatory material available for answers. They are not predictions of guaranteed questions.

## **Priority 1 – Long-Answer Questions (5–10 Marks)**

1. Explain the Transport Layer and discuss its major design issues.
    
2. Explain TCP connection establishment using the three-way handshake with a diagram.
    
3. Explain TCP connection termination using the four-way handshake.
    
4. Explain the Session Layer and its design issues.
    
5. Define RPC and explain its architecture and working with a suitable diagram.
    
6. Explain lossless and lossy compression techniques with examples.
    
7. Explain cryptography and differentiate symmetric and asymmetric encryption.
    
8. Explain TCP window management and the sliding-window mechanism with a diagram.
    
9. Explain receiver window, congestion window and zero-window operation.
    
10. Explain Silly Window Syndrome and its solutions.
    

## **Priority 2 – Short-Answer Questions (2–3 Marks)**

1. Define Transport Layer.
    
2. What is process-to-process delivery?
    
3. What is multiplexing and demultiplexing?
    
4. What is a three-way handshake?
    
5. What is TCP connection termination?
    
6. Define Session Layer.
    
7. What is dialog control?
    
8. What is token management?
    
9. What is synchronization in the Session Layer?
    
10. Define RPC.
    
11. What are client stub and server stub?
    
12. Define marshalling and unmarshalling.
    
13. What is Presentation Layer?
    
14. Define data compression.
    
15. Differentiate lossless and lossy compression.
    
16. What is Huffman coding?
    
17. What is Run-Length Encoding?
    
18. Define cryptography.
    
19. What is plaintext and ciphertext?
    
20. What is a digital signature?
    
21. What is a TCP sliding window?
    
22. What is receiver window?
    
23. What is congestion window?
    
24. What is a zero window?
    
25. What is Silly Window Syndrome?
    

## **Priority 3 – Additional Questions**

1. Differentiate TCP and UDP.
    
2. Explain Nagle's algorithm.
    
3. Explain Clark's solution.
    
4. What is the TIME-WAIT state?
    
5. Explain the Caesar cipher.
    
6. Differentiate substitution and transposition.
    
7. What is hashing?
    
8. What is hybrid cryptography?
    
9. Explain TCP window scaling.
    
10. What is the purpose of a persist timer?
    

# **12. IMPORTANT NUMERICAL QUESTIONS**

The unit has fewer conventional numerical problems than some other units, but prepare the following.

## **Numerical 1: Compression Ratio**

A file of 2000 KB is compressed to 500 KB. Find the compression ratio.

Formula:

\[ CR=\frac{\text{Original Size}}{\text{Compressed Size}} \]

Solution:

\[ CR=\frac{2000}{500} \]

\[ \boxed{CR=4:1} \]

## **Numerical 2: Percentage Space Saved**

Original size = 2000 KB.

Compressed size = 500 KB.

\[ Saving=\frac{2000-500}{2000}\times100 \]

\[ \boxed{75\%} \]

## **Numerical 3: TCP Effective Window**

Given:

\[ rwnd=12000\text{ bytes} \]

\[ cwnd=8000\text{ bytes} \]

Find the effective window.

\[ W=\min(rwnd,cwnd) \]

\[ W=\min(12000,8000) \]

\[ \boxed{8000\text{ bytes}} \]

## **Numerical 4: Bandwidth-Delay Product**

The bandwidth-delay product (BDP) estimates how much data must be in transit to keep a link fully utilized.

Formula:

\[ \boxed{BDP=Bandwidth\times RTT} \]

Remember to convert units correctly.

**Example:**

Bandwidth = 10 Mbps.

Round Trip Time (RTT) = 100 ms.

Convert:

\[ 10\ Mbps=10,000,000\ bits/sec \]

\[ 100\ ms=0.1\ sec \]

Therefore:

\[ BDP=10,000,000\times0.1 \]

\[ BDP=1,000,000\ bits \]

Converting into bytes:

\[ \frac{1,000,000}{8}=125,000\ bytes \]

\[ \boxed{BDP=125,000\ bytes} \]

**Meaning:** Approximately 125,000 bytes need to be in transit to fully utilize the 10 Mbps link under these assumptions.

## **Numerical 5: Caesar Cipher**

Encrypt the word `HELLO` using a shift of 3.

```
H → K
E → H
L → O
L → O
O → R
```

Answer:

\[ \boxed{KHOOR} \]

# **13. IMPORTANT DIAGRAMS TO PRACTISE**

These diagrams are particularly useful for writing structured long answers.

**1. TCP Three-Way Handshake**

```
Client                 Server
  |------ SYN ---------->|
  |<---- SYN + ACK ------|
  |------ ACK ---------->|
  |                      |
  | Connection Ready     |
```

**2. TCP Four-Way Termination**

```
Client                 Server
  |------ FIN ---------->|
  |<----- ACK ------------|
  |<----- FIN ------------|
  |------ ACK ---------->|
```

**3. RPC Architecture**

```
Client Application
       |
  Client Stub
       |
  Marshalling
       |
    Network
       |
  Server Stub
       |
 Unmarshalling
       |
Server Procedure
```

**4. Compression**

```
Original Data
     |
 Compression
     |
Compressed Data
     |
 Transmission
     |
Decompression
     |
Original Data
```

**5. Cryptography**

```
Plaintext
    |
Encryption + Key
    |
Ciphertext
    |
 Network
    |
Decryption + Key
    |
Plaintext
```

**6. TCP Sliding Window**

```
1   2   3   4   5   6   7
┌───────────────┐
│ 1  2  3  4    │
└───────────────┘

After ACK 1:

1   2   3   4   5   6   7
    ┌───────────────┐
    │ 2  3  4  5    │
    └───────────────┘
```

# **14. LAST-MINUTE REVISION SHEET**

## **A. Important Definitions**

|Term|Definition|
|---|---|
|Transport Layer|Provides process-to-process communication.|
|Connection Management|Establishes, maintains and terminates connections.|
|Three-Way Handshake|TCP connection establishment using SYN, SYN-ACK and ACK.|
|Four-Way Termination|Normal TCP connection release using FIN and ACK exchanges.|
|Session Layer|Establishes, manages and terminates communication sessions.|
|Dialog Control|Controls the direction of communication.|
|Token Management|Controls access to specific shared operations.|
|RPC|Allows a program to execute a procedure on a remote computer.|
|Marshalling|Converts parameters into a transferable representation.|
|Unmarshalling|Reconstructs received parameters.|
|Presentation Layer|Handles data representation, translation, compression and encryption.|
|Data Compression|Reduces the size of data.|
|Lossless Compression|Compresses data without information loss.|
|Lossy Compression|Removes some information permanently.|
|Cryptography|Protects data through cryptographic techniques.|
|Encryption|Converts plaintext into ciphertext.|
|Decryption|Converts ciphertext into plaintext.|
|TCP Window Management|Controls the amount of data transmitted before acknowledgement.|

## **B. Important Facts and Values**

|Item|Value|
|---|---|
|Transport Layer|Layer 4|
|Session Layer|Layer 5|
|Presentation Layer|Layer 6|
|TCP connection establishment|Three-way handshake|
|TCP graceful termination|Normally four segments|
|TCP sequence number|32 bits|
|TCP acknowledgement number|32 bits|
|TCP Window field|16 bits|
|Maximum unscaled advertised window|65,535 bytes|
|Maximum window-scale shift|14|
|TCP minimum header size|20 bytes|
|TCP maximum header size|60 bytes|
|TIME-WAIT|Traditionally 2MSL|

## **C. Important Full Forms**

|Full Form|Abbreviation|
|---|---|
|Transmission Control Protocol|TCP|
|User Datagram Protocol|UDP|
|Remote Procedure Call|RPC|
|Run-Length Encoding|RLE|
|Advanced Encryption Standard|AES|
|Data Encryption Standard|DES|
|Rivest–Shamir–Adleman|RSA|
|Secure Hash Algorithm|SHA|
|Round Trip Time|RTT|
|Maximum Segment Size|MSS|
|Receiver Window|rwnd|
|Congestion Window|cwnd|

## **D. Important Formulas**

**1. Compression Ratio**

\[ CR=\frac{Original\ Size}{Compressed\ Size} \]

**2. Percentage Space Saved**

\[ Saving\%=\frac{Original-Compressed}{Original}\times100 \]

**3. Effective TCP Window**

\[ \boxed{W=\min(rwnd,cwnd)} \]

**4. Bandwidth-Delay Product**

\[ \boxed{BDP=Bandwidth\times RTT} \]

**5. Scaled TCP Receive Window**

\[ \boxed{Actual\ Window=Window\ Field\times2^n} \]

**6. Caesar Cipher**

\[ E(x)=(x+k)\bmod26 \]

\[ D(x)=(x-k)\bmod26 \]

## **E. Important Algorithms and Classifications**

|Topic|Types / Algorithms|
|---|---|
|Transport protocols|TCP, UDP|
|Connection establishment|Three-way handshake|
|Connection termination|FIN/ACK exchange|
|Data compression|Lossless, Lossy|
|Lossless methods|RLE, Huffman, LZW|
|Lossy methods|JPEG, MP3, MPEG|
|Cryptography|Symmetric, Asymmetric|
|Classical encryption|Substitution, Transposition|
|TCP window management|Sliding window, Window scaling|
|SWS prevention|Nagle's algorithm, Clark's solution|

## **15. FINAL STUDY PLAN**

Since your examination is today, use this order to cover the unit efficiently:

## **Study checklist**

0 of 10 completed

**0****%**

TCP three-way handshake and four-way termination

High priority

TCP sliding window, rwnd, cwnd and zero window

High priority

RPC architecture and working

High priority

Lossless and lossy compression with algorithms

High priority

Cryptography – symmetric and asymmetric

High priority

Transport Layer design issues

Important

Session Layer design issues

Important

Presentation Layer design issues

Important

Nagle, Clark and Silly Window Syndrome

Revision

Numericals and important diagrams

Revision

**My final recommendation:** Do not spend equal time on every subtopic. First master the TCP handshake diagrams, TCP window management, RPC architecture, data compression and cryptography. Then revise all three layers' design issues. Practise the formulas and diagrams once without looking at the notes.

One important conceptual distinction to remember: **Transport Layer manages end-to-end data delivery, Session Layer manages communication sessions, and Presentation Layer manages how data is represented.**

This completes all the topics in your Unit 4 syllabus.