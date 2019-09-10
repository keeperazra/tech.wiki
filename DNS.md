# RFCs
[7766 Transport over TCP](https://tools.ietf.org/html/rfc7766)  
[6895 DNS IANA considerations](https://tools.ietf.org/html/rfc6895)  
[1034 DNS concepts](https://tools.ietf.org/html/rfc1034)  
[1035 DNS implementation](https://tools.ietf.org/html/rfc1035)  

# 1034
DNS is designed to be extensible. Some base parts are meant to be kept the same, but other parts will change as research is done, and better ways are found of doing things.

Historically, name to address translation was done via a file (Hosts.TXT) which was shared to all hosts on a network via FTP. This scales poorly, and as the Internet grows, is unsustainable. Furthermore, all changes to host names and addresses had to go through one central body and could not be managed purely by individual organizations. This method was also rather specific, and not perfectly suited to more specific uses.

Previous proposed designs created the ideas of using distributed database servers and generalized resources. They further standardized the use of the period (".") character as the hierarchical delimiter of the name spaces.

Goals:
* Consistent name space for resources. Does not require any network information in the name of the resource.
* Use of distributed database with caching. Should not maintain a singular copy of the entire database.
* The source of data controls the trade-off between cost, speed, and accuracy.
* The system should be multi-purpose and not specific to one set of data.
* All data shall have a class which determines its format (for which protocol it is used in).
* Different systems may use different connection methods to function.
* The system should be able to accommodate a variety of host types.

Assumptions:
* The total size of the database starts as being proportional to the number of hosts, and transitions to being proportional to the number of users on those hosts.
* Most data is expected to change slowly, but the system must be able to handle quick-changing data.
* Organizations with multiple hosts may become responsible for a set of domains, which they will provide name servers for.
* Name servers trusted by the user are used before name servers not trusted by the user.
* If updating information becomes impossible, trust that the old information is still true. All copied information will not be updated immediately.
* There are two systems for requests where the queried server does not know the answer, recursive and iterative. Iterative is required for all systems.
    * Iterative means the queried server refers the host to another server, and the host will continue the query on that server.
    * Recursive means the queried server will make the request to the other server itself.
