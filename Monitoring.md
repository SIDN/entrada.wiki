ENTRADA will send metrics about internal processes and the processed DNS data to Graphite.  
For visualization of these metrics we recommend [Grafana](https://wwww.grafana.org)

## Graphite

Installation instructions for Graphite can be found [here](https://graphite.wikidot.com/installation)

The storage configuration of the Graphite Carbon database must be modified for the ENTRADA metrics, add to following lines to /etc/carbon/storage-schemas.conf:

```
[entrada_svr_metrics]
pattern = entrada.*
retentions = 10s:5d,1m:14d,10m:5y
aggregationMethod = sum

[entrada_test_metrics]
pattern = test.entrada.*
retentions = 10s:5d,1m:14d,10m:5y
aggregationMethod = sum
```


## Grafana

Installation instructions for Graphite can be found [here](http://docs.grafana.org/installation/)  

## Add additional metrics
ENTRADA generates a set of metrics, additional metrics can be sent to Graphite by querying the database and
sending the results to the Graphite server.

This example is provided by nic.lv.

```
#!/bin/bash

set -e
GRAPHITE_SERVER=0.0.0.0
NAMESERVER="ns1"
query4days="select count(distinct country) as countries from dns.queries where domainname=\"example.com\" and unixtime BETWEEN unix_timestamp(now()-interval 4 days) and unix_timestamp(now()-interval 3 days);"
query3days="select count(distinct country) as countries from dns.queries where domainname=\"example.com\" and unixtime BETWEEN unix_timestamp(now()-interval 3 days) and unix_timestamp(now()-interval 2 days);"
query2days="select count(distinct country) as countries from dns.queries where domainname=\"example.com\" and unixtime BETWEEN unix_timestamp(now()-interval 2 days) and unix_timestamp(now()-interval 1 days);"
query1day="select count(distinct country) as countries from dns.queries where domainname=\"example.com\" and unixtime BETWEEN unix_timestamp(now()-interval 1 days) and unix_timestamp(now());"

impala-shell -B -q "$query4days" -o output.txt
day4=$(cat output.txt)

impala-shell -B -q "$query3days" -o output.txt
day3=$(cat output.txt)

impala-shell -B -q "$query2days" -o output.txt
day2=$(cat output.txt)

impala-shell -B -q "$query1day" -o output.txt
day1=$(cat output.txt)

timestamp=$(date +%s)

echo "entrada.${NAMESERVER}.countries.4daysAgo "${day4} ${timestamp} | nc ${GRAPHITE_SERVER} 2003
echo "entrada.${NAMESERVER}.countries.3daysAgo "${day3} ${timestamp} | nc ${GRAPHITE_SERVER} 2003
echo "entrada.${NAMESERVER}.countries.2daysAgo "${day2} ${timestamp} | nc ${GRAPHITE_SERVER} 2003
echo "entrada.${NAMESERVER}.countries.1dayAgo "${day1} ${timestamp} | nc ${GRAPHITE_SERVER} 2003

exit 0
```
