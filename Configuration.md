Configuration OF ENTRADA options is done using by adding environment options to the Docker Compose file.  
Most of the options have sensible defaults and do not need to be changed.  

To get started with ENTRADA make sure to configure the required options for the selected mode of operation.  

# Required options for each mode

## Local  



## AWS S3 and Athena  

## Hadoop HDFS and Impala  

# Overview  
This is an overview of all available options.

## Filesystem paths

Option | Default | HDFS | S3 | Local | Description
--- | --- | --- | --- | --- | ---
ENTRADA_LOCATION_CONF | /entrada/data/conf | N | N | Y | Contains Hadoop config files
ENTRADA_LOCATION_LOG | /entrada/data/log | N | N | Y | Contains log files
ENTRADA_LOCATION_WORK | /entrada/data/work | N | N | Y | Contains temporary files
ENTRADA_LOCATION_INPUT | /entrada/data/input | Y | Y | Y | Contains pcap input data
ENTRADA_LOCATION_OUTPUT | /entrada/data/output | Y | Y | Y | Parquet files are written to here
ENTRADA_LOCATION_ARCHIVE | /entrada/data/archive | Y | Y | Y | Archive location for pcap files


## Database 

Use either a H2 or PostgreSQL database.
By default the H2 is enabled and will create a database file in the work directory.  
When using H2 none of the options below have to be used, only use these options
when you want to use the PostgreSQL database.   

Option | Default | Required | Description
--- | --- | --- | --
SPRING_DATASOURCE_URL | - | N | JDBC connection url
SPRING_DATASOURCE_USERNAME | - | N | username
SPRING_DATASOURCE_PASSWORD | - | N | password
SPRING_JPA_DATABASE_PLATFORM | org.hibernate.dialect.H2Dialect | N | Database dialect
SPRING_DATASOURCE_DRIVER_CLASS_NAME | org.h2.Driver | N | Driver class name

## ENTRADA 

Option | Default | Required | Description
--- | --- | --- | --
ENTRADA_ENGINE | local | N | Operating mode to enable, local, aws or hadoop
ENTRADA_NAMESERVERS | - | N | Comma separated list of name server to use
ENTRADA_DATABASE_NAME | entrada | N | Name of the ENTRADA database
ENTRADA_DATABASE_TABLE_DNS | dns | N | Name of the DNS table in the ENTRADA database
ENTRADA_DATABASE_TABLE_ICMP | icmp | N | Name of the ICMP table in the ENTRADA database
ENTRADA_INPUT_FILE_SKIPFIRST | false | N | Skip newest input file 
ENTRADA_EXECUTION_DELAY | 60 | N | Execute pcap processing every x minutes
ENTRADA_PARQUET_MAX | 3000000 | N | Max number of rows per Parquet files
ENTRADA_CACHE_TIMEOUT | 10 | N | Timeout (minutes) for cached DNS queries
ENTRADA_CACHE_TIMEOUT_TCP_FLOWS | 10 | N | Timeout (minutes) for cached TCP flows
ENTRADA_CACHE_TIMEOUT_IP_FRAGMENTED |  10 | N | Timeout (minutes) for cached IP fragments
ENTRADA_INPUTSTREAM_BUFFER |64 | N | Read buffer size in KB
ENTRADA_ICMP_ENABLE | true | N | Enable ICMP processing
ENTRADA_PCAP_ARCHIVE_MODE | archive | N | Archive mode to use: archive, delete or none
ENTRADA_PARQUET_COMPACTION_ENABLED | true | N | Enable Parquet file compaction
ENTRADA_PARQUET_COMPACTION_INTERVAL | 5 | N | Interval between checks if compaction is required
ENTRADA_PARQUET_COMPACTION_AGE | 120 | N | Minimal time a partition is not written to before it can be compacted

The values in ENTRADA_NAMESERVERS must be sub-directories in the input directory.  
Each server sub-directories can have format <ns>_<anycast_site>, the ns and anycast_site parts will be extracted and save with the DNS data.  

`ENTRADA_PCAP_ARCHIVE_MODE` can be any of:  
- archive: move pcap file to acchive location
- delete: delete pcap file
- none: no action taken 

The database partition for the current day is not compacted until the next day + `ENTRADA_PARQUET_COMPACTION_AGE`  


## AWS 

Option | Default | Required | Description
--- | --- | --- | --
AWS_BUCKET | - | Y | S3 bucket that should be created by ENTRADA
AWS_ENCRYPTION | true | N | Use S3 encryption
CLOUD_AWS_STACK_AUTO | false | N | Disable Spring Boot Cloudformation in Spring Cloud AWS
CLOUD_AWS_REGION_STATIC | eu-west-1 | N | AWS region to use
CLOUD_AWS_CREDENTIALS_USEDEFAULTAWSCREDENTIALSCHAIN | true | N | AWS authentication config
AWS_UPLOAD_MULTIPART_MB_SIZE | 5 | N | Size of parts when doing uploading to S3
AWS_UPLOAD_PARALLELISM | 10 | N | \# of threads to use when uploading to S3
AWS_UPLOAD_UPLOAD_STORAGE_CLASS | STANDARD_IA | N | S3 storage class for generated Parquet files
AWS_UPLOAD_ARCHIVE_STORAGE_CLASS | STANDARD_IA | N | S3 storage class for archived pcap files
ATHENA_WORKGROUP | primary | N | Athena workgroup to use
 ATHENA_DRIVER_NAME | com.simba.athena.jdbc.Driver | N | Driver class name
ATHENA_URL | jdbc:awsathena://AwsRegion=${cloud.aws.region.static} | N | JDBC connection url
ATHENA_OUTPUT_LOCATION | s3://${aws.bucket}/entrada-athena-output/ | N | Location for Athene results
ATHENA_OUTPUT_EXPIRATION | 2 | N | How many days to keep Athena query results on S3
ATHENA_LOG_LEVEL | 4 | N | Athena log level
ATHENA_LOG_PATH | /entrada/data/work/athena_logs | N | location of log files

`CLOUD_AWS_CREDENTIALS_USEDEFAULTAWSCREDENTIALSCHAIN` for more info see [Spring Cloud docs](HTTPS://CLOUD_SPRING_IO/SPRING_CLOUD_STATIC/SPRING_CLOUD_AWS/2_0_0_RELEASE/MULTI/MULTI__BASIC_SETUP_HTML#_CONFIGURING_CREDENTIALS)  

Athena logging, will only be enabled when `LOGGING_LEVEL_NL_SIDNLABS` is set to debug level.  

#########################
#        HADOOP         #
#########################

# HOSTNAME OF THE HADOOP NAME NODE
HDFS_NAMESERVICE_HOST=
# HOSTNAME OF A IMPALA DAEMON NODE TO SEND IMPALA QUERIES DDL QUERIES TO 
IMPALA_DAEMON_HOST=
# HDFS NAMESERVICE URL
HDFS_NAMESERVICE=HDFS://${HDFS_NAMESERVICE_HOST}:8020
#HADOOP USER TO USE
HDFS_USERNAME=HDFS
#SET THE OWNER/GROUP FOR THE PARQUET FILES ON HDFS, IMPALA MUST HAVE WRITE PERMISSION
HDFS_DATA_OWNER=IMPALA
HDFS_DATA_GROUP=HIVE

# ALL IMPALA CONNECTION OPTIONS ARE SET USING THE IMPALA_URL OPTION
# SEE HTTPS://WWW_CLOUDERA_COM/DOCUMENTATION/OTHER/CONNECTORS/IMPALA_JDBC/LATEST/CLOUDERA_JDBC_DRIVER_FOR_IMPALA_INSTALL_GUIDE_PDF
# EXAMPLES:
#
#	NO AUTHENTICATION:
IMPALA_URL=JDBC:IMPALA://${IMPALA_DAEMON_HOST}:21050;AUTHMECH=0;
#
#	KERBEROS AUTHENTICATION:
#		 ADD THE FOLLOWING JVM ARGS FOR KERBEROS CONFIG AND JAAS CONFIG:
#   		_DJAVA_SECURITY_KRB5_CONF=/PATH/TO/KRB5_CONF
#			_DJAVA_SECURITY_AUTH_LOGIN_CONFIG=/PATH/TO/JAAS_CONF
#
#
# 
# KERBEROS USERNAME 
#KERBEROS_USERNAME=
# NAME OF THE KERBEROS REALM TO USE
KERBEROS_REALM=
# PATH TO THE KERBEROS KEYTAB FILE
KERBEROS_KEYTAB=

# IMPALA JDBC CONNECTION URL_
# USES THE ABOVE MENTION OPTIONS TO CREATE A IMPALA URL
KEBEROS_IMPALA_URL=JDBC:IMPALA://${IMPALA_DAEMON_HOST}:21050;AUTHMECH=1;KRBREALM=${KERBEROS_REALM};KRBHOSTFQDN=${IMPALA_DAEMON_HOST};KRBSERVICENAME=IMPALA


#########################
#        METRICS        #
#########################
# METRICS TO SEND TO GRAPHITE/GRAFANA TO MONITOR ENTRADA
MANAGEMENT_METRICS_EXPORT_GRAPHITE_HOST=
MANAGEMENT_METRICS_EXPORT_GRAPHITE_PORT=2003
MANAGEMENT_METRICS_EXPORT_GRAPHITE_PROTOCOL=PLAINTEXT
MANAGEMENT_METRICS_EXPORT_GRAPHITE_STEP=1M
MANAGEMENT_METRICS_EXPORT_GRAPHITE_TAGS_AS_PREFIX=PREFIX
MANAGEMENT_METRICS_EXPORT_GRAPHITE_PREFIX=ENTRADA
# RETENTION AGREGATION, DEFAULT 10SEC
# ALL METRICS ARE GROUPED INTO 10S BUCKETS
# HTTP://GRAPHITE_READTHEDOCS_ORG/EN/LATEST/CONFIG_CARBON_HTML#STORAGE_SCHEMAS_CONF
MANAGEMENT_METRICS_EXPORT_GRAPHITE_RETENTION=10
# ENABLE/DISABLE STANDARD METRICS
MANAGEMENT_METRICS_ENABLE_JVM=TRUE
MANAGEMENT_METRICS_ENABLE_PROCESS=TRUE
MANAGEMENT_METRICS_ENABLE_SYSTEM=TRUE
MANAGEMENT_METRICS_ENABLE_TOMCAT=FALSE
MANAGEMENT_METRICS_ENABLE_HIKARICP=FALSE
MANAGEMENT_METRICS_ENABLE_JDBC=FALSE
MANAGEMENT_METRICS_ENABLE_LOGBACK=FALSE

MANAGEMENT_ENDPOINT_METRICS_ENABLED=TRUE
MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE=*

#########################
#        LOGGING        #
#########################
# SET LOG LEVEL
LOGGING_LEVEL_NL_SIDNLABS=INFO
LOGGING_PATH=/ENTRADA/DATA/LOG

#########################
#        WEB SERVER     #
#########################
# WHAT PORT SHOULD ENTRADA LISTEN TO_
SERVER_PORT=8080



