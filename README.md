# TCP-Deep-Dive
# 🚀 TCP Deep Dive – Complete Guide to Transmission Control Protocol

<p align="center">
  <img src="https://img.shields.io/badge/Computer%20Networks-TCP-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Advanced-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Protocol-Transport%20Layer-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Topic-Transmission%20Control%20Protocol-purple?style=for-the-badge" />
</p>

<p align="center">
  <b>Understand how TCP establishes connections, transfers data reliably, controls traffic, and terminates connections across networks.</b>
</p>

---

# 📚 Table of Contents

1. 🌐 Introduction to TCP
2. 🤔 What is TCP?
3. 🎯 Why Do We Need TCP?
4. 🏗️ TCP in the OSI and TCP/IP Models
5. ⚙️ Important Features of TCP
6. 🔌 TCP Connection Establishment
7. 🤝 Three-Way Handshake
8. 📦 TCP Segment Structure
9. 🔢 TCP Sequence and Acknowledgment Numbers
10. 📤 TCP Data Transmission
11. ✅ TCP Reliability and Error Recovery
12. ⚡ TCP Flow Control
13. 🚦 TCP Congestion Control
14. 🔄 TCP Connection Termination
15. ⏳ TCP States and State Transitions
16. 🪟 TCP Sliding Window
17. 🔁 TCP Retransmission
18. 📨 TCP Flags
19. 🔌 TCP Ports and Socket Communication
20. 🔀 TCP vs UDP
21. 🔐 TCP and TLS
22. 🌍 Complete Browser-to-Server Communication
23. 🛠️ TCP Troubleshooting Commands
24. 🔍 Wireshark TCP Analysis
25. 🚨 Common TCP Problems
26. 🎬 TCP Animation and Visual Learning
27. 🎯 TCP Interview Questions
28. 📝 TCP Summary
29. 📖 References

---

# 🌐 1. Introduction to TCP

Whenever we access a website, send an email, download a file, or connect to a remote server, data travels across networks.

But how does the sender ensure that data reaches the receiver correctly?

How does the receiver identify missing data?

How does the sender know whether the receiver has received the transmitted information?

The answer is **TCP – Transmission Control Protocol**.

TCP is one of the most important protocols used for reliable communication across IP networks.

### 💡 Simple Example

Suppose you download a file from a server.

The file is divided into smaller pieces called TCP segments.

```text
        FILE
          |
          v
   Divide into Segments
          |
          v
   Segment 1
   Segment 2
   Segment 3
   Segment 4
          |
          v
    Network Transfer
          |
          v
     Receiver
          |
          v
  Reassemble the Data
          |
          v
     Complete File
```

TCP helps provide reliable, ordered delivery of data between applications.

---

# 🤔 2. What is TCP?

**TCP stands for Transmission Control Protocol.**

TCP is a connection-oriented, reliable, full-duplex transport-layer protocol.

It operates over IP and provides communication between applications running on different devices.

### ⭐ Important Characteristics

- 🤝 Connection-oriented communication.
- 📦 Reliable data delivery.
- 🔢 Sequence numbering.
- ✅ Acknowledgment mechanism.
- 🔁 Retransmission of missing data.
- 🪟 Flow control.
- 🚦 Congestion control.
- 🔄 Ordered byte-stream delivery.
- 🔌 Port-based application communication.
- 🔐 Supports secure application protocols such as HTTPS through TLS.

### TCP Communication

```text
       SENDER
          |
          | TCP Segments
          v
       NETWORK
          |
          | TCP Segments
          v
      RECEIVER
          |
          v
   Reassembled Data
```

**Important:** TCP provides a reliable byte stream, not separate application messages. Application boundaries must be handled by the application protocol.

---

# 🎯 3. Why Do We Need TCP?

IP provides best-effort packet delivery.

It does not guarantee that packets will arrive, arrive only once, or arrive in order.

TCP adds mechanisms to provide reliable communication between applications.

### Without TCP Reliability

```text
Sender                    Receiver

Packet 1 ----------------> Packet 1
Packet 2 --------X         Missing
Packet 3 ----------------> Packet 3
Packet 4 ----------------> Packet 4
```

Packet 2 is lost during transmission.

The receiver detects the missing data through TCP sequence and acknowledgment mechanisms.

The sender can retransmit the missing data.

### With TCP

```text
Sender                    Receiver

Packet 1 ----------------> Received
Packet 2 --------X         Lost
Packet 3 ----------------> Received
                            |
                            v
                       Detect Gap
                            |
ACK / Duplicate ACK <-------|
                            |
Retransmit Packet 2 -------->
                            |
                            v
                       Data Recovered
```

### 🚀 Advantages of TCP

1. Reliable data delivery.
2. Ordered data delivery.
3. Error detection.
4. Retransmission of lost data.
5. Flow control.
6. Congestion control.
7. Full-duplex communication.
8. Application-to-application communication.

---

# 🏗️ 4. TCP in the OSI and TCP/IP Models

TCP belongs to the Transport Layer.

### OSI Model

| Layer | Name | Example |
|---|---|---|
| 7 | Application | HTTP, DNS, SMTP |
| 6 | Presentation | Data representation, encryption |
| 5 | Session | Session management |
| 4 | Transport | TCP, UDP |
| 3 | Network | IP, ICMP |
| 2 | Data Link | Ethernet, Wi-Fi |
| 1 | Physical | Cables, radio signals |

### TCP/IP Model

| Layer | Protocol Examples |
|---|---|
| Application | HTTP, HTTPS, DNS, SSH |
| Transport | TCP, UDP |
| Internet | IPv4, IPv6, ICMP |
| Network Access | Ethernet, Wi-Fi |

### TCP Position Diagram

```mermaid
flowchart TD
    A["🌐 Application Layer<br/>HTTP, HTTPS, SSH"] --> B["🚀 Transport Layer<br/>TCP"]
    B --> C["🌍 Internet Layer<br/>IP"]
    C --> D["🔌 Network Access Layer<br/>Ethernet / Wi-Fi"]

    style B fill:#dcfce7,stroke:#16a34a,color:#000
```

### Encapsulation

When application data is sent, each layer adds its own information.

```text
Application Data
       |
       v
TCP Segment
       |
       v
IP Packet
       |
       v
Ethernet Frame
       |
       v
Physical Transmission
```

At the receiving side, the process is reversed. This is called decapsulation.

---

# ⚙️ 5. Important Features of TCP

## 5.1 🤝 Connection-Oriented

TCP establishes a logical connection before transferring application data.

It normally uses a three-way handshake.

## 5.2 📦 Reliable Communication

TCP uses acknowledgments, sequence numbers, and retransmissions to recover from data loss.

## 5.3 🔢 Ordered Delivery

TCP delivers data to the receiving application in the correct byte order.

## 5.4 🪟 Flow Control

TCP prevents a sender from overwhelming the receiver's available buffer capacity.

## 5.5 🚦 Congestion Control

TCP adjusts its sending behavior to respond to network congestion.

## 5.6 🔄 Full-Duplex Communication

Both devices can send and receive data simultaneously.

```text
       CLIENT                  SERVER
          |                       |
          |------ DATA ---------->|
          |<----- DATA -----------|
          |------ DATA ---------->|
          |<----- DATA -----------|
          |                       |
```

## 5.7 🔍 Error Detection

TCP uses a checksum to detect corruption in the TCP header and data.

---

# 🔌 6. TCP Connection Establishment

Before normal application data transfer, TCP establishes a connection.

This process synchronizes the initial sequence numbers between both endpoints.

The process is called the **TCP Three-Way Handshake**.

### Why Is Connection Establishment Required?

- Synchronize sequence numbers.
- Confirm that both endpoints are reachable.
- Establish connection state.
- Negotiate supported TCP options.

---

# 🤝 7. TCP Three-Way Handshake

The three-way handshake is used to establish a TCP connection.

It involves three messages:

1. SYN
2. SYN-ACK
3. ACK

### Step 1 – SYN

The client sends a SYN segment to the server.

It requests a TCP connection and provides its initial sequence number.

### Step 2 – SYN-ACK

The server responds with SYN-ACK.

It acknowledges the client's SYN and provides its own initial sequence number.

### Step 3 – ACK

The client sends an ACK to acknowledge the server's SYN.

The connection is now established.

### 📊 Three-Way Handshake Diagram

```mermaid
sequenceDiagram
    participant C as 💻 Client
    participant S as 🖥️ Server

    C->>S: SYN (Seq = x)
    Note over C,S: Client requests connection

    S->>C: SYN-ACK (Seq = y, Ack = x+1)
    Note over C,S: Server acknowledges client

    C->>S: ACK (Ack = y+1)
    Note over C,S: Client acknowledges server

    Note over C,S: ✅ TCP Connection Established
```

### Simple Representation

```text
CLIENT                         SERVER
  |                               |
  | -------- SYN ---------------> |
  |                               |
  | <------ SYN + ACK ----------- |
  |                               |
  | -------- ACK ---------------> |
  |                               |
  |                               |
  |    CONNECTION ESTABLISHED     |
```

### Example with Sequence Numbers

Assume:

```text
Client Initial Sequence Number = 1000
Server Initial Sequence Number = 5000
```

| Step | Direction | Flags | Sequence Number | Acknowledgment |
|---|---|---|---:|---:|
| 1 | Client → Server | SYN | 1000 | — |
| 2 | Server → Client | SYN, ACK | 5000 | 1001 |
| 3 | Client → Server | ACK | 1001 | 5001 |

**Important:** SYN consumes one sequence number. The acknowledgment number indicates the next sequence number expected.

### What Happens If the Handshake Fails?

Possible reasons:

- Server is unavailable.
- Firewall blocks the connection.
- Destination port is closed.
- Network path is broken.
- Server backlog is full.
- Connection request is filtered or dropped.

---

# 📦 8. TCP Segment Structure

TCP divides its byte stream into segments for transmission.

A TCP segment consists of:

- TCP Header.
- TCP Data.

### TCP Header Structure

```text
  0                   15 16                  31
  +---------------------+---------------------+
  |   Source Port       |   Destination Port  |
  +---------------------+---------------------+
  |             Sequence Number               |
  +-------------------------------------------+
  |          Acknowledgment Number             |
  +-------+-------+---------------------------+
  | Data  | Flags |       Window Size          |
  | Offset|       |                            |
  +---------------------+---------------------+
  |       Checksum      |    Urgent Pointer    |
  +---------------------+---------------------+
  |              Options (if any)              |
  +-------------------------------------------+
  |                  Data                     |
  +-------------------------------------------+
```

### Important TCP Header Fields

| Field | Purpose |
|---|---|
| Source Port | Identifies the sending application endpoint |
| Destination Port | Identifies the receiving application endpoint |
| Sequence Number | Identifies the position of data in the byte stream |
| Acknowledgment Number | Indicates the next byte expected |
| Data Offset | Specifies the TCP header length |
| Flags | Controls connection and data-transfer behavior |
| Window Size | Advertises receiver's available capacity |
| Checksum | Detects corruption |
| Urgent Pointer | Used with the URG flag |
| Options | Carries negotiated TCP parameters |

### TCP Header Size

- Minimum TCP header: 20 bytes.
- Maximum TCP header: 60 bytes.
- TCP options may increase the header size.

---

# 🔢 9. TCP Sequence and Acknowledgment Numbers

Sequence and acknowledgment numbers help TCP track data.

## 9.1 Sequence Number

The sequence number identifies the position of the first data byte in a segment.

TCP numbers bytes, not packets.

Example:

```text
Segment 1:
Sequence Number = 1000
Data Length = 500 bytes

Segment 2:
Sequence Number = 1500
Data Length = 500 bytes
```

### Diagram

```text
TCP BYTE STREAM

|----------------|----------------|
1000           1500             2000
    Segment 1        Segment 2
    500 bytes        500 bytes
```

## 9.2 Acknowledgment Number

The acknowledgment number identifies the next byte the receiver expects.

Example:

```text
Received Bytes:
1000 - 1499

Acknowledgment:
1500
```

This means the receiver has received all bytes up to 1499 and expects byte 1500 next.

### Sequence and ACK Diagram

```text
SENDER                         RECEIVER
  |                                |
  |---- Seq=1000, 500 bytes ------>|
  |                                |
  |<----------- ACK=1500 ----------|
  |                                |
  |---- Seq=1500, 500 bytes ------>|
  |                                |
  |<----------- ACK=2000 ----------|
```

### Important Points

- Sequence numbers identify byte positions.
- ACK numbers identify the next expected byte.
- SYN consumes one sequence number.
- FIN consumes one sequence number.
- Pure ACK segments normally do not consume sequence space.

---

# 📤 10. TCP Data Transmission

After the handshake, the two endpoints can exchange application data.

TCP divides the application byte stream into segments.

The receiving TCP implementation reassembles the stream before delivering it to the application.

### Data Transfer Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: Data Segment (Seq=1000)
    S-->>C: ACK=1500

    C->>S: Data Segment (Seq=1500)
    S-->>C: ACK=2000

    C->>S: Data Segment (Seq=2000)
    S-->>C: ACK=2500

    Note over C,S: Data transferred reliably
```

### TCP Data Flow

```text
APPLICATION DATA
       |
       v
TCP BYTE STREAM
       |
       v
DIVIDE INTO SEGMENTS
       |
       v
ADD TCP HEADERS
       |
       v
SEND THROUGH IP
       |
       v
RECEIVER TCP
       |
       v
REASSEMBLE BYTE STREAM
       |
       v
APPLICATION RECEIVES DATA
```

---

# ✅ 11. TCP Reliability and Error Recovery

TCP provides reliable data transfer using several mechanisms.

### Important Mechanisms

1. Sequence numbers.
2. Acknowledgments.
3. Checksums.
4. Retransmissions.
5. Duplicate acknowledgment handling.
6. Timers.

### What Happens When Data Is Lost?

Suppose the sender transmits three segments.

```text
SENDER                      RECEIVER

Segment 1 ----------------> Received
Segment 2 --------X         Lost
Segment 3 ----------------> Received

                            Missing data detected
```

The receiver may send duplicate acknowledgments indicating the next byte it still expects.

The sender can retransmit the missing data.

### Retransmission Flowchart

```mermaid
flowchart TD
    A["📤 Sender Transmits Segment"] --> B["⏳ Wait for ACK"]
    B --> C{"ACK Received?"}

    C -->|Yes| D["Continue Transmission"]
    C -->|No| E["Check Retransmission Conditions"]

    E --> F{"RTO Expired?"}
    F -->|Yes| G["🔁 Retransmit Data"]
    F -->|No| H["Process Other ACKs"]

    G --> B
    H --> C

    style G fill:#fef3c7,stroke:#d97706,color:#000
    style D fill:#dcfce7,stroke:#16a34a,color:#000
```

### Retransmission Timeout (RTO)

RTO is the retransmission timeout used by TCP.

If the sender does not receive an appropriate acknowledgment before the retransmission timer expires, it may retransmit outstanding data.

### Duplicate ACKs

Duplicate ACKs can indicate that data is missing.

TCP implementations may use duplicate ACK patterns and other signals to trigger fast retransmission.

**Important:** Retransmission behavior depends on TCP implementation and congestion-control algorithms.

---

# ⚡ 12. TCP Flow Control

Flow control prevents a fast sender from overwhelming a slow receiver.

TCP uses a mechanism called the **Receiver Window (rwnd)**.

The receiver advertises how much additional data it can accept.

### Example

Suppose:

```text
Receiver Buffer Capacity = 10000 bytes
Currently Available = 4000 bytes
```

The receiver advertises a receive window of approximately:

```text
rwnd = 4000 bytes
```

The sender must respect the advertised receive window.

### Flow Control Diagram

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver

    S->>R: Data Segment
    R-->>S: ACK + Window = 4000

    Note over S: Sender limits outstanding data

    S->>R: Data within advertised window
    R-->>S: ACK + Updated Window
```

### Zero Window

If the receiver has no available buffer capacity, it may advertise a zero window.

```text
Receiver Window = 0
```

The sender temporarily stops sending normal data.

TCP uses zero-window probing to check when the receiver can accept more data.

### Benefits

- Prevents receiver buffer overflow.
- Adjusts transmission to receiver capacity.
- Supports communication between devices with different processing speeds.

---

# 🚦 13. TCP Congestion Control

Flow control protects the receiver.

Congestion control protects the network from excessive traffic.

TCP uses a congestion window called `cwnd`.

### Important TCP Congestion Control Concepts

| Term | Meaning |
|---|---|
| cwnd | Congestion window |
| rwnd | Receiver advertised window |
| ssthresh | Slow-start threshold |
| MSS | Maximum Segment Size |
| RTT | Round-Trip Time |
| RTO | Retransmission Timeout |

The sender's usable sending window is generally limited by:

```text
Sending Window = min(cwnd, rwnd)
```

### 13.1 Slow Start

TCP begins with a congestion window and increases it as acknowledgments arrive.

Traditionally, the congestion window grows approximately exponentially per RTT during slow start, subject to implementation and limits.

### 13.2 Congestion Avoidance

After reaching the slow-start threshold, TCP generally increases its congestion window more cautiously.

A common conceptual model is additive increase.

### 13.3 Congestion Response

When congestion is detected, TCP reduces its sending rate.

Different congestion-control algorithms use different strategies.

### Congestion Control Diagram

```mermaid
flowchart TD
    A["TCP Connection Starts"] --> B["Slow Start"]
    B --> C{"Reached ssthresh?"}
    C -->|No| B
    C -->|Yes| D["Congestion Avoidance"]
    D --> E{"Congestion Detected?"}
    E -->|No| D
    E -->|Yes| F["Reduce Sending Rate"]
    F --> G["Recovery"]
    G --> D

    style B fill:#dbeafe,stroke:#2563eb,color:#000
    style D fill:#dcfce7,stroke:#16a34a,color:#000
    style F fill:#fee2e2,stroke:#dc2626,color:#000
```

### Slow Start vs Congestion Avoidance

| Feature | Slow Start | Congestion Avoidance |
|---|---|---|
| Purpose | Increase sending capacity rapidly | Increase sending capacity cautiously |
| Growth | Approximately exponential per RTT | Generally approximately linear |
| Control | Congestion window | Congestion window |
| Transition | Reaching threshold or other conditions | Continues until congestion response |

**Note:** Modern TCP congestion-control algorithms differ. This is a conceptual explanation rather than a complete description of every implementation.

---

# 🔄 14. TCP Connection Termination

TCP connections are normally closed using a four-segment exchange involving FIN and ACK flags.

Each direction of communication is closed independently.

### Four-Step Connection Termination

1. Client sends FIN.
2. Server acknowledges with ACK.
3. Server sends FIN when ready to close its direction.
4. Client acknowledges with ACK.

### 📊 TCP Four-Way Handshake

```mermaid
sequenceDiagram
    participant C as 💻 Client
    participant S as 🖥️ Server

    C->>S: FIN
    Note over C: Client closes its sending direction

    S-->>C: ACK
    Note over S: Server acknowledges FIN

    S->>C: FIN
    Note over S: Server closes its sending direction

    C-->>S: ACK
    Note over C: Client acknowledges FIN

    Note over C,S: Connection closed after TCP state processing
```

### Simple Representation

```text
CLIENT                         SERVER
  |                               |
  | -------- FIN ---------------> |
  |                               |
  | <-------- ACK --------------- |
  |                               |
  | <-------- FIN --------------- |
  |                               |
  | -------- ACK ---------------> |
  |                               |
  |       CONNECTION CLOSED      |
```

**Important:** TCP supports half-close. One endpoint can stop sending while continuing to receive data.

---

# ⏳ 15. TCP States and State Transitions

TCP maintains connection states to track the lifecycle of a connection.

### Important TCP States

| State | Meaning |
|---|---|
| CLOSED | No active connection |
| LISTEN | Waiting for connection requests |
| SYN-SENT | SYN has been sent |
| SYN-RECEIVED | SYN received and SYN-ACK sent |
| ESTABLISHED | Connection established |
| FIN-WAIT-1 | FIN sent; waiting for acknowledgment or peer FIN |
| FIN-WAIT-2 | FIN acknowledged; waiting for peer FIN |
| CLOSE-WAIT | Peer FIN received; local application has not completed closing |
| CLOSING | Both endpoints sent FIN before completing acknowledgment |
| LAST-ACK | Waiting for acknowledgment of the local FIN |
| TIME-WAIT | Waiting to ensure old segments expire and final ACK can be retransmitted if needed |

### TCP Connection State Diagram

```mermaid
stateDiagram-v2
    [*] --> CLOSED

    CLOSED --> LISTEN: Passive open
    CLOSED --> SYN_SENT: Active open

    LISTEN --> SYN_RECEIVED: Receive SYN
    SYN_SENT --> ESTABLISHED: Receive SYN-ACK and send ACK
    SYN_RECEIVED --> ESTABLISHED: Receive ACK

    ESTABLISHED --> FIN_WAIT_1: Active close
    ESTABLISHED --> CLOSE_WAIT: Receive FIN

    FIN_WAIT_1 --> FIN_WAIT_2: Receive ACK
    FIN_WAIT_1 --> CLOSING: Receive FIN
    FIN_WAIT_2 --> TIME_WAIT: Receive FIN

    CLOSE_WAIT --> LAST_ACK: Local close
    CLOSING --> TIME_WAIT: Receive ACK
    LAST_ACK --> CLOSED: Receive ACK
    TIME_WAIT --> CLOSED: Timer expires
```

### What is TIME-WAIT?

TIME-WAIT is a TCP state used after active connection closure.

It helps:

- Allow delayed segments from an old connection to expire.
- Ensure the final ACK can be retransmitted if required.

### What is CLOSE-WAIT?

CLOSE-WAIT indicates that the peer has closed its sending direction, but the local application has not yet closed its side.

A large number of CLOSE-WAIT connections can indicate that an application is not closing sockets properly.

---

# 🪟 16. TCP Sliding Window

TCP uses a sliding-window mechanism to manage how much data can be sent before acknowledgment is required.

It allows multiple segments to be outstanding rather than waiting for an acknowledgment after every individual segment.

### Example

Assume the sender can transmit four segments within its current sending window.

```text
SENDER WINDOW

+----------+----------+----------+----------+
| Segment1 | Segment2 | Segment3 | Segment4 |
+----------+----------+----------+----------+
     |          |          |          |
     +----------+----------+----------+
                       |
                       v
                    RECEIVER
                       |
                       v
                  ACK RECEIVED
                       |
                       v
                WINDOW MOVES FORWARD
```

### Sliding Window Diagram

```mermaid
flowchart TD
    A["📤 Send Data Within Window"] --> B["📥 Receiver Gets Data"]
    B --> C["📨 Receiver Sends ACK"]
    C --> D["Window Advances"]
    D --> E{"More Data Available?"}
    E -->|Yes| A
    E -->|No| F["Wait for Application Data"]

    style D fill:#dcfce7,stroke:#16a34a,color:#000
```

### Benefits

- Improves network utilization.
- Allows multiple outstanding segments.
- Reduces unnecessary waiting.
- Supports efficient data transfer.

---

# 🔁 17. TCP Retransmission

Retransmission occurs when TCP determines that previously transmitted data may not have reached the receiver.

### Common Reasons

- Packet loss.
- Network congestion.
- Transmission errors.
- Delayed acknowledgments.
- Network interruptions.

### Two Important Retransmission Mechanisms

**1. Timeout Retransmission**

The retransmission timer expires before the required acknowledgment arrives.

TCP retransmits outstanding data.

**2. Fast Retransmission**

TCP can retransmit data after receiving enough duplicate acknowledgments or other loss indications, without waiting for the RTO to expire.

### Example

```text
SENDER                         RECEIVER

Segment 1 -------------------> Received

Segment 2 --------X             Lost

Segment 3 -------------------> Received

ACK -------------------------> Duplicate ACK

ACK -------------------------> Duplicate ACK

ACK -------------------------> Duplicate ACK

Retransmit Segment 2 --------> Received
```

**Note:** The exact fast-retransmit conditions depend on the TCP implementation and algorithm.

---

# 📨 18. TCP Flags

TCP flags control connection establishment, termination, and other communication behavior.

### Important TCP Flags

| Flag | Full Form | Purpose |
|---|---|---|
| SYN | Synchronize | Establishes and synchronizes a connection |
| ACK | Acknowledgment | Acknowledges received data or control information |
| FIN | Finish | Closes one direction of communication |
| RST | Reset | Aborts or rejects a connection |
| PSH | Push | Requests prompt delivery of data to the application |
| URG | Urgent | Indicates urgent data pointer information |
| ECE | ECN Echo | Signals ECN-related congestion information |
| CWR | Congestion Window Reduced | Indicates congestion-window response |
| NS | Nonce Sum | Historical ECN-related flag |

### Common TCP Flag Combinations

| Combination | Meaning |
|---|---|
| SYN | Connection request |
| SYN + ACK | Connection acknowledgment |
| ACK | Acknowledgment |
| FIN + ACK | Connection closing |
| RST | Reset connection |
| PSH + ACK | Common data-bearing segment |
| FIN | Close sending direction |

### TCP Handshake Flags

```text
Step 1: SYN
Step 2: SYN + ACK
Step 3: ACK
```

### TCP Termination Flags

```text
Step 1: FIN
Step 2: ACK
Step 3: FIN
Step 4: ACK
```

---

# 🔌 19. TCP Ports and Socket Communication

TCP uses port numbers to identify application endpoints.

An IP address identifies a host's network interface or destination.

A TCP port identifies an application endpoint on that host.

### Common TCP Ports

| Port | Service |
|---:|---|
| 20 | FTP data (traditional active FTP) |
| 21 | FTP control |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS over TCP |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 445 | SMB |
| 587 | SMTP submission |
| 993 | IMAPS |
| 995 | POP3S |

### What is a TCP Socket?

A TCP socket represents an endpoint used for network communication.

A TCP connection is identified by a four-tuple:

```text
Source IP
Source Port
Destination IP
Destination Port
```

The protocol is TCP.

### Example

```text
Client:
IP Address: 192.0.2.10
Port: 51500

Server:
IP Address: 198.51.100.20
Port: 443
```

Connection:

```text
192.0.2.10:51500
        |
        v
198.51.100.20:443
```

The client port is commonly an ephemeral port selected by the operating system.

---

# 🔀 20. TCP vs UDP

TCP and UDP are both transport-layer protocols.

However, they provide different services.

### Comparison

| Feature | TCP | UDP |
|---|---|---|
| Full Form | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable byte-stream service | Best-effort datagram service |
| Acknowledgment | Yes, when required | No built-in ACK mechanism |
| Ordering | Ordered delivery | No ordering guarantee |
| Retransmission | Supported | Not built in |
| Flow Control | Yes | No built-in transport flow control |
| Congestion Control | Yes | No built-in transport congestion control |
| Header Size | Minimum 20 bytes | 8 bytes |
| Data Format | Byte stream | Message-oriented datagrams |
| Speed/Overhead | More transport overhead | Lower transport overhead |

### TCP Use Cases

- HTTPS.
- SSH.
- Email transfer.
- File transfer.
- Database connections.
- Remote administration.

### UDP Use Cases

- DNS queries in common configurations.
- Real-time voice and video.
- Online gaming.
- DHCP.
- QUIC transport.

### Diagram

```mermaid
flowchart TD
    A["Transport Layer"] --> B["TCP"]
    A --> C["UDP"]

    B --> D["Reliable Byte Stream"]
    B --> E["Connection-Oriented"]
    B --> F["Ordered Delivery"]

    C --> G["Datagram Communication"]
    C --> H["Connectionless"]
    C --> I["No Built-in Retransmission"]

    style B fill:#dcfce7,stroke:#16a34a,color:#000
    style C fill:#dbeafe,stroke:#2563eb,color:#000
```

**Important:** UDP is not inherently faster in every situation. Performance depends on the application, network conditions, and protocol design.

---

# 🔐 21. TCP and TLS

TCP provides reliable transport communication, but it does not encrypt application data.

TLS (Transport Layer Security) provides encryption and authentication for application communication.

HTTPS commonly uses HTTP over TLS over TCP.

### HTTPS Communication Stack

```text
HTTP
  |
  v
TLS
  |
  v
TCP
  |
  v
IP
```

### TLS Handshake Overview

A typical TLS 1.3 handshake includes:

1. ClientHello.
2. ServerHello.
3. Key agreement and authentication messages.
4. Secure application data.

TLS 1.3 can complete its main handshake in approximately one round trip under normal conditions.

### TCP + TLS Diagram

```mermaid
sequenceDiagram
    participant C as 💻 Client
    participant S as 🖥️ Server

    C->>S: TCP SYN
    S-->>C: TCP SYN-ACK
    C->>S: TCP ACK

    Note over C,S: TCP Connection Established

    C->>S: TLS ClientHello
    S-->>C: TLS ServerHello and Authentication
    C->>S: Finished
    S-->>C: Finished

    Note over C,S: Secure Communication Established

    C->>S: HTTPS Request
    S-->>C: HTTPS Response
```

**Important:** This is a simplified TLS 1.3 flow. TLS 1.2 and other configurations have different handshake details.

---

# 🌍 22. Complete Browser-to-Server Communication

Let's understand what happens when you enter:

```text
https://www.example.com
```

### Step 1 – URL Entry

The user enters the website address.

### Step 2 – DNS Resolution

The browser obtains an IP address using DNS, unless it already has a valid answer.

### Step 3 – TCP Three-Way Handshake

The browser establishes a TCP connection with the server.

```text
SYN → SYN-ACK → ACK
```

### Step 4 – TLS Handshake

The browser and server establish encryption and authenticate the server.

### Step 5 – HTTP Request

The browser sends an HTTP request over the secure connection.

### Step 6 – Server Processing

The web server processes the request.

### Step 7 – HTTP Response

The server returns the requested content.

### Step 8 – Browser Rendering

The browser displays the webpage.

### Complete Flowchart

```mermaid
flowchart TD
    A["👤 User Enters URL"] --> B["🌐 Browser"]
    B --> C["🔎 DNS Resolution"]
    C --> D["📍 Obtain Server IP"]
    D --> E["🤝 TCP Three-Way Handshake"]
    E --> F["🔐 TLS Handshake"]
    F --> G["📨 HTTP Request"]
    G --> H["🖥️ Web Server"]
    H --> I["⚙️ Application Processing"]
    I --> J["🗄️ Database (If Required)"]
    J --> K["📦 HTTP Response"]
    K --> L["🎨 Browser Renders Website"]

    style C fill:#fef3c7,stroke:#d97706,color:#000
    style E fill:#dbeafe,stroke:#2563eb,color:#000
    style F fill:#dcfce7,stroke:#16a34a,color:#000
    style L fill:#dcfce7,stroke:#16a34a,color:#000
```

**Note:** This describes HTTPS over TCP. HTTP/3 uses QUIC over UDP instead of TCP.

---

# 🛠️ 23. TCP Troubleshooting Commands

Network engineers use several commands to troubleshoot TCP connections.

## 23.1 ping

Tests IP connectivity using ICMP Echo messages.

```bash
ping google.com
```

**Purpose:**
- Check basic network reachability.
- Observe packet loss.
- Measure round-trip time.

**Note:** Ping does not test whether a specific TCP port is open.

## 23.2 telnet

Can test whether a TCP connection can be established to a particular host and port.

```bash
telnet example.com 443
```

## 23.3 nc (Netcat)

Test a TCP port:

```bash
nc -vz example.com 443
```

Test a TCP connection:

```bash
nc -v example.com 80
```

## 23.4 curl

Make an HTTP request and inspect connection behavior.

```bash
curl -v https://example.com
```

Test a particular destination port:

```bash
curl -v telnet://example.com:443
```

## 23.5 ss

View TCP socket information on Linux.

```bash
ss -t
```

Show listening TCP ports:

```bash
ss -tln
```

Show established TCP connections:

```bash
ss -tn state established
```

## 23.6 netstat

Display network connections.

```bash
netstat -an
```

Windows:

```cmd
netstat -ano
```

Show listening ports:

```cmd
netstat -ano | findstr LISTENING
```

## 23.7 traceroute / tracert

Trace the network path.

Linux:

```bash
traceroute google.com
```

Windows:

```cmd
tracert google.com
```

**Note:** These tools commonly use ICMP or UDP probes by default. They do not necessarily trace a TCP connection.

## 23.8 TCP SYN Probe with nmap

Check whether a TCP port is open:

```bash
nmap -sS -p 443 example.com
```

This requires appropriate authorization and may require elevated privileges.

### Useful Commands Summary

| Command | Purpose |
|---|---|
| `ping` | Test basic IP reachability |
| `telnet host port` | Test TCP connection |
| `nc -vz host port` | Test TCP port connectivity |
| `curl -v` | Inspect application connection |
| `ss -tln` | Show listening TCP sockets |
| `netstat -ano` | Show network connections on Windows |
| `traceroute` | Trace network path |
| `nmap -sS` | TCP SYN port scanning |

---

# 🔍 24. Wireshark TCP Analysis

Wireshark is a network protocol analyzer.

It allows engineers to inspect TCP packets and understand connection behavior.

### What Can We Observe in Wireshark?

- TCP three-way handshake.
- TCP sequence numbers.
- Acknowledgment numbers.
- Retransmissions.
- Duplicate ACKs.
- Window size.
- TCP resets.
- Connection termination.

### Useful Wireshark Filters

Display all TCP packets:

```text
tcp
```

Display SYN packets:

```text
tcp.flags.syn == 1
```

Display SYN-ACK packets:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

Display FIN packets:

```text
tcp.flags.fin == 1
```

Display RST packets:

```text
tcp.flags.reset == 1
```

Display retransmissions:

```text
tcp.analysis.retransmission
```

Display duplicate ACKs:

```text
tcp.analysis.duplicate_ack
```

Display traffic involving port 443:

```text
tcp.port == 443
```

Display a specific connection:

```text
tcp.stream eq 0
```

### TCP Handshake in Wireshark

```text
Packet 1: SYN
Packet 2: SYN, ACK
Packet 3: ACK
Packet 4: Application Data
Packet 5: Application Data
Packet 6: FIN, ACK
```

### Why Wireshark Is Important

- Helps identify packet loss.
- Helps troubleshoot retransmissions.
- Shows connection establishment.
- Helps identify unexpected resets.
- Helps analyze network performance.

---

# 🚨 25. Common TCP Problems

TCP connections can experience several problems.

### 25.1 Connection Timeout

The connection request does not receive a response within the expected time.

Possible causes:
- Firewall filtering.
- Server unavailable.
- Network failure.
- Routing problems.

### 25.2 Connection Refused

The destination host or an intermediate device actively rejects the connection.

A common reason is that no application is listening on the requested port.

### 25.3 Connection Reset

A TCP RST segment abruptly terminates or rejects a connection.

Possible causes:
- Application closes the connection unexpectedly.
- Server resets the socket.
- Firewall or middlebox injects a reset.
- Connection is no longer valid.

### 25.4 Packet Loss

Some TCP segments fail to reach their destination.

TCP may retransmit missing data.

### 25.5 High Latency

Large round-trip time can increase application response time and reduce TCP throughput.

### 25.6 Slow Data Transfer

Possible causes:
- Packet loss.
- Network congestion.
- Small receive window.
- High latency.
- Server limitations.
- Insufficient bandwidth.

### Troubleshooting Flowchart

```mermaid
flowchart TD
    A["TCP Connection Problem"] --> B{"Connection Established?"}

    B -->|No| C["Check IP and Port"]
    C --> D["Check Firewall"]
    D --> E["Check Server Listening State"]

    B -->|Yes| F{"Data Transfer Working?"}

    F -->|No| G["Inspect Retransmissions"]
    G --> H["Check Packet Loss and Latency"]
    H --> I["Check Window and Congestion"]

    F -->|Yes| J["Check Application Performance"]

    E --> K["Resolve Connectivity Issue"]
    I --> K
    J --> L["Investigate Application Layer"]

    style A fill:#fee2e2,stroke:#dc2626,color:#000
    style K fill:#dcfce7,stroke:#16a34a,color:#000
```

---

# 🎬 26. TCP Animation and Visual Learning

Animations make TCP connection establishment and data transfer easier to understand.

### 🎞️ Recommended TCP Animations

**1. TCP Three-Way Handshake**

```text
Client                     Server

  |                          |
  |-------- SYN -----------> |
  |                          |
  | <----- SYN + ACK ------- |
  |                          |
  |-------- ACK -----------> |
  |                          |
  |  CONNECTION ESTABLISHED  |
```

**2. TCP Data Transmission**

```text
Sender                     Receiver

  |---- Segment 1 ---------> |
  | <------- ACK ----------- |
  |---- Segment 2 ---------> |
  | <------- ACK ----------- |
  |---- Segment 3 ---------> |
  | <------- ACK ----------- |
```

**3. TCP Retransmission**

```text
Sender                     Receiver

  |---- Segment 1 ---------> |
  |---- Segment 2 ----X      |
  |---- Segment 3 ---------> |
  |                          |
  | <---- Duplicate ACK ---- |
  |                          |
  |---- Retransmit Segment 2>|
```

**4. TCP Four-Way Termination**

```text
Client                     Server

  |-------- FIN -----------> |
  | <------- ACK ----------- |
  | <------- FIN ----------- |
  |-------- ACK -----------> |
```

### 📁 Recommended GitHub Repository Structure

```text
TCP-Deep-Dive/
│
├── README.md
│
└── assets/
    ├── tcp-handshake.gif
    ├── tcp-data-transfer.gif
    ├── tcp-retransmission.gif
    ├── tcp-flow-control.gif
    ├── tcp-congestion-control.gif
    ├── tcp-termination.gif
    ├── tcp-header.png
    └── tcp-state-diagram.png
```

### Embed GIF Animation in README

After uploading the GIF files into the `assets` folder, use:

```html
<p align="center">
  <img
    src="assets/tcp-handshake.gif"
    width="800"
    alt="TCP three-way handshake animation"
  />
</p>
```

### Embed Multiple GIFs

```html
<p align="center">
  <img src="assets/tcp-data-transfer.gif" width="700" alt="TCP data transfer" />
</p>

<p align="center">
  <img src="assets/tcp-retransmission.gif" width="700" alt="TCP retransmission" />
</p>

<p align="center">
  <img src="assets/tcp-flow-control.gif" width="700" alt="TCP flow control" />
</p>

<p align="center">
  <img src="assets/tcp-congestion-control.gif" width="700" alt="TCP congestion control" />
</p>

<p align="center">
  <img src="assets/tcp-termination.gif" width="700" alt="TCP connection termination" />
</p>
```

**Note:** Mermaid diagrams render directly in GitHub. The GIF references require actual GIF files uploaded to the repository. You can create animations with PowerPoint, Canva, or an animation editor and export them as GIFs.

---

# 🎯 27. Important TCP Interview Questions

## 🟢 Basic Questions

**Q1. What is TCP?**

TCP stands for Transmission Control Protocol. It provides reliable, ordered, connection-oriented communication between applications.

**Q2. At which OSI layer does TCP operate?**

Transport Layer – Layer 4.

**Q3. Is TCP connection-oriented or connectionless?**

TCP is connection-oriented.

**Q4. What is the TCP three-way handshake?**

It is the process used to establish a TCP connection using SYN, SYN-ACK, and ACK.

**Q5. What is the TCP four-way handshake?**

It is the common connection-termination process using FIN and ACK segments.

**Q6. What is a TCP segment?**

A TCP segment contains a TCP header and an optional amount of application data.

**Q7. What is a TCP port?**

A TCP port identifies an application endpoint on a host.

## 🟡 Intermediate Questions

**Q8. What is a sequence number?**

It identifies the position of data bytes in the TCP stream.

**Q9. What is an acknowledgment number?**

It identifies the next byte expected by the receiver.

**Q10. What is TCP flow control?**

It prevents a sender from overwhelming the receiver by using the advertised receive window.

**Q11. What is congestion control?**

It adjusts the sender's transmission behavior to respond to network congestion.

**Q12. What is a sliding window?**

It allows multiple bytes of data to be outstanding before acknowledgment is received.

**Q13. What is retransmission?**

It is the process of sending data again when TCP determines that previously transmitted data may have been lost.

**Q14. What is MSS?**

Maximum Segment Size is the maximum amount of TCP payload that can be carried in a segment, excluding TCP and IP headers.

**Q15. What is RTT?**

Round-Trip Time is the time taken for a signal or packet to travel to a destination and for a response to return.

## 🔴 Advanced Questions

**Q16. What is the difference between flow control and congestion control?**

Flow control protects the receiver; congestion control protects the network.

**Q17. What is TIME-WAIT?**

It is a TCP state that helps ensure delayed segments expire and the final ACK can be retransmitted if necessary.

**Q18. What is CLOSE-WAIT?**

It indicates that the peer has closed its sending direction, while the local application has not yet completed closing.

**Q19. What is a TCP RST packet?**

A reset segment abruptly rejects or terminates a TCP connection.

**Q20. What is the difference between TCP and UDP?**

TCP provides reliable ordered byte-stream communication, while UDP provides connectionless datagram communication without built-in retransmission or ordering.

**Q21. What is a zero window?**

It is an advertised receive-window value indicating that the receiver currently cannot accept additional data.

**Q22. What is fast retransmission?**

It is a mechanism that retransmits potentially lost data based on loss indications without waiting for the retransmission timeout.

**Q23. What is the TCP checksum?**

It detects corruption in TCP segments using a checksum calculation that includes an IP pseudo-header.

**Q24. What happens when a TCP connection is refused?**

The destination may send a TCP RST, often because no service is listening on the requested port.

**Q25. What is Nagle's algorithm?**

It is a TCP mechanism that can reduce the number of small packets by combining data under certain conditions.

**Q26. What is delayed acknowledgment?**

It is a mechanism that allows a receiver to delay some acknowledgments briefly, potentially acknowledging multiple segments together.

**Q27. What is TCP Fast Open?**

It is an extension that can allow data to be sent during connection establishment under supported conditions.

**Q28. What is the difference between rwnd and cwnd?**

rwnd is the receiver-advertised window; cwnd is the sender's congestion window.

**Q29. Does TCP encrypt data?**

No. TCP itself does not provide encryption. TLS can provide encryption and authentication above TCP.

**Q30. What happens after TCP establishes a connection for HTTPS?**

A TLS handshake normally takes place before protected HTTP application data is exchanged.

---

# 📝 28. TCP Summary – Important Concepts

| Concept | Key Point |
|---|---|
| TCP | Transmission Control Protocol |
| OSI Layer | Layer 4 – Transport |
| Connection | Connection-oriented |
| Reliability | ACK, sequence numbers, retransmission |
| Handshake | SYN → SYN-ACK → ACK |
| Termination | FIN and ACK exchange |
| Sequence Number | Position of bytes in the stream |
| ACK Number | Next expected byte |
| Flow Control | Receiver protection |
| Congestion Control | Network congestion response |
| rwnd | Receiver window |
| cwnd | Congestion window |
| Sliding Window | Allows multiple outstanding bytes |
| MSS | Maximum Segment Size |
| RTO | Retransmission Timeout |
| TIME-WAIT | TCP connection-closing state |
| TCP Header | Minimum 20 bytes |
| UDP Header | 8 bytes |
| TCP Data | Ordered byte stream |
| TLS | Provides encryption above TCP |

### ⭐ Most Important TCP Flow

```text
👤 CLIENT
    |
    v
🔌 TCP CONNECTION REQUEST
    |
    v
🤝 THREE-WAY HANDSHAKE
    |
    v
📤 DATA TRANSMISSION
    |
    v
🔢 SEQUENCE NUMBERS
    |
    v
✅ ACKNOWLEDGMENTS
    |
    v
⚡ FLOW CONTROL
    |
    v
🚦 CONGESTION CONTROL
    |
    v
🔄 FOUR-WAY TERMINATION
    |
    v
🏁 CONNECTION CLOSED
```

### 📌 Final Concept

```text
APPLICATION DATA
       |
       v
      TCP
       |
       v
      IP
       |
       v
    NETWORK
       |
       v
    RECEIVER
       |
       v
RELIABLE BYTE STREAM
```

TCP is one of the fundamental building blocks of reliable internet communication.

Understanding TCP helps you understand how websites, servers, applications, and networks exchange information.

---

# 📖 29. References and Further Learning

- 🌐 [Cloudflare – What is TCP?](https://www.cloudflare.com/learning/ddos/glossary/tcp-ip/)
- 📘 [RFC 9293 – Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)
- 📘 [RFC 5681 – TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681)
- 📘 [RFC 6298 – Computing TCP's Retransmission Timer](https://www.rfc-editor.org/rfc/rfc6298)
- 📘 [RFC 7323 – TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323)
- 🔐 [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- 🔍 [Wireshark Documentation](https://www.wireshark.org/docs/)
- 🛠️ [Nmap Reference Guide](https://nmap.org/book/man.html)

---

<p align="center">
  <b>🚀 TCP – The Foundation of Reliable Network Communication!</b>
</p>

<p align="center">
  Made with ❤️ for Computer Networks Learners
</p>

<p align="center">
  ⭐ If this guide helped you, consider starring the repository!
</p>
