## ENTRADA  - open source tool for DNS big data analytics

_**ENhanced Top-level domain Resilience through Advanced Data Analysis**_  
  

ENTRADA is a tool that can be used to analyse a large volume of DNS data  

* **Query Engine**  
Support for Apache Impala and Amazon Athena SQL query engines.  

* **Monitoring**  
Dashboards available for visualising ENTRADA processes and ingested network data.  
Use ENTRADA as a DNS performance monitor for your DNS nodes by monitoring TCP RTT for each node, see screenshot below.

* **Storage**  
Convert pcap format to [Apache Parquet](https://parquet.apache.org/) columnar format using efficient compression and encoding schemes, to optimize data volume and query performance.

* **Performance**  
Analyze many terabytes of converted pcap-data using Hadoop, Athena or Spark. Read the performance evaluation in our [research paper](https://www.sidnlabs.nl/downloads/pwpIYsTZSkeK7bXGh9c6cg/bc58792c7eab9f1b36cf8a64ba67c3b1/sidn-noms2016_EN.pdf)

* **Data model**  
Data model designed for DNS/IP/TCP/UDP/ICMP network data enabling fast analytics with precomputing, enrichment and pre-joining of DNS request and response messages.

* **Privacy**  
The ENTRADA [privacy framework](https://www.sidnlabs.nl/downloads/yBW6hBoaSZe4m6GJc_0b7w/2211058ab6330c7f3788141ea19d3db7/SIDN_Labs_Privacyraamwerk_Position_Paper_V1.4_ENG.pdf) integrates the legal, technical and organisational aspects of privacy management

* **Support**  
Contact us for any questions about support.  

![DNS Performance dashboard](https://github.com/SIDN/entrada/blob/master/dashboard/ENTRADA-2.O-DNS-Performance.png)
Screenshot of the DNS Performance dashboard
