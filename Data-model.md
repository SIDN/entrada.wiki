# Schema

ENTRADA creates a databases named `entrada`, in this database are two tables defined, the `dns` table contains the DNS data. The `icmp` table contains ICMP data.  

## Compaction

Because new data arrives in relatively small batches (5-10 minute pcap files) it is not possible to create optimally sized Parquet files. That is why all new data is written into many small Parquet files. When the table partition is no longer active (no new data added for a configurable period) then the small files are combined into a smaller number of larger files, this process is called `compaction`.

## Partitioning

The database tables use a partitioning schema to divide the data into separate partition. These partitions MUST be used in SQL queries to indicate which data files should be used when executing the SQL query, this process is called `partition pruning`. The partition schema contains 4 columns.

| Column        | Description   |
| ------------- |:------------- |
| year          | The capture year |
| month          | The capture month  |
| day          | The capture day |
| server          | The destination server  |

The following example SQL query only analyses data for server "ns1.dns.nl" that was captured on 05-12-2015. All other data in the table is skipped. Partitioning functions as an index to enable fast data lookups.  

**Using partition pruning the query engine can ignore most of the database data and this will save a lot of processing time and money in the case of Athena ( for Athena you pay per bytes scanned)**

```
select qname
from dns.queries
where year=2015 and month=12 and day=5 and server="ns1.dns.nl"
limit 10
```


## DNS

For performance reasons the DNS request and response packets are joined into a single row, to avoid having to do an expensive join operation with large tables. Besides DNS information there is also IP and TCP/UDP and meta information added to each row.

The table below contains all available columns, the protocol indicates the network protocol the column data is extracted from. The type can be either request, response or meta. The meta type is used for columns that contain data that is not directly extracted from network packet data. Meta data is descriptive data about the network data, such as the geographical location for an IP address.

### entrada.dns

| column  | protocol | type   | description       |
| ---------- | -------- | --------------- | ------------------ |
| id   | DNS | query | message id        |
| rcode | DNS  | response | rcode (-1 is no matching server response is found)     |
| opcode | DNS  | query | opcode        |
| query_ts | - | META  | packet timestamp in milliseconds UTC   |
| time | -  | META  | milliseconds since January 1, 1970, 00:00:00 UTC  |
| qname   | DNS | request  | qname from request  |
| qtype   | DNS | request  | qtype from request  |
| domainname | DNS | META  | secondlevel domainname (extracted from qname)  |
| labels | DNS | META  | count of the number of qname labels |
| src  | IP | request  | source IP address |
| dst  | IP | request | destination IP address |
| ttl  | IP | request  | TTL |
| frag | IP | request | fragment count |
| ipv  | IP | request  | IP version, 4 or 6 |
| prot  | IP | request    | protocol, 6(TCP) or 17(UDP) |
| srcp  | UDP/TCP | request | source port |
| dstp  | UDP/TCP | request  | destination port |
| udp\_sum  | UDP | request | checksum for the UDP request |
| dns\_len  | DNS | request  | length dns request excluding ip/tcp/udp headers |
| dns\_res\_len  | DNS | response  | length dns response excluding ip/tcp/udp headers |
| len  | DNS/UDP/TCP | request  | length of the request packet including all headers |
| res\_len  | DNS/UDP/TCP | response  | length of the response packet including all headers |
| aa   | DNS | response header  | Authoritative Answer  |
| tc   | DNS | response header  | Truncation  |
| rd   | DNS | request header  | Recursion Desired    |
| ra   | DNS | response header  | Recursion Available       |
| z   | DNS | request header  | Zero       |    
| ad   | DNS | response header  | Authenticated data (DNSSEC)   |
| cd   | DNS | request header  | Checking Disabled (DNSSEC)   |
| ancount   | DNS | response header  | Answer Record Count       |
| arcount   | DNS | response header  | Additional Record Count |    
| nscount   | DNS | response header  | Authority Record Count      |
| qdcount   | DNS | request header  | Question Count |     
| country   | IP | META  | country location of the source IP address       |
| asn   | IP | META    | autonomous system number of the source IP address       |      
| edns\_udp   | DNS | request    | max UDP packet length supported by client     |     
| edns\_version   | DNS | request    | EDNS0 version      |     
| edns\_do   | DNS | request    | DNSSEC do-bit      |
| edns\_ping   | DNS | request    | EDNS0 ping option of powerdns      |   
| edns\_nsid   | DNS | request    | name server identifier (rfc5001)      |    
| edns\_dnssec\_dau   | DNS | request    | DNSSEC Algorithm signalling, DNSSEC Algorithm Understood, (rfc6975)     |    
| edns\_dnssec\_dhu   | DNS | request    | DNSSEC Algorithm signalling, DS Hash Understoodd, (rfc6975)      |   
| edns\_dnssec\_n3u   | DNS | request    | DNSSEC Algorithm signalling, NSEC3 Hash Understood, (rfc6975)      |
| edns\_client\_subnet   | DNS | request    | Client subnet option (draft-ietf-dnsop-edns-client-subnet-00)      |   
| edns\_client\_subnet\_asn   | - | META    | asn of the client subnet     |  
| edns\_client\_subnet\_country   | - | META    | country location of the client subnet IP address     |
| edns\_other   | DNS | request    | All other used EDNS0 options (concatenated as string)      |      
| resp\_frag   | IP | request    | the number of IP packet fragments required for the DNS response    |  
| proc\_time   | - | META    |the number microseconds between the request and the response    |
| server\_location | META  |request  | location of the anycast node, only if anycast encoding is used for the file input directory  |
| query\_ts  | DNS | request timestamp   | request timestamp  |  
| edns_padding   | DNS | request    |  Is EDNS0 Padding used |   
| pcap\_file   | DNS | request    | Name of the input pcap file  |   
| edns\_keytag\_count   | DNS | request    | number of EDNS0 keytags found  |   
| edns\_keytag\_list   | DNS | request    | EDNS0 keytags as comma separated list  |   
| q\_tc  | DNS | request    | TC flag from request header  |  
| q\_ra  | DNS | request    | RA flag from request header |  
| q\_ad  | DNS | request    | AD flag from request header  |  
| q\_rcode  | DNS | request    |  RCODE flag from request header |  
| pub_resolver   | DNS | request    | Public resolver used e.g. Google, OpenDNS ... |   
| req_len   | DNS |  request  | Request bytes |   
| res_len   | DNS |  response   | Response bytes  |   
| tcp_hs_rtt   | TCP |  META   | RTT of TCP handshake |   
| tcp_pk_rtt   | TCP |  META   |  RTT of TCP packet |   
| year   | META | request    | year part of timestamp   |   
| month   | META | query    | month part of timestamp   |   
| day   | META | request    | day part of timestamp   |   
| server   | DNS | request    |The name server the DNS request was sent to    |   


The list of Google and OpenDNS resolver IP addresses used to determine if an IP belongs to Google or OpenDNS, is automatically fetched every day.

For more information about the DNS fields see [DNS RFC 1035](https://www.ietf.org/rfc/rfc1035.txt). The table column names match the RFC field names.
For more information about possible DNS columns values see [IANA DNS parameters](http://www.iana.nl/assignments/dns-parameters/dns-parameters.xhtml).

## ICMP
For more information about ICMP see [ICMP v4](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol) and [ICMP v6](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol_version_6)

### entrada.icmp

The protocol can be ICMP,IP,DNS,UDP or TCP or a combination of these protocols. The meta type is used for columns that contain data that is not directly extracted from network packet data. Meta data is descriptive data about the network data, such as the geographical location for an IP address.
Data in column names starting with "orig_" is extracted from the payload of ICMP packets. The payload data of an ICMP packet may contain the first 8 bytes of the original DNS response packet sent out by the name server.  


| column  | protocol | type   | description       |
| ---------- | -------- | --------------- | ------------------ |
| query_ts   | - | META | packet timestamp in UTC, uses TIMESTAMP datatype   |
| icmp\_type   | ICMP | request | ICMP type        |
| icmp\_code   | ICMP | request | ICMP code        |
| icmp\_echo\_client\_type   | ICMP | request | type of ICMP client. \\  1= RIPE Atlas, 2=Unix/Linux, 3=Windows, 4=PRTG        |
| ip\_ttl   | IP | request | TTL IP packet        |
| ip\_v   | IP | request | IP version 4 or 6        |
| ip\_src   | IP | request | source IP address        |
| ip\_dst   | IP | request | destination IP address        |
| ip\_country   | IP | request | geographical location source IP         |
| ip\_asn   | IP | request | autononmous system number source IP        |
| ip\_len   | META | request | length IP packet        |
| l4\_prot   | UDP/TCP | request | Layer 4 protocol TCP/UDP/ICMP        |
| l4\_srcp   | UDP/TCP | request | TCP/UDP source port        |   
| l4\_dstp   | UDP/TCP | request | TCP/UDP destination port        |   
| orig\_ip\_ttl   | IP | response | TTL of the IP packet        |   
| orig\_ip\_v   | IP | request | IP version\\  4 or 6        |   
| orig\_ip\_src   | IP | response | source IP adres        |   
| orig\_ip\_dst   | IP | response | destination IP adres        |   
| orig\_l4\_prot   | UDP/TCP | response | Layer 4 protocol\\ TCP/UDP/ICMP        |   
| orig\_l4\_srcp   | UDP/TCP | response | TCP/UDP source port        |   
| orig\_l4\_dstp   | UDP/TCP | response | TCP/UDP destination port        |   
| orig\_udp\_sum   | UDP | response | UDP checksum        |   
| orig\_ip\_len   | META | response | length packet        |   
| orig\_icmp\_type   | ICMP | response | ICMP type        |   
| orig\_icmp\_code   | ICMP | response | ICMP code        |   
| orig\_icmp\_echo\_client\_type   | ICMP | response | type of ICMP client. \\  1= RIPE Atlas, 2=Unix/Linux, 3=Windows, 4=PRTG |   
| orig\_dns\_id   | DNS | response | see DNS table above |   
| orig\_dns\_qname   | DNS | response | see DNS table above        |   
| orig\_dns\_domainname   | DNS | response | see DNS table above        |   
| orig\_dns\_len   | DNS | response | see DNS table above        |   
| orig\_dns\_aa   | DNS | response | see DNS table above        |   
| orig\_dns\_tc   | DNS | response | see DNS table above        |   
| orig\_dns\_rd   | DNS | response | see DNS table above        |   
| orig\_dns\_ra   | DNS | response | see DNS table above        |   
| orig\_dns\_z   | DNS | response | see DNS table above        |   
| orig\_dns\_ad   | DNS | response | see DNS table above        |   
| orig\_dns\_cd   | DNS | response | see DNS table above        |   
| orig\_dns\_ancount   | DNS | response | see DNS table above        |   
| orig\_dns\_arcount   | DNS | response | see DNS table above        |   
| orig\_dns\_nscount   | DNS | response | see DNS table above        |   
| orig\_dns\_qdcount   | DNS | response | see DNS table above        |   
| orig\_dns\_rcode   | DNS | response | see DNS table above        |   
| orig\_dns\_qtype   | DNS | response | see DNS table above        |   
| orig\_dns\_opcode   | DNS | response | see DNS table above        |   
| orig\_dns\_qclass   | DNS | response | see DNS table above        |   
| orig\_dns\_edns\_udp   | DNS | response | see DNS table above        |   
| orig\_dns\_edns\_version   | DNS | response | see DNS table above        |   
| orig\_dns\_edns\_do   | DNS | response | see DNS table above        |   
| orig\_dns\_labels   | DNS | META | see DNS table above        |   
| server\_location | META  |request  | location of the anycast node, only if anycast encoding is used for the file input directory  |
| pcap\_file   | DNS | request    |name of the input pcap file  |   
| query\_ts  | DNS | request timestamp   | packet timestamp  |  
| ip_pub_resolver   | DNS | request    | public resolver used e.g. Google, OpenDNS ... |   
| year   | META | query    | year part of timestamp   |   
| month   | META | query    | month part of timestamp   |   
| day   | META | query    | day part of timestamp   |   
