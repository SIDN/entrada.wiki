
### What is ENTRADA?
ENTRADA is an open source system for storing and analyzing large volumes of network data.
It is built on top of [Apache Hadoop](https://hadoop.apache.org/), [Apache Parquet](https://parquet.apache.org/) and [Apache Impala](http://impala.io/)

### Why use Apache Parquet?

Parquet is a columnar storage format which allows for very efficient encoding and compression of the data. DNS data is highly structured and each column often has repeating values. Storing the data for each column sequential on disk and using run-length encoding, Parquet would only need to store a single 0 and a count of the number of zeroes. Compared to writing all the zeroes to disk, this saves a lot of bytes.

### Why use Apache Impala?

Impala provides high-performance, low-latency SQL queries on large volumes of data stored on Apache Hadoop. The fast response for queries enables interactive exploration and fine-tuning of analytic queries, rather than long batch jobs traditionally associated with SQL-on-Hadoop technologies.

### Why AWS S3 and Athena?

Although ENTRADA on Hadoop is a good solution, it does require knowledge of Hadoop to be able to deploy and maintain it.
Also creating a in-house Hadoop cluster can be expensive.  
For these reasons we decided to also include support for Amazon S3 and Athena, essentially creating a a server-less DNS analytics tool. S3 and Athena are managed by Amazon and require minimal knowledge to get started with.  
Running ENTRADA in the AWS is also a very cheap solution, S3 storage cost little and Athena charges only for the amount
of data queried.  

### How fast is ENTRADA?

This all the depends on the type SQL query and the volume of data that is to be analyzed. For relatively simple queries using a couple of billion rows, expect to get a result within a few seconds to a couple of minutes (using a small cluster of 4 data nodes). For more detailed questions about performance please contact us.

### Can i also use other Query engines?

Yes, you can also use [Apache Spark](http://spark.apache.org/) to query the generated Parquet files.

### What network protocols can ENTRADA handle?

Currently IP, TCP, UDP, DNS and ICMP protocols are supported.

### Who developed ENTRADA?

ENTRADA was initially started by [SIDN Labs](https://www.sidnlabs.nl), the research team of [SIDN](https://www.sidn.nl), the domain name registry for the .nl ccTLD. 

### What license is ENTRADA released under? 

ENTRADA is released under the [GNU GENERAL PUBLIC LICENSE version 3](http://www.gnu.org/licenses/gpl-3.0.en.html) license. 

### Attribution  

When building a product or service using ENTRADA, we kindly request that you include the following attribution text in all advertising and documentation.

```
This product includes ENTRADA created by <a href="https://www.sidnlabs.nl">SIDN Labs</a>, available from
<a href="http://entrada.sidnlabs.nl">http://entrada.sidnlabs.nl</a>.
```

### Is support available?

Yes, please contact us for questions about support.  

### Is there any monitoring available?

Yes, metrics are gathered when data is processed, these metrics can be analysed using [Graphite](http://graphite.wikidot.com/) and [Grafana](https://grafana.com).

### Can I change the timezone? Why is everything in UTC?

To avoid any kind of timezone confusion, especially when daylight saving time is involved, we decided to exclusively use UTC for time related columns and display purposes in all components of ENTRADA.

### What Geolocation service is used by ENTRADA?

The MaxMind legacy database files are automatically downloaded from: [MaxMind download](http://dev.maxmind.com/geoip/legacy/geolite/)  
