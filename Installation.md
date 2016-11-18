## Debian server.
We choosed a [Debian Jessie](https://www.debian.org/releases/jessie/) distribution, you can download it [here](https://www.debian.org/distrib/netinst).

We need some packages to be installed in order to make blockchain2graph work, you can install them with this command :
```
apt-get install build-essential module-assistant autoconf libssl-dev libboost-dev libboost-chrono-dev libboost-filesystem-dev libboost-program-options-dev libboost-system-dev libboost-test-dev libboost-thread-dev git libtool shtool autogen pkg-config vim libevent-dev wget curl;apt-get update;apt-get upgrade
```

## Bitcoin core (release 0.13).
Bitcoin core is not available as a package so we are going to download sources, build them and create a Linux daemon.

### First step : get the sources.
```
cd /root  
git clone -b 0.13 https://github.com/bitcoin/bitcoin.git
```

### Second step : Compile and install.
```
cd /root/bitcoin  
./autogen.sh
./configure --without-gui --disable-wallet  
make && make install
```

### Third step : Create a system user.
```
useradd -s /usr/sbin/nologin -r -m -d /home/bitcoin bitcoind
```

### Fourth step : bitcoind configuration.
Now, we have to create a configuration file for the bitcoind deamon.

Let's start by creating the directory : `mkdir /home/bitcoin/.bitcoin` and after that, create a file named `bitcoin.conf` in that directory.

## Java (release 8).

### First step : Add Java 8 PPA.
You need to add webupd8team Java PPA repository in your system by creating a file `/etc/apt/sources.list.d/java-8-debian.list` with the two following commands :  
```
echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" > /etc/apt/sources.list.d/java-8-debian.list  
echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" >> /etc/apt/sources.list.d/java-8-debian.list  
```

Then, you can import GPG key on your system for validate packages before installing them :   
```
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys EEA14886
```

### Second step : install.
Now use the following command to update apt cache and install Java 8 on your Debian system :
```
apt-get update;apt-get install oracle-java8-installer;apt-get install oracle-java8-set-default
```

### Third step : verify Java version.
At this stage you have installed oracle Java on your Debian system. Use the following command to verify installed version of Java on your system :  
```
java -version
```

You should see something like that appears :
```
java version "1.8.0_111"
Java(TM) SE Runtime Environment (build 1.8.0_111-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.111-b14, mixed mode)
```

### Fourth step : Make a link.
You have to create a link to allow deamon to find the Java sdk :
```
ln -s /usr/lib/jvm/java-8-oracle /usr/lib/jvm/default-java
```

## Neo4j (release 3.0).

### First step : Add the repository.
To use the repository add it to the list of sources with the command :
```
wget -O - https://debian.neo4j.org/neotechnology.gpg.key | apt-key add -
echo 'deb http://debian.neo4j.org/repo stable/' | tee /etc/apt/sources.list.d/neo4j.list
apt-get update
```

### Second step : Install.
To install neo4j juste type :
```
apt-get install neo4j
```

### Third step : Check if neo4j is running.
On the commande line, just type `neo4j statuts`, you should get a reponse looking like that : `Neo4j is already running (pid 1349).`

### Fourth step : Change database password.
To change the neo4J default password, use the command line :
```
curl -H "Content-Type: application/json" -X POST -d '{"password":"YOUR_NEW_PASSWORD"}' -u neo4j:neo4j http://localhost:7474/user/neo4j/password
```

## Tomcat (release 8).

### First step : Install Tomcat.
Luckily, Tomcat is included in the default Debian repositories. To get the basic package, we can update our package source list and then install the main package with the command :
```
apt-get update;apt-get install tomcat8
```

### Second step : Check if Tomcat is running.
You can check if Tomcat is running, you can type : `service tomcat8 status`

You should get a reply like :
```
● tomcat8.service - LSB: Start Tomcat.
   Loaded: loaded (/etc/init.d/tomcat8)
   Active: active (running) since mer. 2016-11-16 22:32:02 CET; 26min ago
  Process: 2012 ExecStart=/etc/init.d/tomcat8 start (code=exited, status=0/SUCCESS)
```

## Blockchain2graph.

### First step : Download Blockchain2graph.
You can download Blockchain2graph with the command :
```
wget -O blockchain2graph.war  https://s3.amazonaws.com/oak-invest/straumat/blockchain2graph/54/54.1/target/blockchain2graph-0.0.1-SNAPSHOT.war
```
FIXME Set the 0.1 release URL.

### Second step : Configure Blockchain2graph.
Now, we have to update the blockchain2graph configuration file.

We extract it from the war :
```
jar xvf blockchain2graph.war WEB-INF/classes/application.properties
```

Edit it with your favorite editor :
```
vim WEB-INF/classes/application.properties
```
Here are the configuration parameter you can change :
* `blockchain2graph.address` : .
* `blockchain2graph.port` : .
* `blockchain2graph.date.format` : .
* `blockchain2graph.batch.enabled` : .
* `bitcoind.hostname` : .
* `bitcoind.port` : .
* `bitcoind.username` : .
* `bitcoind.password` : .
* `spring.data.neo4j.uri` : .


Put it back into the blockchain2graph war with the command :
```
jar -uf blockchain2graph.war WEB-INF/classes/application.properties
```

### Third step : Deploy blockchain2graph to Tomcat.
To deploy the war, you just have to copy it to the tomcat webapps directory :
```
mv blockchain2graph.war /var/lib/tomcat8/webapps
```

### Fourth step : Check blockchain2graph is running.
You can now connect to the blockchain2graph console at the address : `http://YOUR_IP:8080/blockchain2graph/`
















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
