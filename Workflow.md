There are 2 main workflows that are executed at regular intervals:
- Processing workflow
- Compaction workflow

The ENTRADA container should be running all the time as a server process, the built-in scheduler will execute the workflows.  

# Processing workflow

The Processing workflow is used to process PCAP files, every 60s ENTRADA will run this workflow and it goes through the following steps for each configured name server. 

1. Scan for new PCAP files in the input directory
1. Load previous run's state from disk (contains previously unmatched queries and metrics)
1. Check if the file has not been processed before
1. Process each new PCAP file, building results in the work directory
1. Archive the PCAP file (options are none, move or delete)  
     none: do nothing  
     move: move the file to the archive location  
     delete: delete the file from the input location  
1. Upload the generated parquet files (options are local, HDFS, S3)   
    local: the files are move to a directory on the local filesystem  
    HDFS: the files are uploaded to a HDFS location  
    S3: the files are uploaded to a S3 bucket location   
1. Create new database partition if required  
1. Delete the uploaded Parquet files from the local work directory
1. Save this run's state to disk


# Compaction workflow


