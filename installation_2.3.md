_This installation was tested on 8 vCPU with 30 GO RAM : 67 817 blocks imported in one hour / 186 547 blocks in one day._

## Debian server (release 9.4).
The operation system we choosed is [Debian Stretch](https://www.debian.org/releases/stretch/), you can download it [here](https://www.debian.org/distrib/netinst).

Some packages need to be installed in order to make blockchain2graph work. You can install them all with this command :
```
apt-get update;apt-get -y install automake build-essential module-assistant autoconf libssl-dev libboost-dev libboost-chrono-dev libboost-filesystem-dev libboost-program-options-dev libboost-system-dev libboost-test-dev libboost-thread-dev git libtool shtool autogen pkg-config vim libevent-dev wget curl locate ntp htop openjdk-8-jdk;apt-get -y upgrade
```

## Bitcoin core (release 0.16.x).
The next step is now to [download Bitcoin core sources from github](https://github.com/bitcoin/bitcoin/branches), build it and create a Linux daemon.

### Create a user.
```
useradd -s /usr/sbin/nologin -r -m -d /home/bitcoin bitcoind
```

### Get the sources.
```
cd /home/bitcoin  
git clone -b v0.16.0 https://github.com/bitcoin/bitcoin.git
```

### Compile and install.
```
cd /home/bitcoin/bitcoin
./autogen.sh
./configure --without-gui --disable-wallet
make && make install
```

### Set bitcoind configuration.
Now, we have to create the configuration file for the bitcoind deamon. This file is named `bitcoin.conf` should be created in the directory `/home/bitcoin/.bitcoin`.

You can do it with the commands :
```
mkdir /home/bitcoin/.bitcoin
touch /home/bitcoin/.bitcoin/bitcoin.conf
```

Blockchain2graph needs to connect to a bitcoind node accepting REST queries and replying to `getrawtransaction` queries. 

This is the content of the configuration file you have to setup :

```
rpcuser=bitcoinrpc
rpcpassword=YOUR_BITCOIND_PASSWORD
server=1
txindex=1
rest=1
rpcallowip=AN_IP_ADRESS_TO_ALLOW
rpcallowip=ANOTHER_IP_ADRESS_TO_ALLOW
```

To improve performances, you can set a higher number of threads who will deal with the rpc request by adding a parameter `rpcthreads=16`. 

A sample `bitcoin.conf` file is available [here](https://gist.github.com/straumat/9c5b91edeea98ffb5beda9cf7963cfa6).

### Setup the linux service.
Now, you have to create a file named `bitcoind` in `/etc/init.d/` with the command : 
```
touch /etc/init.d/bitcoind
```
Edit this file to create your daemon or copy our [bitcoind service code here](https://gist.github.com/straumat/e9de9eeabdbe6fed2399).

After that, you have to make it executable with the command :
```
chmod +x /etc/init.d/bitcoind
```
and finally, add it as a system init script :
```
update-rc.d bitcoind defaults
```

### Check if bitcoind is running.
After restarting the server, use this command :
```
bitcoin-cli -datadir=/home/bitcoin/ -conf=/home/bitcoin/.bitcoin/bitcoin.conf getblockchaininfo
```
You should get a reply looking this :
```
{
  "chain": "main",
  "blocks": 8859,
  "headers": 506482,
  "bestblockhash": "000000001ba3e0220bbdd8e7e5ad80e28db57c2ccd798346aac2a0114c8207cb",
  "difficulty": 1,
  "mediantime": 1238140259,
  "verificationprogress": 3.071215408814337e-05,
  "chainwork": "0000000000000000000000000000000000000000000000000000229c229c229c",
  "pruned": false,
  "softforks": [
    {
      "id": "bip34",
      "version": 2,
      "reject": {
        "status": false
      }
    }, 
    {
      "id": "bip66",
      "version": 3,
      "reject": {
        "status": false
      }
    }, 
    {
      "id": "bip65",
      "version": 4,
      "reject": {
        "status": false
      }
    }
  ],
  "bip9_softforks": {
    "csv": {
      "status": "defined",
      "startTime": 1462060800,
      "timeout": 1493596800,
      "since": 0
    },
    "segwit": {
      "status": "defined",
      "startTime": 1479168000,
      "timeout": 1510704000,
      "since": 0
    }
  }
}
```

## Neo4j (release 3.3.x).

### Add the repository.
To install Neo4j in a proper way, you have to add it the repository the list of sources with the following commands :

```
wget -O - https://debian.neo4j.org/neotechnology.gpg.key | apt-key add -
echo "deb http://debian.neo4j.org/repo stable/" | tee /etc/apt/sources.list.d/neo4j.list
```

### Install.
Install neo4j with this command :
```
apt-get update;apt-get -y install neo4j=1:3.3.4;apt-mark hold neo4j
```
According to your needs, you can change the neo4 configuration ( `/etc/neo4j/neo4j.conf` ) : 
* `dbms.directories.data` : to set where neo4j should store data.
* `dbms.memory.pagecache.size` : The amount of memory to use for mapping the store files. In my case : 16g.
* `dbms.memory.heap.initial_size` : heap initial size. In my case : 8g.
* `dbms.memory.heap.max_size` : heap maximal size. In my case : 8g.
* `dbms.connectors.default_listen_address` : uncomment and set it to `0.0.0.0` to allow access to neo4j from outside.
* `dbms.connector.bolt.listen_address`: uncomment and set it to `0.0.0.0:7687` to allow access to neo4j from outside.
* `dbms.connector.http.listen_address` : uncomment and set it to `0.0.0.0:7474` to allow access to neo4j from outside.
* `dbms.connector.https.listen_address` : uncomment and set it to `0.0.0.0:7473` to allow access to neo4j from outside.

### Check if neo4j is running.
In the console, type `service neo4j status`, you should get a reponse looking like this : 
```
● neo4j.service - Neo4j Graph Database
   Loaded: loaded (/lib/systemd/system/neo4j.service; disabled; vendor preset: enabled)
   Active: active (running) since Sun 2018-01-28 20:42:21 UTC; 3min 58s ago
 Main PID: 2397 (java)
```

### Change database password.
To change the neo4J default password, use the command line :
```
curl -H "Content-Type: application/json" -X POST -d '{"password":"YOUR_NEW_PASSWORD"}' -u neo4j:neo4j http://localhost:7474/user/neo4j/password
```

_note : wait a bit before running this command because neo4j needs some time to start._

## Blockchain2graph.

### Create a user.
```
useradd -s /usr/sbin/nologin -r -m -d /home/blockchain2graph blockchain2graph
```

### Download Blockchain2graph.
You can download Blockchain2graph with the command :
```
mkdir /var/blockchain2graph
wget -O /var/blockchain2graph/blockchain2graph.jar https://github.com/straumat/blockchain2graph/releases/download/version-2.2/blockchain2graph.jar
```

### Configure Blockchain2graph.
Now that we have downloaded blockchain2graph.jar, we have to update the blockchain2graph configuration file.

First step, extract the default configuration from the war :
```
cd /var/blockchain2graph
jar xvf blockchain2graph.jar BOOT-INF/classes/application.properties
```

Second step, edit it with your favorite text editor :
```
vim BOOT-INF/classes/application.properties
```

And change the configuration parameters according to your needs :
* `blockchain2graph.address` : Your server IP Address (used by the console).
* `blockchain2graph.port` : Your server port (used by the console).
* `blockchain2graph.date.format` : Date format used to display date in the console.
* `bitcoind.hostname` : Bitcoind server ip to connect to.
* `bitcoind.port` : Bitcoind server port to connect to.
* `bitcoind.username` : Bitcoind username to connect to.
* `bitcoind.password` : Bitcoind password to connect to.
* `spring.data.neo4j.uri` : Connection URI to connect to the neo4j database (example : `bolt://neo4j:b2g135!@localhost`).

Last step, put this file back into the blockchain2graph war with the command :
```
jar -uf blockchain2graph.jar BOOT-INF/classes/application.properties
```

### Setup rights
We will change the owner of the jar
```
chown blockchain2graph:blockchain2graph /var/blockchain2graph/blockchain2graph.jar
```

### Create a service.
We will now create a service to run blockchain2graph : 
```
touch /etc/systemd/system/blockchain2graph.service
```
Here is the content : 
```
[Unit]
Description=Blockchain2graph
After=syslog.target
 
[Service]
User=blockchain2graph
ExecStart=/var/blockchain2graph/blockchain2graph.jar SuccessExitStatus=143 
 
[Install] 
WantedBy=multi-user.target
```

### Create a service.

### Check if blockchain2graph is running.
You can now connect to the blockchain2graph console at : `http://YOUR_IP:YOUR_PORT/blockchain2graph/`.

If it's not working, check the tomcat logs by looking at the file `/var/lib/tomcat8/logs/catalina.out`.