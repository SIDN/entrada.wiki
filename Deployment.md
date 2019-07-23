ENTRADA can be deployed using [Docker Compose](https://docs.docker.com/compose/), download one of the example [Docker Compose scripts](https://github.com/SIDN/entrada/tree/master/docker-compose) and save it as `docker-compose.yml` and then edit the script to configure the environment variables to fit your requirements.  
Start the container using the `docker-compose` command:  


```
   docker-compose up

```

# System Requirements

## memory

ENTRADA can be quite memory hungry, especially when bulk processing large pcap-files. The default memory setting for the ENTRADA Java process (inside the docker container) is 4GB, but when running in production and processing many files, a minimum of 8GB is preferred. This can be configured using the `JAVA_OPTS` variable in the compose script.  

When the Docker host is running out of memory then the Docker will kill the container that is using most memory.
This probably is the ENTRADA container and the result is an OutOfMemoryException. If this happens, add more memory for the Docker host to use.

## CPU 

Make sure that at least 2 cpu-cores are available.


# Deployment steps

## H2 and AWS
Follow these steps to deploy ENTRADA using a H2 database and AWS Athena. The H2 database is only recommended for 
testing and evaluating of ENTRADA.  

1. Create a ENTRADA home directory ($ENTRADA_HOME), e.g. /data/entrada
2. Download the [H2 and AWS Docker Compose script](https://raw.githubusercontent.com/SIDN/entrada/master/docker-compose/docker-compose-h2-aws.yml) to $ENTRADA_HOME.  
3. Rename `docker-compose-h2-aws.yml` to `docker-compose.yml`
4. Open `docker-compose.yml` in a editor
5. The input directory $ENTRADA_HOME/input can have a sub-directory for each name server data-feed. Add a comma-separated list of name server names to `ENTRADA_NAMESERVERS`. For this test use the value `test-ns`.
6. Create a new ENTRADA [IAM](https://console.aws.amazon.com/iam/home?region=eu-west-1) user in the AWS console and create an access key for this user. Use the access key id and key value for the AWS_ACCESS_KEY_ID and AWS_SECRET_KEY options.
7. Add the name of the AWS S3 bucket to create to `AWS_BUCKET`. This bucket will be created by ENTRADA.
8. Edit ENTRADA_LOCATION_OUTPUT, add the S3 location (bucket name + path prefix) for the location where ENTRADA will upload the Parquet files to.
9. Start ENTRADA using `docker-compose up`, watch the log file $ENTRADA_HOME/log/spring.log for errors.
10. ENTRADA has created a database schema on AWS, use [AWS Glue](https://eu-west-1.console.aws.amazon.com/glue/home?region=eu-west-1#catalog:tab=databases) to verify the existence of the `entrada` database and tables.
11. ENTRADA has also created the required subdirectories in $ENTRADA_HOME
12. create a new subdirectory `test-ns` in $ENTRADA_HOME/input
13. Copy the [sample pcap-file](https://github.com/SIDN/entrada/blob/master/samples/sidnlabs-tcp.pcap) to $ENTRADA_HOME/input/test-ns
14. Watch the log file to see if the sample pcap file is found and processed, and after it has been processed use [Athena](https://eu-west-1.console.aws.amazon.com/athena/home?region=eu-west-1#query) to check if any data has been added to the `entrada.dns` table, A single row should have been added to the table.

**NOTE**  
ENTRADA expects the input directory to contain a sub-directory for each name server. 
Each name server sub-directory should use the following format `<ns>_<anycast_site>`, the `ns` and `anycast_site` parts will be extracted and the `ns` part will be used to partition the Parquet data on name server name. The `anycast_site` part will be saved in the `server_location` columns in the dns table.  

## Other
There are also example scripts for the following combinations.

Script |Database | Mode | Description
--- | --- | --- | --- |
[H2+AWS](https://github.com/SIDN/entrada/blob/master/docker-compose/docker-compose-h2-aws.yml) | H2 | AWS | Use only for testing and evaluation
[H2+Local](https://github.com/SIDN/entrada/blob/master/docker-compose/docker-compose-h2-local.yml) | H2 | Local | Use only for testing and evaluation
[PostgreSQL+AWS](https://github.com/SIDN/entrada/blob/master/docker-compose/docker-compose-postgresql-aws.yml) | PostgreSQL | AWS | Can be used for production
[PostgreSQL+Hadoop](https://github.com/SIDN/entrada/blob/master/docker-compose/docker-compose-postgresql-hadoop-kerberos.yml) | PostgreSQL | Hadoop | Secure Hadoop, can be used for production
[PostgreSQL+Secure Hadoop](https://github.com/SIDN/entrada/blob/master/docker-compose/docker-compose-postgresql-hadoop.yml) | PostgreSQL | Hadoop | Non-secure Hadoop, can be used for production
[PostgreSQL+Local](https://github.com/SIDN/entrada/blob/master/docker-compose/docker-compose-postgresql-local.ymll) | PostgreSQL | Local | Local storage, can be used for production

# Supported modes

ENTRADA supports multiple modes of operation

## Local  
In `local` mode all input and output directories must be local and no SQL-engine is used.  
Use this mode if you want to save the created Parquet files on the local system.

## AWS (S3 and Athena)  
In `AWS` mode the output directory must be on S3, and Athena is used as a SQL-engine.  
The input and archive directories may be on S3 but may also be on the local filesystem.  
ENTRADA can create a bucket and configure the correct security settings ( Access control and encryption).   

## Hadoop (HDFS and Impala)  
In `Hadoop` mode the output directory must be on HDFS, and Impala is used as a SQL-engine.  
The input and archive directories may be on HDFS but may also be on the local filesystem.  

# Supported databases

ENTRADA requires a database to persist information about processed files and created database partitions.
There is support for both PostgreSQL and H2,

## H2
[H2](https://www.h2database.com) is a fast database that is useful for testing scenarios, you should only
use it when evaluating or testing ENTRADA functionality.


## PostgreSQL
[PostgreSQL](https://www.postgresql.org/) should be used when ENTRADA is deployed in a production environment.  


