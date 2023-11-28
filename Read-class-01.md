### What does “OSI” stand for?
- Open System Interconnection

### List the 7 layers of the OSI model and what each one is responsible for.
-Physical Layer: actual physical connection between the devices
-Data Link Layer: error-free data transfer from one node to another over the physical layer
-Network Layer: transmission of data from one host to the other located in different networks and taking care of packet routing
-Transport Layer: it's responsible for the End to End Delivery of the complete message
-Session Layer: is responsible for the establishment of connection, maintenance of sessions, and authentication, and also ensures security
-Presentation Layer: The data from the application layer is extracted here and manipulated as per the required format to transmit over the network
-Application Layer: produce the data, which has to be transferred over the network. This layer also serves as a window for the application services to access the network and for displaying the received information to the user
(*) https://www.geeksforgeeks.org/open-systems-interconnection-model-osi/

### Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?
Physical Layer, Data Link Layer, and Network Layer are hardware layers. The hardware layers deal with the actual transmission and reception of signals, the framing of data for transmission, and the routing of data across networks.
Transport Layer, Session Layer, Presentation Layer, and Application Layer are software layers. 
(*) https://chat.openai.com/c/14d561b1-50ca-4a6e-9842-0c123cc75700

### How can the OSI model be used in troubleshooting? 
-Because there is layers, can isolate and identify the problem for troubleshooting.

### What is Wireshark? 
-Wireshark is a network protocol analyzer, or an application that captures packets from a network connection, such as from your computer to your home office or the internet.
(*) https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it

### What is a packet?
-Packet is a formatted unit of data that being transmitted from source to destination.

### What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?
-Packet Capture: Wireshark captures and analyzes network packets, aiding benevolent purposes like network troubleshooting but can be misused for nefarious activities, such as eavesdropping on sensitive data.
-Protocol Analysis: Wireshark examines network protocols for benevolent tasks like performance optimization, but in the wrong hands, it could be exploited for identifying vulnerabilities and launching targeted attacks.
-Traffic Inspection: Wireshark inspects network traffic for security purposes, detecting malicious activity benevolently, but it can be used nefariously to gather intelligence on targets or exploit vulnerabilities in communication patterns.
(*) https://chat.openai.com/c/f10f29c0-c086-4ebd-bfad-d19a3d998709