### What is the main purpose for implementing NAT on a network?
- NAT allows multiple devices to have access to the Internet through a single public address.
### At what layer of the OSI model does NAT happen?
- Network Layer (3rd layer)
### What happens to packets when NAT runs out of addresses in the pool of available IPs?
- If NAT runs out of addresses, i.e., no address is left in the pool configured then the packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent. 
(*) source: https://www.geeksforgeeks.org/network-address-translation-nat/
### What disadvantage does using NAT pose for routers?
- Because router being a network layer device, should not tamper with port numbers(transport layer) but it has to do so because of NAT. 
### Things I want to know more about:
- NAT 