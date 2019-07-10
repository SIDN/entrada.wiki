## ENTRADA  - open source tool for DNS big data analytics

_**ENhanced Top-level domain Resilience through Advanced Data Analysis**_

* **Query Engine**  
Support for Apache Impala and Amazon Athena SQL as query engine.  

* **Monitoring**  
Dashboards available for visualising ENTRADA processes and ingested network data.  
Use ENTRADA as a DNS performance monitor for your DNS nodes by monitoring TCP RTT for each node, see screenshot below.

* **Storage**  
Conversion from pcap format to [Apache Parquet](https://parquet.apache.org/) columnar format with efficient compression and encoding schemes is used to optimize the data volume and query performance.

* **Performance**  
Analyze the equivalent of about 50 terabytes of pcap data in less than 3.5 minutes using a small 4-node Hadoop cluster. Read the performance evaluation in our [research paper](https://www.sidnlabs.nl/downloads/pwpIYsTZSkeK7bXGh9c6cg/bc58792c7eab9f1b36cf8a64ba67c3b1/sidn-noms2016_EN.pdf)

* **Data model**  
A data model designed for DNS/IP/TCP/UDP/ICMP network data enabling fast analytics with precomputing, enrichment and pre-joining of DNS request and response messages.

* **Privacy**  
The ENTRADA [privacy framework](https://www.sidnlabs.nl/downloads/yBW6hBoaSZe4m6GJc_0b7w/2211058ab6330c7f3788141ea19d3db7/SIDN_Labs_Privacyraamwerk_Position_Paper_V1.4_ENG.pdf) integrates the legal, technical and organisational aspects of privacy management

* **Support**  
Contact us for any questions about support.  

![DNS Performance dashboard](https://github.com/SIDN/entrada/blob/master/dashboard/ENTRADA-2.O-DNS-Performance.png)
Screenshot of the DNS Performance dashboard
