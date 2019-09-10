NetBIOS is a software interface (session layer), and not a protocol in it's own right. There are three services: name service, datagram distribution, and session service. The name service requires registration of a NetBIOS name (16 octets) before a connection can be made. The session service forms a full reliable connection to send, recieve, and maintain the connection. The datagram service does not require a connection to be made and is unreliable.

# RFCs
[1001 NetBIOS over TCP/IP concepts](https://tools.ietf.org/html/rfc1001)  
[1002 NetBIOS over TCP/IP specifications](https://tools.ietf.org/html/rfc1002)  
[2097 PPP NetBIOS frames](https://tools.ietf.org/html/rfc2097)  
