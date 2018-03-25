Stress test are made on a Atom with 4G Ram and 1 To of hard drive

Build | 1 hour | 1 day | Comments |
--- | --- | --- | - |
[Build 386](https://github.com/straumat/blockchain2graph/commit/81111b0b33bdd45bd07356832f0fe47a5d93a19c) | 5 806 blocks | 35 390 blocks | - |
[Build 404](https://github.com/straumat/blockchain2graph/commit/ec8e4d9dff523ed7b698fdca145c9c17e721ad7f) | 5 119 blocks | 31 815 blocks | - |
[Build 405](https://github.com/straumat/blockchain2graph/commit/f7f7817f6d4a9c4bad8b1ff3cae24c80eb92ce31) | 5 848 blocks | 38 724 blocks | - |
[Build 413](https://github.com/straumat/blockchain2graph/commit/772ac740aea4837897342224543baff90f9b792a) | 5 050 blocks | 37 454 blocks | - |
[Release 2.0](https://github.com/straumat/blockchain2graph/releases/tag/version-2.0) | 5 283 blocks | 30 829 blocks | Slower because transaction are now mandatory with the new neo4j driver |
[Release 2.1](https://github.com/straumat/blockchain2graph/releases/tag/version-2.1) | 7 277 blocks | 42 526 blocks | Moving to neo4j 3.3.4 |

This is the script used to benchmark blockchain2graph : 

```
#!/bin/bash

# Starting.
echo `date`

# Install the application.
sudo service tomcat8 stop
sudo service neo4j stop
sudo rm blockchain2graph.war
sudo rm -rdf /var/lib/tomcat8/logs/*
sudo rm -rdf /var/lib/tomcat8/webapps/*
sudo rm -rdf /var/lib/neo4j/data/
sudo wget -nv -O blockchain2graph.war https://github.com/straumat/blockchain2graph/releases/download/version-2.0/blockchain2graph.war
sudo jar -uf blockchain2graph.war WEB-INF/classes/application.properties
sudo cp blockchain2graph.war /var/lib/tomcat8/webapps

# Starting and configuring neo4j.
sudo service neo4j start
sleep 60s
curl -H "Content-Type: application/json" -X POST -d '{"password":"b2g135!"}' -u neo4j:neo4j http://localhost:7474/user/neo4j/password

# Starting tomcat.
sudo service tomcat8 start

# Adding indexes.
sleep 60s
cypher-shell -u neo4j -p b2g135! 'CREATE CONSTRAINT ON (n:BitcoinAddress) ASSERT n.address IS UNIQUE;'
cypher-shell -u neo4j -p b2g135! 'CREATE INDEX ON :BitcoinBlock(height);'
cypher-shell -u neo4j -p b2g135! 'CREATE CONSTRAINT ON (n:BitcoinTransaction) ASSERT n.txid IS UNIQUE;'
cypher-shell -u neo4j -p b2g135! 'CREATE INDEX ON :BitcoinTransactionOutput(txid, n);'

# First benchmark after one hour.
sleep 1h
echo After one hour
cypher-shell -u neo4j -p b2g135! 'MATCH (n:BitcoinBlock) RETURN count(n);'

# Second benchmark after one day.
sleep 23h 
echo After one day
cypher-shell -u neo4j -p b2g135! 'MATCH (n:BitcoinBlock) RETURN count(n);'
```

To run it, use this command : `chmod +x nohup.out;rm nohup.out ; nohup ./perf.sh &`