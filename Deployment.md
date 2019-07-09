
ENTRADA can be deployed using Docker, pull the [docker image](https://cloud.docker.com/u/sidnlabs/repository/docker/sidnlabs/entrada/) from Docker hub.  

```
   docker pull sidnlabs/entrada:<tag>

```

Use one of the example [Docker Compose scripts](https://github.com/SIDN/entrada/tree/master/docker-compose) and modify the environment variables for hostnames and filesystem paths to fit your requirements and then start the container.  


```
   docker-compose up -d

```

# Mode

ENTRADA support multiple modes of operation, there are example [Docker Compose](https://github.com/SIDN/entrada/tree/master/docker-compose) files for each mode.  

## Local  
In `local` mode all input and output directories must be local and no SQL-engine is used.  
Use this mode if you want to save the created Parquet files on the local system.

## AWS S3 and Athena
In `AWS` mode the output directory must be on S3, and Athena is used as a SQL-engine.  
The input and archive directories may be on S3 but may also be on the local filesystem.  
ENTRADA can create a bucket and configure the correct security settings ( Access control and encryption).   

## Hadoop HDFS and Impala  
In `Hadoop` mode the output directory must be on HDFS, and Impala is used as a SQL-engine.  
The input and archive directories may be on HDFS but may also be on the local filesystem.  

# Database

ENTRADA requires a database to persist information about processed files and created database partitions.
There is support for both PostgreSQL and H2,

## H2
[H2](https://www.h2database.com) is a fast database that is useful for testing scenarios, you should only
use it when evaluating or testing ENTRADA functionality.


## PostgresSQL
[PostgreSQL](https://www.postgresql.org/) should be used when ENTRADA is deployed in a production environment.  


