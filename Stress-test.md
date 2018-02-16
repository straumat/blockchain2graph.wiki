Stress test are made on a Atom with 4G Ram and 1 To of hard drive

Build | 1 hour | 3 hours | 1 Day
--- | --- | --- | ---
386 | 5 806 blocks | 13 821 blocks | 35 390 blocks
404 | 5 119 blocks | 12 746 blocks | 31 815 blocks
405 | 5 848 blocks | 14 218 blocks | 38 724 blocks

This is the script used to benchmark blockchain2graph : 

```
#!/bin/bash

echo `date`
echo Starting
echo `bitcoin-cli -datadir=/home/bitcoin/ -conf=/home/bitcoin/.bitcoin/bitcoin.conf getblockcount 2>&1` / `wget -O - http://blockchain.info/q/getblockcount 2>/dev/null`

# 386
rm blockchain2graph.war;service tomcat8 stop;service neo4j stop;rm -rdf /var/lib/tomcat8/logs/*;rm -rdf /var/lib/tomcat8/webapps/*;rm -rdf /var/lib/neo4j/data/;service neo4j start;service tomcat8 start;sleep 60;curl -H "Content-Type: application/json" -X POST -d '{"password":"NEO4J_PASSWORD"}' -u neo4j:neo4j http://localhost:7474/user/neo4j/password;rm blockchain2graph.war;wget -nv -O blockchain2graph.war https://s3.amazonaws.com/oak-invest/straumat/blockchain2graph/386/386.1/target/blockchain2graph.war;jar -uf blockchain2graph.war WEB-INF/classes/application.properties;cp blockchain2graph.war /var/lib/tomcat8/webapps
sleep 1m
cypher-shell -u neo4j -p b2g135! 'CREATE CONSTRAINT ON (n:BitcoinAddress) ASSERT n.address IS UNIQUE;'
cypher-shell -u neo4j -p b2g135! 'CREATE CONSTRAINT ON (n:BitcoinBlock) ASSERT n.hash IS UNIQUE;'
cypher-shell -u neo4j -p b2g135! 'CREATE CONSTRAINT ON (n:BitcoinTransaction) ASSERT n.txid IS UNIQUE;'
cypher-shell -u neo4j -p b2g135! 'CREATE INDEX ON :BitcoinBlock(height);'
cypher-shell -u neo4j -p b2g135! 'CREATE INDEX ON :BitcoinTransactionOutput(txid, n);'

sleep 60m
echo 386
cypher-shell -u neo4j -p b2g135! 'MATCH (n:BitcoinBlock) RETURN count(n);'

# 404
rm blockchain2graph.war;service tomcat8 stop;service neo4j stop;rm -rdf /var/lib/tomcat8/logs/*;rm -rdf /var/lib/tomcat8/webapps/*;rm -rdf /var/lib/neo4j/data/;service neo4j start;service tomcat8 start;sleep 60;curl -H "Content-Type: application/json" -X POST -d '{"password":"NEO4J_PASSWORD"}' -u neo4j:neo4j http://localhost:7474/user/neo4j/password;rm blockchain2graph.war;wget -nv -O blockchain2graph.war https://s3.amazonaws.com/oak-invest/straumat/blockchain2graph/404/404.1/target/blockchain2graph.war;jar -uf blockchain2graph.war WEB-INF/classes/application.properties;cp blockchain2graph.war /var/lib/tomcat8/webapps
sleep 1m
cypher-shell -u neo4j -p b2g135! 'CREATE CONSTRAINT ON (n:BitcoinAddress) ASSERT n.address IS UNIQUE;'
cypher-shell -u neo4j -p b2g135! 'CREATE CONSTRAINT ON (n:BitcoinBlock) ASSERT n.hash IS UNIQUE;'
cypher-shell -u neo4j -p b2g135! 'CREATE CONSTRAINT ON (n:BitcoinTransaction) ASSERT n.txid IS UNIQUE;'
cypher-shell -u neo4j -p b2g135! 'CREATE INDEX ON :BitcoinBlock(height);'

sleep 60m
echo 404
cypher-shell -u neo4j -p b2g135! 'MATCH (n:BitcoinBlock) RETURN count(n);'

# 405
rm blockchain2graph.war;service tomcat8 stop;service neo4j stop;rm -rdf /var/lib/tomcat8/logs/*;rm -rdf /var/lib/tomcat8/webapps/*;rm -rdf /var/lib/neo4j/data/;service neo4j start;service tomcat8 start;sleep 60;curl -H "Content-Type: application/json" -X POST -d '{"password":"NEO4J_PASSWORD"}' -u neo4j:neo4j http://localhost:7474/user/neo4j/password;rm blockchain2graph.war;wget -nv -O blockchain2graph.war https://s3.amazonaws.com/oak-invest/straumat/blockchain2graph/405/405.1/target/blockchain2graph.war;jar -uf blockchain2graph.war WEB-INF/classes/application.properties;cp blockchain2graph.war /var/lib/tomcat8/webapps
sleep 1m

sleep 60m
echo 405
cypher-shell -u neo4j -p b2g135! 'MATCH (n:BitcoinBlock) RETURN count(n);'
```

To run it, use this command : `rm nohup.out ; nohup ./perf.sh &`