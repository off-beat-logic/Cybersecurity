# Networking Concepts

## OSI (Open Systems Interconnection) Model

* Describes how communications should occur in a computer network, framework of network communications.

### Layers

1. Physical Layer
	* **Physical connection** between devices, talks through 0s and 1s.
	* E.g.: Electrical, optical, and wireless signals.
2. Datalink layer
	* Protocol that enables **data transfer** between nodes on the **same network segment** (like computers connected to a network switch), like an agreement between them about how to communicate. 
	* E.g.: Ethernet (802.3), WiFi (802.11).
3. Networking Layer
	* Sending of data between networks. Handles logical addressing and routing (finding path to transfer the **network packets between diverse networks**).
	* E.g.: Internet Protocol (IP), Internet Control Message Protocol (ICMP), Virtual Private Network (VPN), IPSec, SSL/TLS VPN. 
4. Transport Layer
	* **End-to-end communication** between running applications on **different hosts** (Connection between web browser and web server). 
	* Functions: Flow control, segmentation, error correction.
	* E.g.: Transmission Control Protocol (TCP), User Datagram Protocol (UDP).
5. Session Layer
	* **Establish, maintain and synchronise communication** between applications running on different hosts.
	* Data synchronisation ensures that the data is sent in the right order.
	* E.g.: Network File System (NFS), Remote Procedure Call (RPC).
6. Presentation Layer
	* Acts like a **translator**, encoding binary to ASCII or Unicode.
	* E.g.: Multipurpose Internet Mail Extensions (MIME).
7. Application Layer
	* Provide **network services** directly to **end-user applications**.
	* E.g.: HTTP, FTP, DNS, POP3, SMTP, IMAP.

![OSI Model](./OSI.png)

## TCP/IP Model

![TCP/IP Model](./TCP-IP.png)

## IP Addresses and Subnets

* A unique identifier for hosts on **network**.
* 0 - network, 255 - broadcast
* Subnet mask of 255.255.255.0 can be written as /24, which implies that the leftmost 24 bits do not change across network (subnet). Subnet masks are used to identify the subnet, and obtain the network and host parts of an address.
* Private Address to connect within an intranet.

## UDP and TCP

* UDP - Connectionless protocol, TCP - connection-oriented protocol.
* Port numbers - a mechanism to determine the sending and receiving process, a virtual endpoint that identifies a specific application or service (web data to port 80/443, email to port 25/110).

