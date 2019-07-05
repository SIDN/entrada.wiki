# Overview

## What is ENTRADA?

In a nutshell, ENTRADA is an open-source big data platform designed to ingest and quickly analyse large amounts of network data, even in a small cluster. More technically, it is in fact a high-performance data streaming warehouse (DSW) .
ENTRADA delivers such performance due to two major features:  

* Use of a optimised columnar file format [Apache Parquet](https://parquet.apache.org/) , based on Google's [Dremel](http://research.google.com/pubs/archive/36632.pdf))
* by employing a high-performance SQL query engine [Apache Impala](http://impala.io/) or [Amazon Athena](https://aws.amazon.com/athena/)


Please refer to our [research paper](https://www.sidnlabs.nl/downloads/sidn-noms2016_EN.pdf) for more details, a comparison to existing solutions, and a performance evaluation.  

## Features

* Performance: analyse the equivalent of 52 TB of pcap under 3.5 minutes data in a small 6 data-node cluster (4 Hadoop data processing nodes).  
* Interface: benefit from easy SQL statements to  your data  
* Scalable: just add more nodes for faster processing  
* Deployment: ENTRADA has been operational at SIDN for over 4 years, having ingested hundreds of terabytes of pcap data containing over 1 trillion DNS queries from the .nl authoritative name servers.
* Built-in conversion of DNS/IP/TCP/UDP/ICMP network data to Parquet data.  
* Open source  

## Components

ENTRADA consists of multiple components, there are generic and ENTRADA specific components and all of them are open source. 

At SIDN, we collect network traffic in pcap format from our .nl authoritative servers. To optimise query lookup times, we convert these pcap files to Parquet files (see our [research paper](https://www.sidnlabs.nl/sidn-noms2016_EN.pdf) and [workflow](/docs/concepts/workflow/)), which are ultimately stored in the Hadoop filesystem (HDFS) of the Hadoop cluster.  Then, these files are accessible by Impala, the Massively Parallel Processing (MPP) SQL query engine or any Parquet compatible engine, such as Apache Spark.

Applications and services are built on top of the platform and access the platform through a variety of standardised interfaces such as SQL, Java JDBC and Python DB API.
