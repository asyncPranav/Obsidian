---
title: "Unit 04 - Transport, Session and Presentation Layers"
subject: "Software Engineering"
unit: "04"
syllabus: "Transport Layer design issues and connection management; Session Layer design issues and RPC; Presentation Layer design issues, data compression and cryptography; TCP window management."
tags:
  - computer-networks
  - unit-04
  - exam-notes
  - transport-layer
status: exam-preparation
---

# Unit 04 – Transport, Session and Presentation Layers

> [!abstract] Exam focus
> These notes follow the given syllabus. Priority is based on the amount of explanation, diagrams and problem-solving that each topic supports; it is **not** a prediction of guaranteed examination questions.

## 1. Examination priorities

### Priority 1 – Very Important

| Topic | Prepare thoroughly |
|---|---|
| TCP connection management | Three-way handshake, four-segment termination, sequence/ACK numbers, TIME-WAIT |
| TCP window management | Sliding window, byte-oriented sequence numbers, `rwnd`, `cwnd`, zero window, window scaling |
| Remote Procedure Call (RPC) | Architecture, client/server stubs, marshalling, unmarshalling, working |
| Data compression | Lossless vs lossy; RLE, Huffman coding, LZW; compression numericals |
| Cryptography | Plaintext/ciphertext, encryption/decryption, symmetric and asymmetric keys, hashing and digital signatures |

### Priority 2 – Important

| Topic | Prepare properly |
|---|---|
| Transport Layer design issues | Addressing, multiplexing, buffering, flow/error control, connection setup/release, crash recovery |
| Session Layer design issues | Dialog control, token management, synchronization/checkpoints, session release |
| Presentation Layer design issues | Translation, syntax/format representation, compression, encryption/decryption |

### Priority 3 – Additional

- TCP vs UDP.
- Half-duplex vs full-duplex dialog.
- RPC binding and remote-call failure behaviour.
- Caesar cipher; substitution vs transposition.
- TCP zero-window persist probing.
- Silly Window Syndrome, Nagle's algorithm and Clark's solution.

### What to practise

- **Diagrams:** TCP three-way handshake; TCP connection termination; RPC architecture; compression/decompression; encryption/decryption; TCP sliding window; zero-window operation.
- **Comparisons:** TCP vs UDP; Transport vs Session Layer; lossless vs lossy compression; symmetric vs asymmetric cryptography; `rwnd` vs `cwnd`; connection establishment vs release.
- **Formulas/numericals:** Compression ratio; percentage space saved; Huffman average code length; Caesar cipher; effective TCP window; bandwidth-delay product; window scaling.

---

# 2. Transport Layer

## 2.1 Definition

The **Transport Layer is Layer 4 of the OSI model. It provides end-to-end, process-to-process communication between application processes running on different hosts.** It uses port numbers to identify application endpoints and may provide segmentation, reassembly, flow control and error control.

```text
OSI model
+--------------------------+
| 7. Application            |
| 6. Presentation           |
| 5. Session                |
| 4. Transport   <----------| Current topic
| 3. Network                |
| 2. Data Link              |
| 1. Physical               |
+--------------------------+
```

**Transport-layer data unit:** TCP segment (TCP) or UDP datagram (UDP).

## 2.2 Main functions

1. **Process-to-process delivery:** Uses port numbers to deliver data to the correct application process.
2. **Segmentation and reassembly:** Divides application data into smaller units and reconstructs the data at the receiver.
3. **Connection control:** Establishes and releases a connection for connection-oriented service such as TCP.
4. **Flow control:** Prevents a sender from overwhelming the receiving application/buffer.
5. **Error control:** Uses mechanisms such as checksums, sequence numbers, acknowledgements and retransmission (TCP) to handle transmission errors and loss.
6. **Multiplexing/demultiplexing:** Allows many applications to share transport services and directs received data to the correct socket/application.
7. **Congestion control:** TCP regulates the amount of outstanding data according to network congestion.

## 2.3 TCP and UDP

| Feature | TCP | UDP |
|---|---|---|
| Service | Connection-oriented | Connectionless |
| Delivery | Reliable, ordered byte stream | Best-effort datagram service; no delivery/order guarantee |
| Acknowledgements/retransmission | TCP provides them | Not built into UDP |
| Flow control | Yes | No TCP-style flow control |
| Congestion control | Yes | No built-in TCP-style congestion control; applications must behave responsibly |
| Common uses | Web connections, email transfer, file transfer | DNS, voice/video and other real-time applications |

> [!important] Remember
> TCP is a reliable, connection-oriented byte-stream protocol. UDP is a connectionless, message-oriented protocol with lower overhead but no built-in reliability or ordering.

---

# 3. Transport Layer – Design Issues

## 3.1 Definition

**Transport-layer design issues are the problems and requirements that must be addressed to provide correct, efficient and reliable communication between application processes on different hosts.**

## 3.2 Main design issues

1. **Addressing:** A host may run many applications. Port numbers identify the sending and receiving application endpoints. An IP address identifies the host/interface; a port identifies the transport endpoint on that host.
2. **Connection establishment:** A connection-oriented protocol must establish a connection and synchronise sequence-number state before normal data transfer.
3. **Connection release:** Both directions of a full-duplex connection must be closed without accidentally losing data still being transmitted.
4. **Flow control and buffering:** The sender must not transmit more data than the receiver can buffer and process. Buffers temporarily store outgoing and incoming data.
5. **Error control:** Lost, corrupted, duplicated or out-of-order data must be detected and handled. TCP uses checksums, sequence numbers, acknowledgements and retransmission.
6. **Multiplexing/demultiplexing:** Several application processes may use the transport layer simultaneously; incoming segments must be delivered to the correct endpoint.
7. **Crash recovery:** A host or network failure may leave the two endpoints uncertain about which data or operations completed. Sequence numbers, timers and connection-state handling reduce ambiguity, but cannot make every distributed failure unambiguous.

| Design issue | Purpose |
|---|---|
| Addressing | Identify application endpoints |
| Establishment/release | Start and end communication safely |
| Flow control | Protect the receiver |
| Error control | Handle loss, corruption and duplicates |
| Multiplexing | Support concurrent applications |
| Buffering | Absorb speed differences |
| Crash recovery | Handle endpoint/network failures |

---

# 4. TCP Connection Management

## 4.1 Connection establishment – three-way handshake

**Definition:** The TCP three-way handshake is the procedure used by two endpoints to establish a connection and synchronise their initial sequence numbers.

### Diagram

```text
        CLIENT                              SERVER
          |                                   |
          | -------- SYN, Seq = x ----------> |
          |                                   |
          | <--- SYN + ACK, Seq = y, Ack=x+1 |
          |                                   |
          | -------- ACK, Ack = y+1 --------> |
          |                                   |
          |          CONNECTION ESTABLISHED   |
```

### Steps

1. **SYN:** The client sends a SYN segment with its initial sequence number `x`.
2. **SYN + ACK:** The server acknowledges `x` with acknowledgement `x+1` and sends its own initial sequence number `y`.
3. **ACK:** The client acknowledges the server's SYN with acknowledgement `y+1`.

The connection enters the **ESTABLISHED** state and data transfer can proceed.

> [!important] Sequence-number fact
> SYN consumes one sequence-number position. Therefore, the acknowledgement is the peer's initial sequence number plus one. ACK by itself does not consume sequence-number space.

### Why three steps?

- Confirms that both endpoints can send and receive.
- Synchronises each endpoint's initial sequence number.
- Helps reject old duplicate connection requests and reduces the chance of creating a false connection.

## 4.2 Connection termination – normal close

TCP is full-duplex, so each direction is closed independently. A normal close commonly uses four segments.

```text
        CLIENT                              SERVER
          |                                   |
          | ------------- FIN --------------> |
          |                                   |
          | <------------ ACK --------------- |
          |                                   |
          | <------------ FIN --------------- |
          |                                   |
          | ------------- ACK --------------> |
          |                                   |
          |              CLOSED               |
```

### Steps

1. One endpoint sends **FIN** to say it has no more data to send.
2. The peer sends **ACK**. It may still send remaining data in the opposite direction.
3. When ready, the peer sends its own **FIN**.
4. The first endpoint sends the final **ACK**.

FIN consumes one sequence-number position. The active closer normally waits in **TIME-WAIT** for 2 × MSL (Maximum Segment Lifetime) before fully closing, so delayed duplicates can expire and the final ACK can be retransmitted if necessary.

### Important exceptions

- FIN/ACK may be combined in one segment, so an actual trace need not always show exactly four separate packets.
- TCP supports a **half-close**: one direction can be closed while the other direction continues sending.
- An abortive close may use **RST** rather than the normal FIN exchange.

## 4.3 Establishment vs termination

| Establishment | Termination |
|---|---|
| Opens a TCP connection | Closes a TCP connection |
| Normally three segments | Normally four segments |
| SYN, SYN-ACK, ACK | FIN, ACK, FIN, ACK |
| Synchronises initial sequence numbers | Closes each direction independently |

---

# 5. Session Layer – Design Issues

## 5.1 Definition

**The Session Layer is Layer 5 of the OSI model. It establishes, manages, synchronises and terminates logical communication sessions between applications.**

A session is an organised dialogue or exchange between two application processes.

## 5.2 Functions/design issues

1. **Session establishment:** Starts a logical session between the communicating applications and negotiates session parameters.
2. **Dialog control:** Coordinates which side may transmit and whether communication is half-duplex or full-duplex.
3. **Token management:** Uses tokens to control access to operations that should not be performed by both sides simultaneously.
4. **Synchronization:** Inserts checkpoints (synchronisation points) into a long data exchange.
5. **Activity management:** Divides a session into logical activities, allowing the applications to manage separate units of work.
6. **Exception handling/recovery:** Helps report interruptions and resume from an agreed checkpoint where the application and protocol support it.
7. **Session release:** Ends the session in an orderly way.

### Dialog control

- **Half-duplex:** Data travels in one direction at a time.
- **Full-duplex:** Both sides can transmit simultaneously.

```text
Half-duplex:  A --------> B   (then B --------> A)
Full-duplex:  A <--------> B   (both directions together)
```

### Synchronization/checkpoint example

```text
File transfer:
Pages 1–100    -> Checkpoint 1
Pages 101–200  -> Checkpoint 2
Pages 201–300  -> Checkpoint 3
                         |
                       Failure
                         |
             Resume from last valid checkpoint
```

Checkpoints reduce the amount of work that must be repeated after an interruption. Actual recovery depends on application and protocol support.

---

# 6. Remote Procedure Call (RPC)

## 6.1 Definition

**Remote Procedure Call (RPC) is a mechanism that allows a program to request the execution of a procedure on another computer using a call-like interface.** It hides much of the message-passing detail from the application programmer.

Example: A client calls `add(10, 20)`; a server executes the procedure and returns `30`.

## 6.2 RPC architecture

```text
             CLIENT MACHINE
+-----------------------------------+
| Client application                |
|        |                          |
|        v                          |
|     Client stub                   |
|        |  (marshalling)            |
+--------|--------------------------+
         |
         | Request / reply messages
=========|========== NETWORK =======
         |
+--------|--------------------------+
|        v                          |
|     Server stub                   |
|        |  (unmarshalling)          |
|        v                          |
|     Server procedure              |
|                                   |
+-----------------------------------+
```

## 6.3 Working/steps

1. The client program calls the client stub as if calling a local procedure.
2. The **client stub** collects the procedure identifier and arguments.
3. **Marshalling** converts the arguments into a standard transferable representation.
4. The RPC runtime sends the request to the server.
5. The **server stub** receives the request and performs **unmarshalling**.
6. The server stub invokes the actual server procedure.
7. The procedure executes and returns a result to the server stub.
8. The server stub marshals the result and sends the reply.
9. The client stub unmarshals the result and returns it to the client program.

## 6.4 Important terms

- **Client stub:** Local representative of the remote procedure on the client side.
- **Server stub:** Receives the request and invokes the server procedure.
- **Marshalling:** Packing arguments/results into a transferable format.
- **Unmarshalling:** Reconstructing arguments/results from the received representation.
- **Binding:** Finding the remote service and its communication endpoint.

## 6.5 Advantages and limitations

**Advantages**
- Simplifies distributed application programming.
- Hides low-level message exchange.
- Encourages modularity and reuse of services.

**Limitations**
- A remote call is slower than a local call.
- Calls can fail because of network or server failures.
- Data types/representations must be compatible.
- Timeouts do not prove that the server did not execute the operation; retrying may cause duplicate execution unless the design handles it.

> [!important] Accuracy point
> RPC is commonly taught with the Session Layer because it supports remote interactions, but practical RPC frameworks are generally implemented at the application level. A network timeout cannot always tell the client whether the remote procedure completed.

---

# 7. Presentation Layer – Design Issues

## 7.1 Definition

**The Presentation Layer is Layer 6 of the OSI model. It ensures that information exchanged by applications is represented in a form that the receiving system can interpret.**

## 7.2 Main functions/design issues

1. **Data translation/representation:** Converts between different data representations, character encodings and byte orders.
2. **Data formatting/serialization:** Represents structured data in an agreed transfer format.
3. **Data compression:** Reduces the number of bits needed to represent information.
4. **Encryption:** Converts readable information into protected ciphertext.
5. **Decryption:** Converts ciphertext back into readable information for an authorised recipient.

### Abstract syntax and transfer syntax

- **Abstract syntax:** The logical structure and meaning of the data, independent of its encoding.
- **Transfer syntax:** The actual encoding used to exchange the data.

The sender and receiver must use compatible representations to interpret the information correctly.

```text
SENDER                                      RECEIVER
Application data                            Application data
      |                                           ^
      v                                           |
Presentation: format / encode / compress / encrypt
      |                                           ^
      v                                           |
====================== Network ===================
      |                                           ^
      v                                           |
Presentation: decrypt / decompress / decode
```

---

# 8. Data Compression Techniques

## 8.1 Definition

**Data compression is the process of representing data using fewer bits, thereby reducing its storage size or transmission requirement.**

Two main categories are used.

## 8.2 Lossless compression

**Lossless compression reduces data size without losing information; the original data can be reconstructed exactly.**

### A. Run-Length Encoding (RLE)

RLE replaces consecutive repetitions of a symbol with the symbol and its count.

Example:

```text
Original:    AAAAA BBB CC
Compressed:  5A 3B 2C
```

- Simple and effective when long runs of identical symbols occur.
- May provide little benefit or even increase size when repetition is rare.

### B. Huffman coding

Huffman coding is a lossless, variable-length coding method. Frequent symbols receive shorter codes; less frequent symbols receive longer codes. The codes are prefix-free, so one code is not the prefix of another.

**Steps**
1. Count the frequency of every symbol.
2. Create one leaf node for each symbol, labelled with its frequency.
3. Repeatedly combine the two lowest-frequency nodes into a parent whose frequency is their sum.
4. Continue until one tree remains.
5. Label branches 0 and 1; read the path from root to leaf to obtain each code.

**Small example**

| Symbol | Frequency |
|---|---:|
| A | 5 |
| B | 2 |
| C | 1 |

Combine C(1) and B(2) to make node 3; combine node 3 with A(5) to make root 8.

One valid assignment is A=`0`, C=`10`, B=`11` (left/right labels can be swapped and still be valid).

Weighted bits = `(5 × 1) + (2 × 2) + (1 × 2) = 11` bits for 8 symbols.

**Average Code Length:**

L_avg = Total Encoded Bits / Total Symbols

$$
L_{avg} = \frac{11}{8}
$$

$$
\boxed{L_{avg} = 1.375\text{ bits/symbol}}
$$

### C. LZW (Lempel–Ziv–Welch)

LZW is a dictionary-based lossless technique. It builds a dictionary of repeated strings/sequences and replaces each recognised sequence with a dictionary code. The decoder rebuilds the same dictionary while reading the codes.

**Example:** GIF traditionally uses LZW compression.

## 8.3 Lossy compression

**Lossy compression reduces data size by permanently discarding some information, usually information considered less noticeable or less important for the intended use. Exact reconstruction is not possible.**

Examples:

- **JPEG:** Common still-image compression; uses transform coding and quantisation.
- **MP3:** Perceptual audio compression; removes information that is less audible.
- **MPEG:** Family of standards for audio/video coding; video compression exploits spatial and temporal redundancy.

**Advantages:** Much smaller files; suitable for images, audio and video.

**Disadvantages:** Some information is permanently lost; excessive compression reduces quality.

## 8.4 Lossless vs lossy

| Lossless | Lossy |
|---|---|
| No original information is lost | Some information is permanently discarded |
| Exact reconstruction possible | Exact reconstruction not possible |
| Used where exact data matters | Used where reduced size is worth some quality loss |
| Examples: RLE, Huffman, LZW, ZIP/PNG | Examples: JPEG, MP3, many MPEG codecs |

## 8.5 Compression numericals

**Compression ratio**

$$
CR=\frac{\text{Original size}}{\text{Compressed size}}
$$

**Percentage space saved**

$$
\text{Saving (\%)}=
\frac{\text{Original size}-\text{Compressed size}}
{\text{Original size}}\times100
$$

**Solved example:** A 1200 KB file is compressed to 300 KB.

$$
CR=\frac{1200}{300}=4:1
$$

$$
\text{Saving}=
\frac{1200-300}{1200}\times100=75\%
$$

**Answer:** Compression ratio = 4:1; space saved = 75%.

> [!note] Numerical caution
> State whether the question asks for compression ratio, compressed-size percentage, or percentage space saved. They are different quantities.

---

# 9. Cryptography

## 9.1 Definition

**Cryptography is the science of protecting information using mathematical techniques so that only authorised parties can access or verify it.**

## 9.2 Important terms

| Term | Meaning |
|---|---|
| Plaintext | Original readable information |
| Ciphertext | Encrypted information |
| Encryption | Converting plaintext into ciphertext |
| Decryption | Recovering plaintext from ciphertext |
| Key | Value used by a cryptographic algorithm |
| Cipher | Algorithm used for encryption/decryption |

```text
SENDER                                          RECEIVER
Plaintext                                       Plaintext
   |                                                ^
   v                                                |
Encryption + key                                  Decryption + key
   |                                                ^
   v                                                |
Ciphertext ------------- Network ------------------+
```

## 9.3 Security goals

1. **Confidentiality:** Only authorised parties can read the information.
2. **Integrity:** Unauthorised changes to information can be detected.
3. **Authentication:** Verifies the identity of a party or the origin of data.
4. **Non-repudiation:** Provides evidence supporting the origin or approval of a message, commonly through digital signatures and trusted key management.

## 9.4 Symmetric-key cryptography

**Definition:** Symmetric cryptography uses the same shared secret key for encryption and decryption.

```text
Plaintext --[Encrypt with secret key]--> Ciphertext
Ciphertext --[Decrypt with same key]--> Plaintext
```

**Examples:** AES (modern standard); DES (historical and insecure for modern use).

**Advantages**
- Fast and efficient for large amounts of data.
- Relatively low computational cost.

**Limitations**
- The secret key must be shared securely.
- Key distribution and key management become difficult as the number of users grows.

## 9.5 Asymmetric-key cryptography

**Definition:** Asymmetric cryptography uses a mathematically related key pair: a public key and a private key. The public key may be shared; the private key must be kept secret.

For **confidentiality**, the sender encrypts using the receiver's public key and the receiver decrypts using the receiver's private key.

```text
Sender: Plaintext --Encrypt with receiver's PUBLIC key--> Ciphertext
Receiver: Ciphertext --Decrypt with receiver's PRIVATE key--> Plaintext
```

Examples: RSA and elliptic-curve cryptography (ECC-based schemes).

**Advantages**
- Public keys can be distributed openly.
- Supports digital signatures and authenticated key establishment.

**Limitations**
- Generally slower than symmetric encryption for bulk data.
- Public keys must be authenticated (for example, with certificates) to prevent impersonation.

## 9.6 Symmetric vs asymmetric

| Symmetric | Asymmetric |
|---|---|
| One shared secret key | Public/private key pair |
| Same key encrypts and decrypts | Different related keys perform the operations |
| Fast; suitable for bulk data | Generally slower; useful for key establishment/signatures |
| Key must be shared securely | Public key can be distributed, but must be authenticated |
| Example: AES | Example: RSA |

## 9.7 Hashing

A **cryptographic hash function** maps data of arbitrary length to a fixed-length digest. Secure hash functions are designed to make it computationally infeasible to recover the input or find two different inputs with the same digest.

Examples: SHA-256, SHA-3.

Uses: integrity checking, digital signatures and secure password-storage constructions (passwords should use dedicated password-hashing functions, not a fast general hash alone).

> [!important] Hashing is not encryption
> Hashing is one-way in normal use and does not use decryption to recover the original message.

## 9.8 Digital signature

A **digital signature** is a cryptographic value created using the signer's private key and verified using the corresponding public key. It supports message-origin authentication and integrity; it does not itself provide confidentiality.

**Simplified working**
1. The sender calculates a hash (digest) of the message.
2. The sender signs the digest using the private key.
3. The receiver uses the sender's authenticated public key to verify the signature.
4. The receiver independently hashes the received message and checks that it matches the verified digest.

```text
SENDER: Message -> Hash -> Sign with PRIVATE key -> Signature
                                      |
                                  Send message + signature
                                      |
RECEIVER: Message -> Hash             |
          Signature -> Verify with PUBLIC key
                    Compare the digest results
```

## 9.9 Hybrid cryptography

Modern secure communication combines both approaches:
- Asymmetric cryptography authenticates parties and helps establish shared session keys.
- Symmetric cryptography encrypts the bulk data efficiently.

This combination is used in secure protocols such as TLS.

## 9.10 Classical cipher: Caesar cipher (short-answer level)

A **Caesar cipher** shifts each alphabet letter by a fixed number of positions.

**Encryption Formula:**

$$
E(x)=(x+k)\bmod26
$$

**Decryption Formula:**

$$
D(x)=(x-k)\bmod26
$$

Where:
- `x` = Numerical position of the alphabet letter (A = 0, B = 1, ..., Z = 25).
- `k` = Fixed shift key.
- `E(x)` = Encrypted letter position.
- `D(x)` = Decrypted letter position.
- `mod 26` = Wraps the result within the 26-letter English alphabet.

where `x` is the letter position (`A=0` to `Z=25`) and `k` is the shift.

Example, shift `k=3`:

`HELLO -> KHOOR`

**Substitution** replaces symbols; **transposition** rearranges symbol positions.

---

# 10. TCP – Window Management

## 10.1 Definition

**TCP window management controls how much data a sender may have transmitted but not yet acknowledged.** TCP uses a sliding-window mechanism to provide receiver flow control and to keep data in transit efficiently.

TCP is **byte-oriented**: sequence numbers count bytes, not segments.

## 10.2 Sequence and acknowledgement numbers

- Each byte of TCP data has a sequence number.
- TCP acknowledgements are cumulative.
- An ACK number `X` means: all bytes before `X` have been received in order; byte `X` is expected next.
- SYN and FIN each consume one sequence-number position.

Example: If bytes 1000–1999 have been received in order, the receiver sends `ACK = 2000`.

## 10.3 Sliding-window concept

The sender can transmit multiple bytes before waiting for an acknowledgement. As acknowledgements arrive, the left edge of the permitted sending range advances (slides), allowing new data to be sent.

```text
Example sequence space (illustrative units):

Before ACK:
[ 1 ][ 2 ][ 3 ][ 4 ]  5   6   7
  <---- send window ---->

After ACK for unit 1:
  1  [ 2 ][ 3 ][ 4 ][ 5 ]  6   7
      <---- new window ---->
```

In actual TCP, the window is measured in **bytes**, not segment numbers.

## 10.4 Receiver window (`rwnd`)

The **receiver window** is the amount of receive-buffer space advertised by the receiver in the TCP Window field. It provides **flow control** and prevents the sender from overwhelming the receiver.

## 10.5 Congestion window (`cwnd`)

The **congestion window** is maintained by the sender's congestion-control algorithm. It limits outstanding data according to the estimated condition of the network.

- `rwnd` protects the receiver.
- `cwnd` protects the network from excessive sending.

The maximum amount of outstanding data is limited by:

$$
\boxed{\text{Effective Sending Limit}=\min(rwnd,cwnd)}
$$

Where:
- `rwnd` = Receiver Window (controls flow control).
- `cwnd` = Congestion Window (controls congestion).
- `min()` = Selects the smaller of the two values.

The **additional new data currently allowed** is this limit minus data already outstanding (not yet acknowledged), with a minimum of zero.

### Solved example

**Given:**

- Receiver Window (rwnd) = 12,000 bytes
- Congestion Window (cwnd) = 8,000 bytes

**Formula:**

$$
\text{Effective Sending Limit}=\min(rwnd,cwnd)
$$

**Calculation:**

$$
=\min(12,000,8,000)
$$

$$
=8,000\text{ bytes}
$$

**Final Answer:** The maximum amount of outstanding data is **8,000 bytes**.

So at most 8,000 bytes may be outstanding. If 3,000 bytes are already outstanding, at most 5,000 more bytes may be sent (assuming no other limit applies).

## 10.6 TCP Window field and window scaling

- TCP's advertised Window field is **16 bits**.
- Without window scaling, the largest value is `2^16 - 1 = 65,535` bytes.
- The Window Scale option extends the receive-window range for high-bandwidth, high-delay networks.
- Window scaling is negotiated during connection establishment; both endpoints must offer it in their SYN segments for scaling to be used.
- The scale shift is at most **14**.

### TCP Window Scaling Formula

**Formula:**

$$
\boxed{\text{Effective Advertised Window}=\text{16-bit Window Field}\times2^n}
$$

Where:
- `16-bit Window Field` = Window value in the TCP header.
- `n` = Negotiated window scale shift count (0 to 14).
- Window scaling is negotiated during TCP connection establishment.

### Solved Example

**Given:**
- Window Field = 10,000
- Shift Count (`n`) = 3

**Calculation:**

$$
W=10,000\times2^3
$$

$$
=10,000\times8
$$

$$
=80,000\text{ bytes}
$$

**Final Answer:** Effective Advertised Window = **80,000 bytes**.

---

## 10.7 Zero-window condition and persist probing

A **zero window** occurs when the receiver has no available buffer space and advertises a window of zero.

- The sender stops sending normal new data.
- TCP uses a **persist timer** and window probes so that the sender can discover when the receiver's window becomes non-zero.
- This prevents a lost window-update notification from leaving the connection blocked indefinitely.

```text
SENDER                                  RECEIVER
   | ----------- DATA ------------------> |
   | <-------- ACK, Window = 0 ---------- |
   |                                      | Buffer full
   |     Stop normal new data             |
   | ----------- Window probe ----------> |
   | <-------- ACK, Window > 0 ---------- |
   | ----------- Resume data ------------>|
```

## 10.8 Silly Window Syndrome (SWS)

**Silly Window Syndrome is an inefficiency in which very small amounts of data or very small receiver-window increases lead to many small TCP transmissions.** This wastes bandwidth on headers and processing rather than useful data.

### Causes
- Sender repeatedly sends tiny segments.
- Receiver repeatedly advertises tiny increases in available buffer space.

### Solutions

**A. Nagle's algorithm (sender side):** Buffers small outgoing writes when data is already unacknowledged. It sends when the outstanding data is acknowledged or enough data has accumulated for a larger segment (subject to the algorithm's conditions).

**B. Clark's solution (receiver side):** Avoids advertising very small window increases. The receiver waits until it has enough space to advertise a meaningful window increase, commonly a full-sized segment or a substantial fraction of the receive buffer.

| Nagle's algorithm | Clark's solution |
|---|---|
| Sender-side technique | Receiver-side technique |
| Reduces tiny outgoing segments | Avoids tiny window advertisements |
| Buffers small writes in appropriate conditions | Delays small window updates |

## 10.9 Flow control vs congestion control

| Flow control | Congestion control |
|---|---|
| Protects the receiver | Protects the network |
| Based on receiver buffer capacity | Based on network congestion conditions |
| TCP mechanism: `rwnd` | TCP mechanism: `cwnd` |

---

## 10.10 Bandwidth-Delay Product (BDP)

**Definition:** The Bandwidth-Delay Product (BDP) is the amount of data that can be in transit on a network link during one Round-Trip Time (RTT).

It helps determine the TCP window size required to utilise a high-bandwidth, long-delay network efficiently.

### Formula

**BDP = Bandwidth × RTT**

Where:
- Bandwidth = Data transmission capacity (bits/second).
- RTT = Round-Trip Time (seconds).
- BDP = Amount of data in transit (bits).

**Unit Conversion:**

Bytes = Bits / 8

### Solved Example

**Given:**
- Bandwidth = 10 Mbps
- RTT = 100 ms

**Step 1: Convert units**

10 Mbps = 10,000,000 bits/second

100 ms = 0.1 seconds

**Step 2: Apply the formula**

BDP = Bandwidth × RTT

BDP = 10,000,000 × 0.1

BDP = 1,000,000 bits

**Step 3: Convert bits into bytes**

BDP = 1,000,000 / 8

BDP = 125,000 bytes

**Final Answer:**

BDP = 1,000,000 bits = 125,000 bytes.

### Importance of BDP in TCP

1. Helps determine the required TCP window size.
2. Improves network bandwidth utilisation.
3. Explains why high-bandwidth, long-delay networks need larger TCP windows.
4. Helps prevent underutilisation of network bandwidth.

### Important Points

- Higher bandwidth increases BDP.
- Higher RTT increases BDP.
- A larger BDP generally requires a larger TCP window.
- TCP Window Scaling supports windows larger than 65,535 bytes.
- Always use consistent units in calculations.

**Remember:** BDP = Bandwidth × RTT = Amount of data in transit during one round trip.

---

# 11. Important Comparison Tables

## 11.1 Transport Layer vs Session Layer

| Transport Layer | Session Layer |
|---|---|
| OSI Layer 4 | OSI Layer 5 |
| Process-to-process delivery | Session/dialog management |
| Uses port numbers | Manages logical sessions |
| Segmentation, reassembly, flow/error control | Dialog control, token management, checkpoints |

## 11.2 Session Layer vs Presentation Layer

| Session Layer | Presentation Layer |
|---|---|
| OSI Layer 5 | OSI Layer 6 |
| Establishes/manages sessions | Represents and translates data |
| Dialog and token control | Formatting and serialization |
| Synchronization/checkpoints | Compression and encryption/decryption |

## 11.3 Lossless vs lossy compression

| Lossless | Lossy |
|---|---|
| No information lost | Some information discarded |
| Exact reconstruction | Exact reconstruction impossible |
| RLE, Huffman, LZW | JPEG, MP3, MPEG |

## 11.4 Symmetric vs asymmetric cryptography

| Symmetric | Asymmetric |
|---|---|
| One shared secret key | Public/private key pair |
| Same secret key used at both ends | Different related keys used for the operations |
| Fast; good for bulk data | Generally slower; useful for signatures/key establishment |
| Example: AES | Example: RSA |

## 11.5 TCP connection establishment vs release

| Establishment | Release |
|---|---|
| Opens connection | Closes connection |
| SYN, SYN-ACK, ACK | FIN/ACK exchanges |
| Synchronises initial sequence numbers | Closes the two data directions |

---

# 12. Examination Questions

## 12.1 Important long-answer questions (5–10 marks)

1. Explain the Transport Layer and discuss its design issues.
2. Explain TCP connection establishment using the three-way handshake with a labelled diagram.
3. Explain TCP connection termination and the purpose of TIME-WAIT.
4. Explain the Session Layer and its design issues: dialog control, token management and synchronization.
5. Define RPC and explain its architecture and working with a diagram.
6. Explain the Presentation Layer and its design issues.
7. Explain lossless and lossy data compression techniques with examples.
8. Explain Huffman coding or RLE with a suitable example.
9. Explain cryptography and compare symmetric-key and asymmetric-key techniques.
10. Explain hashing and digital signatures and distinguish them from encryption.
11. Explain TCP window management and the sliding-window mechanism.
12. Explain `rwnd`, `cwnd`, zero-window handling and TCP window scaling.
13. Explain Silly Window Syndrome and the solutions proposed by Nagle and Clark.

## 12.2 Important short-answer questions (2–3 marks)

1. Define Transport Layer and state its functions.
2. What is a port number?
3. Differentiate TCP and UDP.
4. What is multiplexing and demultiplexing?
5. What is a three-way handshake?
6. What is the purpose of FIN and ACK?
7. What is TIME-WAIT?
8. Define Session Layer.
9. What is dialog control? Name its two modes.
10. What is token management?
11. What is a synchronization point/checkpoint?
12. Define RPC.
13. What are client stub and server stub?
14. Define marshalling and unmarshalling.
15. State the functions of Presentation Layer.
16. Differentiate lossless and lossy compression.
17. What is RLE? Give an example.
18. What is Huffman coding?
19. Define plaintext and ciphertext.
20. Differentiate encryption and hashing.
21. What is a digital signature?
22. Define TCP sliding window.
23. Differentiate `rwnd` and `cwnd`.
24. What is a zero window?
25. What is Silly Window Syndrome?
26. State the purpose of Nagle's algorithm and Clark's solution.

## 12.3 Numerical/problem practice

1. Calculate compression ratio and percentage space saved from original and compressed sizes.
2. Encode a string using Run-Length Encoding and calculate the symbol-count compression ratio.
3. Construct a small Huffman tree from given symbol frequencies and calculate average code length.
4. Encrypt/decrypt a word using Caesar cipher for a given shift.
5. Find the effective TCP sending limit from given `rwnd` and `cwnd` values.
6. Calculate a scaled receive window from a 16-bit field and shift count.
7. Calculate BDP from link bandwidth and RTT; convert bits to bytes.

---

# 13. Diagrams to Practise

- [ ] OSI stack showing Transport (Layer 4), Session (Layer 5) and Presentation (Layer 6).
- [ ] TCP three-way handshake with SYN, SYN-ACK, ACK and sequence/acknowledgement values.
- [ ] TCP normal connection termination with FIN/ACK exchanges and TIME-WAIT.
- [ ] Session Layer dialog control and checkpoint example.
- [ ] RPC architecture showing client application, client stub, server stub and server procedure.
- [ ] Compression/decompression flow.
- [ ] Encryption/decryption flow.
- [ ] TCP sliding window before and after acknowledgement.
- [ ] TCP zero-window/persist-probe sequence.

---

# 14. Last-Minute Revision Sheet

## Definitions

- **Transport Layer:** OSI Layer 4; process-to-process, end-to-end communication.
- **Connection management:** Establishment, maintenance and release of a transport connection.
- **Session Layer:** OSI Layer 5; manages application sessions, dialog and synchronisation.
- **RPC:** A call-like mechanism for requesting a procedure on a remote machine.
- **Marshalling:** Packing parameters/results into a transferable representation.
- **Presentation Layer:** OSI Layer 6; data representation, translation, compression and encryption.
- **Lossless compression:** Compression with exact reconstruction.
- **Lossy compression:** Compression that permanently discards some information.
- **Cryptography:** Mathematical techniques for protecting or verifying information.
- **TCP window management:** Controls how much data may be outstanding before acknowledgement.

## Facts and values

| Fact | Value |
|---|---|
| Transport Layer | OSI Layer 4 |
| Session Layer | OSI Layer 5 |
| Presentation Layer | OSI Layer 6 |
| TCP sequence number | 32 bits |
| TCP acknowledgement number | 32 bits |
| TCP Window field | 16 bits |
| Maximum unscaled advertised window | 65,535 bytes |
| Window Scale shift | 0–14 |
| TCP minimum header | 20 bytes |
| TCP maximum header | 60 bytes |
| Normal TCP establishment | Three-way handshake |
| Normal graceful TCP close | FIN/ACK exchange, commonly four segments |
| TIME-WAIT | Traditionally 2 × MSL |

## Full forms

| Short form | Full form |
|---|---|
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| RPC | Remote Procedure Call |
| RLE | Run-Length Encoding |
| LZW | Lempel–Ziv–Welch |
| AES | Advanced Encryption Standard |
| DES | Data Encryption Standard |
| RSA | Rivest–Shamir–Adleman |
| SHA | Secure Hash Algorithm |
| RTT | Round-Trip Time |
| BDP | Bandwidth-Delay Product |
| `rwnd` | Receiver Window |
| `cwnd` | Congestion Window |
| MSL | Maximum Segment Lifetime |

## Important Formulas

### 1. Compression Ratio (CR)

$$
CR=\frac{\text{Original Size}}{\text{Compressed Size}}
$$

### 2. Percentage Space Saved

$$
\text{Saving (\%)}=
\frac{\text{Original Size}-\text{Compressed Size}}
{\text{Original Size}}\times100
$$

### 3. TCP Effective Outstanding-Data Limit

$$
\boxed{\text{Effective Limit}=\min(rwnd,cwnd)}
$$

### 4. TCP Window Scaling

$$
\boxed{\text{Scaled Receive Window}=\text{Window Field}\times2^n}
$$

Where `n` is the negotiated shift count (0 to 14).

### 5. Bandwidth-Delay Product (BDP)

$$
\boxed{BDP=Bandwidth\times RTT}
$$

**Note:** Use bandwidth in bits/second and RTT in seconds. Divide the result by 8 to convert bits into bytes.

### 6. Caesar Cipher

**Encryption:**

$$
E(x)=(x+k)\bmod26
$$

**Decryption:**

$$
D(x)=(x-k)\bmod26
$$

Where:
- `x` = Alphabet position (A = 0, B = 1, ..., Z = 25).
- `k` = Fixed shift key.


---

## Protocols, techniques and algorithms

- **TCP:** Reliable, connection-oriented, byte-stream transport.
- **UDP:** Connectionless datagram transport.
- **Three-way handshake:** SYN → SYN-ACK → ACK.
- **Normal close:** FIN → ACK → FIN → ACK (segments may be combined).
- **Lossless compression:** RLE, Huffman, LZW.
- **Lossy compression:** JPEG, MP3, MPEG.
- **Symmetric cryptography:** AES.
- **Asymmetric cryptography:** RSA, ECC-based schemes.
- **Hashing:** SHA-256, SHA-3.
- **SWS solutions:** Nagle's algorithm (sender), Clark's solution (receiver).

## Key differences to remember

- TCP vs UDP: reliable connection-oriented byte stream vs connectionless datagrams.
- Transport vs Session: process delivery vs session/dialog management.
- Session vs Presentation: session control vs data representation.
- Lossless vs lossy: exact recovery vs permanent information loss.
- Symmetric vs asymmetric: shared secret key vs public/private key pair.
- `rwnd` vs `cwnd`: protects receiver vs controls network congestion.
- Nagle vs Clark: reduces tiny sends at sender vs avoids tiny window advertisements at receiver.

---

# References for technical verification

- [RFC 9293 – Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293.html) – TCP sequence numbers, acknowledgements, connection establishment and termination.
- [RFC 7323 – TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323.html) – TCP Window Scale option and its negotiation/limits.
