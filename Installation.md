## Installation & Configuration.

### Debian server.
We choosed a [Debian Jessie](https://www.debian.org/releases/jessie/). 

To install the required packages, we have to add some repositories with the following commands : 
`
echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu xenial main" | tee /etc/apt/sources.list.d/webupd8team-java.list
echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu xenial main" | tee -a /etc/apt/sources.list.d/webupd8team-java.list
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886
wget -O - http://debian.neo4j.org/neotechnology.gpg.key | apt-key add -
echo 'deb http://debian.neo4j.org/repo stable/' > /etc/apt/sources.list.d/neo4j.list
`



### Bitcoin core.

### Java.

### Neo4j.

### Tomcat.

### Blockchain2graph.

# Bitcoindnode.
Blockchain2graph needs to connect to a bitcoind node accepting REST queries and it certainly requires some changes to its configuration. 

First the bitcoind must reply to `getrawtransaction` queries. To do so, your `bitcond.conf` file must contain the line `txindex=1`. If your server was already running without this parameter, you will have to restart it with the `-reindex` option.

Then, if Blockchain2graph is not on the same server than bitcoind, you have to change your `bitcond.conf` file to allow REST queries from other IP :
```
rpcuser=bitcoinrpc
rpcpassword=YOUR_BITCOIND_PASSWORD
server=1
rest=1
rpcallowip=AN_IP_ADRESS_TO_ALLOW
rpcallowip=ANOTHER_IP_ADRESS_TO_ALLOW
```

_note that after any change to `bitcond.conf`, you have to restart your server._
