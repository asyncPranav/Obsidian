# **UNIT 04 – TRANSPORT, SESSION & PRESENTATION LAYERS**

Computer Networks · University Examination Notes · 7 Hours

Obsidian-compatible Markdown · Exam-focused · Complete syllabus coverage

**Tags:** `#computer-networks` `#unit-04` `#transport-layer` `#session-layer` `#presentation-layer` `#exam-notes`

# **1. EXAMINATION PRIORITY**

Prepare topics according to their conceptual importance and potential for long-answer questions. These are study priorities, not predictions of guaranteed questions.

## **Priority 1 – Very Important**

|Topic|What to prepare|
|---|---|
|TCP Connection Management|Three-way handshake, four-way termination, diagrams|
|TCP Window Management|Sliding window, rwnd, cwnd, zero window, window scaling|
|Remote Procedure Call (RPC)|Architecture, stubs, marshalling, working|
|Data Compression|Lossless, lossy, RLE, Huffman, LZW|
|Cryptography|Encryption, decryption, symmetric and asymmetric techniques|

## **Priority 2 – Important**

|Topic|What to prepare|
|---|---|
|Transport Layer Design Issues|Addressing, buffering, flow control, error control, multiplexing|
|Session Layer Design Issues|Dialog control, token management, synchronization|
|Presentation Layer Design Issues|Translation, formatting, compression, encryption|
|TCP Window Control|Flow control, receiver window and congestion window|

## **Priority 3 – Additional**

- TCP vs UDP.
    
- TIME-WAIT state and connection release.
    
- RPC marshalling and unmarshalling.
    
- Classical cryptography: substitution and transposition.
    
- Caesar cipher.
    
- Hashing and digital signatures.
    
- Nagle's algorithm and Clark's solution.
    
- Silly Window Syndrome.
    
- TCP persist timer.
    

## **Important diagrams to practise**

1. TCP three-way handshake.
    
2. TCP four-way connection termination.
    
3. RPC architecture.
    
4. Lossless and lossy compression.
    
5. Encryption and decryption.
    
6. TCP sliding-window mechanism.
    
7. TCP zero-window operation.
    

## **Important comparisons**

- TCP vs UDP.
    
- Transport Layer vs Session Layer.
    
- Lossless vs Lossy Compression.
    
- Symmetric vs Asymmetric Cryptography.
    
- Receiver Window vs Congestion Window.
    
- TCP connection establishment vs termination.
    

## **Important numericals**

- Compression ratio.
    
- Percentage of space saved.
    
- Run-Length Encoding.
    
- Huffman coding.
    
- Caesar cipher.
    
- TCP effective window size.
    
- Bandwidth-Delay Product (BDP).
    

# **2. TRANSPORT LAYER**

## **2.1 Definition**

The **Transport Layer is Layer 4 of the OSI model**. It provides end-to-end, process-to-process communication between applications running on different computers.

It is responsible for delivering data to the correct application and provides services such as segmentation, reassembly, flow control and error control.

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

## **2.2 Functions of Transport Layer**

1. **Process-to-process delivery:** Delivers data to the correct application using port numbers.
    
2. **Segmentation and reassembly:** Divides large data into smaller segments and reconstructs the original data at the receiver.
    
3. **Connection control:** Establishes, maintains and terminates connections in connection-oriented communication.
    
4. **Flow control:** Prevents a fast sender from overwhelming a slow receiver.
    
5. **Error control:** Handles lost, damaged and duplicate segments using acknowledgements, sequence numbers and retransmissions.
    
6. **Multiplexing and demultiplexing:** Allows multiple applications to use transport services simultaneously.
    
7. **Congestion control:** Regulates data transmission according to network congestion conditions.
    
8. **Buffering:** Temporarily stores data before transmission or after reception.
    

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

## **2.3 Transport Layer Protocols**

The two major transport protocols are TCP and UDP.

|Feature|TCP|UDP|
|---|---|---|
|Full form|Transmission Control Protocol|User Datagram Protocol|
|Connection|Connection-oriented|Connectionless|
|Reliability|Reliable, ordered delivery|No delivery or ordering guarantee|
|Acknowledgement|Uses ACKs|No built-in TCP-style ACKs|
|Retransmission|Supported|Not provided by UDP itself|
|Flow control|Available|No built-in TCP-style flow control|
|Congestion control|Available|No built-in TCP-style congestion control|
|Overhead|Higher|Lower|
|Examples|Web connections, email, file transfer|DNS queries, real-time communication|

**Exam point:** TCP provides reliable and ordered communication, whereas UDP provides a simpler connectionless transport service.

# **3. TRANSPORT LAYER – DESIGN ISSUES**

## **3.1 Definition**

Transport Layer design issues are the important problems and requirements considered while designing transport services to provide efficient and reliable communication between application processes.

## **3.2 Major Design Issues**

### **1. Addressing**

The Transport Layer uses **port numbers** to identify application processes on a computer.

Example:

```
IP Address : Port Number

192.168.1.5 : 443
```

- IP address identifies the host/interface.
    
- Port number identifies the application endpoint.
    

### **2. Connection Establishment**

In connection-oriented communication, a logical connection must be established before data transmission.

It synchronizes sequence numbers and communication parameters.

### **3. Connection Release**

The connection must be terminated properly after communication is completed.

### **4. Flow Control**

Controls the sender's transmission rate so that the receiver is not overloaded.

### **5. Error Control**

Handles transmission problems such as:

- Lost segments.
    
- Damaged segments.
    
- Duplicate segments.
    
- Out-of-order data.
    

### **6. Multiplexing and Demultiplexing**

**Multiplexing:** Allows multiple applications to share transport services.

**Demultiplexing:** Delivers incoming data to the correct application using port information.

### **7. Buffering**

Temporarily stores data before transmission or after reception.

It helps manage differences between the speed of sending and receiving applications.

### **8. Crash Recovery**

Handles unexpected failures such as system crashes or interrupted connections.

For example, after a failure, the communicating systems must deal with uncertainty about whether previously transmitted data was received or processed.

### **Quick Revision**

|Design Issue|Purpose|
|---|---|
|Addressing|Identify applications|
|Connection establishment|Start communication|
|Connection release|Terminate communication|
|Flow control|Protect receiver|
|Error control|Handle transmission errors|
|Multiplexing|Support multiple applications|
|Buffering|Temporarily store data|
|Crash recovery|Handle failures|

# **4. CONNECTION MANAGEMENT**

## **4.1 Definition**

**Connection management is the process of establishing, maintaining and terminating a logical connection between two communicating transport-layer endpoints.**

TCP connection management mainly involves:

```
       Connection Management
                 |
        ┌────────┼────────┐
        v        v        v
    Establish  Maintain  Release
    Connection Connection Connection
```

TCP uses a three-way handshake for connection establishment and normally a four-segment exchange for graceful connection termination.

## **4.2 TCP Connection Establishment – Three-Way Handshake**

### **Definition**

A **three-way handshake** is the TCP connection-establishment process in which the client and server exchange SYN, SYN-ACK and ACK segments to establish a connection and synchronize their initial sequence numbers.

### **Diagram**

```
        CLIENT                    SERVER
           |                         |
           |                         |
           |-------- SYN ----------->|
           |                         |
           |<------ SYN + ACK -------|
           |                         |
           |-------- ACK ----------->|
           |                         |
           |                         |
           |  CONNECTION ESTABLISHED |
```

### **Three Steps**

**Step 1: SYN**

The client sends a SYN segment to request a connection.

It also sends its initial sequence number.

Example:

```
Client → Server

SYN = 1
Sequence Number = 1000
```

**Step 2: SYN + ACK**

The server responds with SYN + ACK.

It acknowledges the client's sequence number and sends its own initial sequence number.

```
Server → Client

SYN = 1
ACK = 1
Sequence Number = 5000
Acknowledgement = 1001
```

**Step 3: ACK**

The client acknowledges the server's sequence number.

```
Client → Server

ACK = 1
Acknowledgement = 5001
```

The TCP connection is now established.

> **Important:** SYN consumes one sequence-number position. This is why the acknowledgement number increases by one.

## **4.3 TCP Connection Termination – Four-Way Handshake**

### **Definition**

TCP connection termination is the process of closing the communication connection between two endpoints after data transmission is completed.

TCP generally uses four steps because each direction of communication is closed independently.

### **Diagram**

```
        CLIENT                    SERVER
           |                         |
           |                         |
           |-------- FIN ----------->|
           |                         |
           |<------- ACK ------------|
           |                         |
           |<------- FIN ------------|
           |                         |
           |-------- ACK ----------->|
           |                         |
           |   CONNECTION CLOSED     |
```

### **Four Steps**

1. **FIN:** Client sends FIN to indicate that it has finished sending data.
    
2. **ACK:** Server acknowledges the client's FIN.
    
3. **FIN:** Server sends its own FIN when it has finished sending data.
    
4. **ACK:** Client acknowledges the server's FIN.
    

The connection then completes the required TCP state transitions.

### **TIME-WAIT State**

The active closer generally enters the TIME-WAIT state before the connection is fully removed.

Its purposes are:

- To allow retransmission of the final ACK if required.
    
- To allow delayed segments from the old connection to expire.
    

In the traditional TCP model, TIME-WAIT lasts for **2 × Maximum Segment Lifetime (2MSL)**.

### **Important Exception**

TCP supports **half-close**. After one side sends FIN, the other side may continue sending data until it closes its own direction.

FIN and ACK exchanges may sometimes be combined into fewer segments. Therefore, four-way termination describes the normal conceptual sequence, not an absolute packet count in every connection.

## **4.4 Connection Establishment vs Connection Termination**

|Establishment|Termination|
|---|---|
|Starts TCP connection|Closes TCP connection|
|Three-way handshake|Normally four-segment exchange|
|SYN, SYN-ACK, ACK|FIN, ACK, FIN, ACK|
|Synchronizes sequence numbers|Closes both directions|
|Occurs before data transfer|Occurs when communication ends|

# **5. SESSION LAYER – DESIGN ISSUES**

## **5.1 Definition**

The **Session Layer is Layer 5 of the OSI model**. It establishes, manages, synchronizes and terminates communication sessions between applications.

A session is a logical conversation between two communicating applications.

## **5.2 Functions and Design Issues**

### **1. Session Establishment**

Creates a communication session between two applications.

### **2. Session Maintenance**

Maintains the session during communication.

### **3. Session Termination**

Properly terminates the session after communication is completed.

### **4. Dialog Control**

Controls the direction of communication between two devices.

Two types are supported:

**Half-Duplex:** Communication takes place in one direction at a time.

**Full-Duplex:** Communication takes place in both directions simultaneously.

```
HALF-DUPLEX

A ─────────→ B
A ←───────── B

One direction at a time


FULL-DUPLEX

A ←────────→ B

Both directions simultaneously
```

### **5. Token Management**

A token is used to control access to certain operations.

It prevents both communicating parties from performing conflicting operations simultaneously.

Example: Only the system holding a particular token can perform a specific shared operation.

### **6. Synchronization**

Introduces checkpoints during data transfer so communication can resume from a suitable point after a failure.

### **7. Activity Management**

Divides communication into logical activities or units of work and helps manage their progress.

## **5.3 Session Layer Synchronization Example**

Suppose a system is transferring a file containing 1,000 pages.

It creates checkpoints after every 100 pages.

```
Pages 1–100       → Checkpoint 1
Pages 101–200     → Checkpoint 2
Pages 201–300     → Checkpoint 3
Pages 301–400     → Checkpoint 4
        |
        v
      FAILURE
        |
        v
Resume from last checkpoint
```

This avoids restarting the entire transfer from the beginning.

### **Quick Revision**

|Design Issue|Explanation|
|---|---|
|Session establishment|Starts communication|
|Dialog control|Manages communication direction|
|Token management|Controls access to operations|
|Synchronization|Creates checkpoints|
|Activity management|Manages logical activities|
|Session release|Ends the session|
|Recovery|Supports restarting from a checkpoint|

# **6. REMOTE PROCEDURE CALL (RPC)**

## **6.1 Definition**

**Remote Procedure Call (RPC) is a communication mechanism that allows a program on one computer to execute a procedure on another computer as if it were a local procedure call.**

It hides low-level network communication details from the programmer.

### **Example**

Suppose Computer A wants to calculate the sum of two numbers using a function located on Computer B.

The client calls:

```
result = add(10, 20);
```

The remote computer executes the procedure and returns:

```
result = 30
```

## **6.2 RPC Architecture**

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
       │ Network/Transport │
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

## **6.3 Working of RPC**

1. The client application calls a remote procedure.
    
2. The client stub receives the procedure call and its parameters.
    
3. **Marshalling** converts the parameters into a format suitable for transmission.
    
4. The request is sent over the network.
    
5. The server stub receives the request.
    
6. **Unmarshalling** reconstructs the original parameters.
    
7. The server procedure executes the requested operation.
    
8. The result is converted into a transferable format and sent back.
    
9. The client stub returns the result to the client application.
    

## **6.4 Important RPC Terms**

|Term|Meaning|
|---|---|
|Client Stub|Local representative of the remote procedure|
|Server Stub|Receives requests and passes parameters to the server procedure|
|Marshalling|Converts parameters into a transferable representation|
|Unmarshalling|Reconstructs received parameters|
|Binding|Identifies and locates the remote service|

## **6.5 Advantages**

1. Simplifies distributed programming.
    
2. Hides low-level network communication.
    
3. Enables communication between different computers.
    
4. Supports modular programming and code reuse.
    

## **6.6 Disadvantages**

1. Remote calls are slower than local function calls.
    
2. Network failures can interrupt communication.
    
3. Data-format differences can cause compatibility problems.
    
4. Timeouts and duplicate requests are difficult to handle.
    
5. Requires appropriate authentication and security.
    

> **Important:** A timeout does not necessarily mean that the remote operation failed. The server may have completed the operation but its response may have been lost. RPC systems therefore need suitable retry and duplicate-request handling.

**Exam note:** RPC is commonly taught alongside the Session Layer because of its role in remote interactions, although practical RPC implementations generally operate as application-level mechanisms.

# **7. PRESENTATION LAYER – DESIGN ISSUES**

## **7.1 Definition**

The **Presentation Layer is Layer 6 of the OSI model**. It is responsible for translating, formatting, compressing and encrypting data so that the receiving system can understand and process it correctly.

It acts as a translator between different data representations.

## **7.2 Main Functions / Design Issues**

### **1. Data Translation**

Converts data between different formats or representations.

Example: Converting character encoding between ASCII and Unicode.

### **2. Data Formatting**

Ensures that data is represented in a format understood by the receiving system.

Example: Handling different data representations or byte orders.

### **3. Data Compression**

Reduces data size to save storage space and transmission bandwidth.

### **4. Data Encryption**

Converts readable data into an unreadable form to protect it from unauthorized access.

### **5. Data Decryption**

Converts encrypted data back into its original readable form.

### **Diagram**

```
             SENDER
                |
                v
          Original Data
                |
                v
       PRESENTATION LAYER
                |
     ┌──────────┼──────────┐
     v          v          v
 Translation Compression Encryption
     |          |          |
     └──────────┼──────────┘
                |
                v
             NETWORK
                |
                v
             RECEIVER
                |
                v
       PRESENTATION LAYER
                |
      Decryption / Decompression
                |
             Translation
                |
                v
          Original Data
```

### **Important Terminology**

- **Abstract Syntax:** Logical structure and meaning of information.
    
- **Transfer Syntax:** Actual representation used to encode information for communication.
    

# **8. DATA COMPRESSION TECHNIQUES**

## **8.1 Definition**

**Data compression is the process of reducing the size of data by representing information more efficiently or removing unnecessary redundancy.**

### **Benefits**

- Reduces storage requirements.
    
- Reduces transmission time.
    
- Saves network bandwidth.
    

## **8.2 Types of Data Compression**

```
             DATA COMPRESSION
                    |
          ┌─────────┴─────────┐
          v                   v
       LOSSLESS             LOSSY
      COMPRESSION          COMPRESSION
```

## **8.3 Lossless Compression**

### **Definition**

**Lossless compression reduces data size without losing any original information. The original data can be reconstructed exactly after decompression.**

### **A. Run-Length Encoding (RLE)**

RLE replaces consecutive repeated symbols with a symbol and its repetition count.

Example:

```
Original:
AAAAABBBCC

Compressed:
5A3B2C
```

Instead of storing every repeated character individually, the technique stores the count and value.

**Advantages:**

- Simple to implement.
    
- Useful when data contains long sequences of repeated values.
    

**Disadvantage:**

- May not reduce size when data has very little repetition.

### **B. Huffman Coding**

Huffman coding assigns shorter binary codes to frequently occurring symbols and longer codes to less frequent symbols.

**Working Steps:**

1. Calculate the frequency of each symbol.
    
2. Create individual nodes for each symbol.
    
3. Select the two nodes with the lowest frequencies.
    
4. Combine them into a new node whose frequency is their sum.
    
5. Repeat until one tree remains.
    
6. Assign binary codes by traversing the tree.
    

**Example:**

|Character|Frequency|
|---|---|
|A|5|
|B|2|
|C|1|

One possible Huffman tree:

```
             (8)
            /   \
          A(5)  (3)
                / \
              B(2) C(1)
```

One possible coding:

|Character|Code|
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

- Requires frequency information and storage or transmission of sufficient coding information.

### **C. LZW (Lempel-Ziv-Welch)**

LZW is a dictionary-based lossless compression technique.

**Working:**

1. Starts with an initial dictionary of symbols.
    
2. Finds repeated sequences in the input.
    
3. Adds new sequences to the dictionary.
    
4. Replaces repeated sequences with dictionary codes.
    
5. The receiver reconstructs the data using the dictionary.
    

**Example:** GIF traditionally uses LZW compression.

## **8.4 Lossy Compression**

### **Definition**

**Lossy compression reduces data size by permanently removing some information that is considered less important or less noticeable.**

The original data cannot be recovered exactly after decompression.

### **A. JPEG**

- Commonly used for digital photographs.
    
- Uses transform-based image compression and quantization.
    
- Removes information that may be less noticeable to the human eye.
    

### **B. MPEG**

- Used for video compression.
    
- Reduces spatial and temporal redundancy.
    
- Reduces the size of video files.
    

### **C. MP3**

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
    

## **8.5 Lossless vs Lossy Compression**

|Lossless|Lossy|
|---|---|
|No information is lost|Some information is permanently lost|
|Original data recovered exactly|Original data cannot be recovered exactly|
|Often used for text and important files|Commonly used for multimedia|
|Examples: ZIP, PNG, Huffman|Examples: JPEG, MP3, MPEG|

## **8.6 Important Compression Formulas**

**1. Compression Ratio**

$$  
CR=\frac}}  
$$

**2. Percentage Space Saved**

$$  
Saving%=  
\frac-\text}  
}\times100  
$$

### **Solved Numerical**

A file has an original size of 1000 KB. After compression, its size becomes 400 KB. Calculate the compression ratio and percentage of space saved.

**Step 1: Compression Ratio**

$$  
CR=\frac1000400  
$$

$$  
\boxed  
$$

**Step 2: Space Saved**

$$  
Saving%=\frac6001000\times100  
$$

$$  
=\frac6001000\times100  
$$

$$  
\boxed