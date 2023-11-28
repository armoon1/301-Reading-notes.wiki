### What is a port? Describe it with an analogy that would help a family member understand.
-A port is a virtual location where networking communication starts and ends (in a nutshell).
### What does a port scanner send to a port to check the current status?
-A port scanner sends a network request to connect to a specific TCP or UDP port on a computer and records the response.
### When a port scanner sends a request to connect, what are the three possible responses? Describe them.
Open, Accepted: The computer responds and asks if there is anything it can do for you.
Closed, Not Listening: The computer responds that “This port is currently in use and unavailable at this time.”
Filtered, Dropped, Blocked: The computer doesn’t even bother to respond.
### What is the difference between TCP and UDP?
TCP and UDP are the two most common protocols in use for Internet Protocol (IP) networks. Transmission Control Protocol (TCP) is a nice orderly transaction protocol: TCP sends each packet in order, complete with error checking, verification, and a 3-way handshake to confirm each packet is successful.
UDP doesn’t have any error checking but tends to be faster. Live streaming and online video games often use UDP for this reason. UDP is a connectionless protocol, so programs that use UDP just send the data – and if you miss a packet, you will never get it again.
(*) SOURCE: https://www.varonis.com/blog/port-scanning-techniques
### List and describe the ports used for the following:
Telnet (23): Used for remote command-line access and communication.

SSH (22): Secure Shell protocol for secure remote access and file transfers.

DNS (53): Domain Name System, translates domain names to IP addresses.

SMTP (25): Simple Mail Transfer Protocol for sending emails.

HTTP (80): Hypertext Transfer Protocol for unsecured web communication.

HTTPS (443): Hypertext Transfer Protocol Secure for secure web communication.

RDP (3389): Remote Desktop Protocol for remote desktop access.

Ping: ICMP (Internet Control Message Protocol) Echo Request used to test network connectivity.
(*) source: https://chat.openai.com/c/1c094ee8-0990-4fc7-b525-2332a6d0b2d7