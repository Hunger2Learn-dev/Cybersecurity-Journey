# Day 04 Computer Networking Fundamental

## 1. What is a computer network?

Computer network is the group of interconnected computers which communicate and shared the information or resources.

## 2. What is an IP address?

An IP address is the numerical address which helps to identify or communicate over an IP network.

## 3. What is the difference between a public IP and private IP?

The difference between public IP and private IP are:

Public IP :
-It is a globally IP address used to communicate across internet.

Private IP:
-It is an IP address used within a private network , such as home or office network.

## 4. What is DNS, and why do we need it?

DNS stands for Domain Name System which translate human-readable domain name into IP address.
We need it to translate the domanin name into IP address.

## 5. What is a port in networking?

In networking, Port is the logical communicaiton endpoints of network which identifies the particular application or services on a device.

## 6. What is the difference between an IP address and a port number?

The difference between an IP address and a port number are:-

IP address:
-It helps to identify or communicate over IP network.

Port number:
-It helps to identify the particular communication endpoints on a device.

Example:
IP address is Hotel address.
Port number is Hotel room.

## 7. What is TCP?

TCP stands for Transmission Control Protocol is connection-oriented transport layer which establishes connection. It has reliable delivery, ordered delivery and retransmission of lost data.

## 8. What is UDP?

UDP stands for User Datagram Protocol which sends data without establish connection. It has no built-in reliable delivery, no built-in oredered delivery and no built-in retransmission of lost data.It is connectionless transport layer.

## 9. What is the main difference between TCP and UDP?

The main difference between TCP and UDP are:

TCP :
-It stands for Transmission Control Protocol.
-It has reliable delivery.
-It has ordered delivery.
-It has retransmission of lost data.

UDP:
-It stands for User Datagram Protocol.
-no built-in reliable delivery.
-no built-in ordered delivery.
-no built-in retransmission of lost data.

## 10. Why is TCP called a reliable protocol?

TCP is called a reliable protocol because:
-It provides reliable delivery with help of acknowlegement, sequence number, error detection and retransmission of lost data.
-It also provides data ordered.

## 11. What is OSI model?

OSI model is conceptual reference model which helps to understand how computers communicate and exchange with each others.

## 12. What are the seven layers of OSI model?

The seven layers of OSI model are:
- Application 
- Presentation
- Session
- Transport
- Network
- Data-link
- Physical

## 13. Which OSI layer uses TCP and UDP?

Transport layer uses TCP and UDP.

## 14. Which OSI layer uses IP address and MAC address?

Network layer uses IP address.
Data-link layer uses MAC address.

## 15. What is a TCP three-way handshake?

A TCP three-way handshake is:
-SYN : Clients requests a TCP connection.
-SYN-ACK : Server acknowledges requests and reponses its own SYN.
-ACK: Clients acknowledges server's response.

## 16. What are SYN, SYN-ACK and ACK?

SYN : Clients requests a TCP connection.
SYN-ACK : Server acknowledges requests and reponses its onw SYN.
ACK: Clients acknowledges server's response.

## 17. What is TCP retransmission?

TCP retransmission is process of resending data again which are lost data.

## 18. What is a MAC address?

MAC address stands for Media access control is a link-layer address associated with network interface. It helps to deliver frames within local network link.

## 19. What is difference between a MAC address and an IP address?

The difference between a MAC address and an IP address are:

MAC address:
- Link-layer address
- used for local-link delivery
- Data-link layer

IP address:
- logical network address
- Used for routing across network
- Network layer

## 20. What happen when enter a website url in browser?

When we enter a website url in browser :
-DNS look up to resolves domain name into IP address.
-browser establishes communication with server.
-For traditional https over TCP, TCP three-way handshake.
-TLS establishes encrypted connection.
-the browser send https request.
-Server sends as https response.
-the browser show the website.