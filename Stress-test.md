Stress test are made on a Atom with 4G Ram and 1 To of hard drive

Build | 1 hour | 1 Day
--- | --- | --- | ---
386 | 5 806 blocks | 35 390 blocks
404 | 5 119 blocks | 31 815 blocks
405 | 5 848 blocks | 38 724 blocks

This is the script used to benchmark blockchain2graph : 

```
#!/bin/bash

# Init.
echo `date`
echo Starting
echo `bitcoin-cli -datadir=/home/bitcoin/ -conf=/home/bitcoin/.bitcoin/bitcoin.conf getblockcount 2>&1` / `wget -O - http://blockchain.info/q/getblockcount 2>/dev/null`

# Install.
rm blockchain2graph.war;service tomcat8 stop;rm -rdf /var/lib/tomcat8/logs/*;rm -rdf /var/lib/tomcat8/webapps/*;service tomcat8 start;wget -nv -O blockchain2graph.war https://s3.amazonaws.com/oak-invest/straumat/blockchain2graph/407/407.1/target/blockchain2graph.war;jar -uf blockchain2graph.war WEB-INF/classes/application.properties;cp blockchain2graph.war /var/lib/tomcat8/webapps

# One hour test
service tomcat8 stop;service neo4j stop;rm -rdf /var/lib/tomcat8/logs/*;rm -rdf /var/lib/tomcat8/webapps/*;rm -rdf /var/lib/neo4j/data/;service neo4j start;service tomcat8 start;sleep 60;curl -H "Content-Type: application/json" -X POST -d '{"password":"b2g135!"}' -u neo4j:neo4j http://localhost:7474/user/neo4j/password;rm blockchain2graph.war;cp blockchain2graph.war /var/lib/tomcat8/webapps
sleep 60m
echo After one hour
cypher-shell -u neo4j -p b2g135! 'MATCH (n:BitcoinBlock) RETURN count(n);'

# One day test
service tomcat8 stop;service neo4j stop;rm -rdf /var/lib/tomcat8/logs/*;rm -rdf /var/lib/tomcat8/webapps/*;rm -rdf /var/lib/neo4j/data/;service neo4j start;service tomcat8 start;sleep 60;curl -H "Content-Type: application/json" -X POST -d '{"password":"b2g135!"}' -u neo4j:neo4j http://localhost:7474/user/neo4j/password;rm blockchain2graph.war;cp blockchain2graph.war /var/lib/tomcat8/webapps
sleep 1d
echo After one day
cypher-shell -u neo4j -p b2g135! 'MATCH (n:BitcoinBlock) RETURN count(n);'
```

To run it, use this command : `rm nohup.out ; nohup ./perf.sh &`