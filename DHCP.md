Dynamic Host Configuration Protocol is a method in which IPs are dynamically assigned to hosts on a network. It follows these steps:

1. Host sends out a DISCOVER broadcast.
2. Server sends the host an OFFER reply containing a possible IP address.
3. Host sends out a REQUEST broadcast asking for the aforementioned IP address.
4. Server sends the host an ACK reply confirming the selection of the IP address.

Only the host sends broadcasts, whereas the server only sends messages directly to the clients.

# RFCs
* [2131 Dynamic Host Configuration Protocol](https://tools.ietf.org/html/rfc2131)

# 2131