## Debian server (release 8.7).
We choosed a [Debian Jessie](https://www.debian.org/releases/jessie/), you can download it [here](https://www.debian.org/distrib/netinst).

We need some packages to be installed in order to make blockchain2graph work, you can install them with this command :
```
apt-get -y install build-essential module-assistant autoconf libssl-dev libboost-dev libboost-chrono-dev libboost-filesystem-dev libboost-program-options-dev libboost-system-dev libboost-test-dev libboost-thread-dev git libtool shtool autogen pkg-config vim libevent-dev wget curl locate ntp;apt-get update;apt-get -y upgrade
```

## Bitcoin core (release 0.13.x).
Bitcoin core is not available as a package so we are going to download sources, build and create a Linux daemon.

### Get the sources.
```
cd /root  
git clone -b v0.13.2 https://github.com/bitcoin/bitcoin.git
```

### Compile and install.
```
cd /root/bitcoin  
./autogen.sh
./configure --without-gui --disable-wallet  
make && make install
```

### Create a system user.
```
useradd -s /usr/sbin/nologin -r -m -d /home/bitcoin bitcoind
```

### Set bitcoind configuration.
Now, we have to create a configuration file for the bitcoind deamon. Let's start by creating the directory : `mkdir /home/bitcoin/.bitcoin` and after that, create a file named `bitcoin.conf` in that directory.

Blockchain2graph needs to connect to a bitcoind node accepting REST queries and the bitcoind must reply to `getrawtransaction` queries. To do so, your `bitcond.conf` file must contain the line `txindex=1`.

If Blockchain2graph is not on the same server than bitcoind, you have to change your `bitcond.conf` file to allow REST queries from other IP :

```
rpcuser=bitcoinrpc
rpcpassword=YOUR_BITCOIND_PASSWORD
server=1
rest=1
rpcallowip=AN_IP_ADRESS_TO_ALLOW
rpcallowip=ANOTHER_IP_ADRESS_TO_ALLOW
```

### Setup the linux service.
You have to create a file named `bitcoind` in `/etc/init.d/`, you can copy our [bitcoind service code here](https://gist.github.com/straumat/e9de9eeabdbe6fed2399).

After that, you have to make it executable with the command :
```
chmod +x /etc/init.d/bitcoind
```
and finally, add it as a system init script :
```
update-rc.d bitcoind defaults
```

### Check if bitcoind is running.
After starting the daemon with the command `service bitcoind start`, use this command :
```
bitcoin-cli -datadir=/home/bitcoin/ -conf=/home/bitcoin/.bitcoin/bitcoin.conf getinfo
```
You should get a reply looking this :
```
bitcoin-cli getinfo
{
 “version” : 110200,
 “protocolversion” : 70002,
 “walletversion” : 60000,
 “balance” : 0.00000000,
 “blocks” : 1504,
 “timeoffset” : 0,
 “connections” : 2,
 “proxy” : “”,
 “difficulty” : 1.00000000,
 “testnet” : false,
 “keypoololdest” : 1448293929,
 “keypoolsize” : 101,
 “paytxfee” : 0.00000000,
 “relayfee” : 0.00005000,
 “errors” : “”
}
```

## Java (release 8.x).

### Add Java 8 PPA.
You need to add webupd8team Java PPA repository in your system by creating a file `/etc/apt/sources.list.d/java-8-debian.list` with the two following commands :  
```
echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" > /etc/apt/sources.list.d/java-8-debian.list  
echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" >> /etc/apt/sources.list.d/java-8-debian.list  
```

Then, you can import GPG key on your system for validate packages before installing them :   
```
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys EEA14886
```

### Install.
Now use the following command to update apt cache and install Java 8 on your Debian system :
```
apt-get update;apt-get -y install oracle-java8-installer;apt-get -y install oracle-java8-set-default
```

### Verify Java version.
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

### Create a link for defaut release.
You have to create a link to allow deamon to find the Java sdk :
```
ln -s /usr/lib/jvm/java-8-oracle /usr/lib/jvm/default-java
```

## Neo4j (release 3.1.x).

### Add the repository.
To use the repository add it to the list of sources with the command :
```
wget -O - https://debian.neo4j.org/neotechnology.gpg.key | apt-key add -
echo 'deb http://debian.neo4j.org/repo stable/' | tee /etc/apt/sources.list.d/neo4j.list
apt-get update
```

### Install.
To install neo4j juste type :
```
apt-get -y install neo4j
```

### Check if neo4j is running.
On the commande line, just type `neo4j status`, you should get a reponse looking like that : `Neo4j is already running (pid 1349).`

### Change database password.
To change the neo4J default password, use the command line :
```
curl -H "Content-Type: application/json" -X POST -d '{"password":"YOUR_NEW_PASSWORD"}' -u neo4j:neo4j http://localhost:7474/user/neo4j/password
```

## Tomcat (release 8).

### Install Tomcat.
Luckily, Tomcat is included in the default Debian repositories. To get the basic package, we can update our package source list and then install the main package with the command :
```
apt-get update;apt-get -y install tomcat8
```

Then we need to create a directory for neo4j configurations and the know_hosts configuration file with the commands : 
```
mkdir /usr/share/tomcat8/.neo4j
touch /usr/share/tomcat8/.neo4j/known_hosts
setfacl -R -m u:tomcat8:rwx,d:u:tomcat8:rwx /usr/share/tomcat8/.neo4j/known_hosts
```

### Change tomcat configuration.
To deal with memory issues, we will change the defalt memory configuration by creating the `setenv.sh` file in the `/usr/share/tomcat8/bin/` directory.

THe content should be : 
```
export CATALINA_OPTS="-server -Xms1024m -Xmx1024m -XX:PermSize=64M -XX:MaxPermSize=256m -XX:+UseConcMarkSweepGC"
```
and restart Tomcat :
```
service tomcat8 restart
```

### Check if Tomcat is running.
You can check if Tomcat is running, you can type : `service tomcat8 status`

You should get a reply like :
```
● tomcat8.service - LSB: Start Tomcat.
   Loaded: loaded (/etc/init.d/tomcat8)
   Active: active (running) since mer. 2016-11-16 22:32:02 CET; 26min ago
  Process: 2012 ExecStart=/etc/init.d/tomcat8 start (code=exited, status=0/SUCCESS)
```

## Blockchain2graph.

### Download Blockchain2graph.
You can download Blockchain2graph with the command :
```
cd /root  
wget -O blockchain2graph.war  https://github.com/straumat/blockchain2graph/releases/download/version-0.1/blockchain2graph-0.1.war
```

### Configure Blockchain2graph.
Now, we have to update the blockchain2graph configuration file.

We extract it from the war :
```
jar xvf blockchain2graph.war WEB-INF/classes/application.properties
```

Edit it with your favorite editor :
```
vim WEB-INF/classes/application.properties
```

Here are the configuration parameters you can change :
* `blockchain2graph.address` : Your server IP Address (used by the console to connect).
* `blockchain2graph.port` : Your server port (used by the console to connect).
* `blockchain2graph.date.format` : Date format used to display date in the application.
* `blockchain2graph.batch.enabled` : Enable / disable the batch importing data from blockchain.
* `bitcoind.hostname` : Bitcoind server ip to connect to.
* `bitcoind.port` : Bitcoind server port to connect to.
* `bitcoind.username` : Bitcoind username to connect to.
* `bitcoind.password` : Bitcoind password to connect to.
* `spring.data.neo4j.uri` : Connection URI to connect to the neo4j database (example : `bolt://neo4j:b2g@localhost`).

Put it back into the blockchain2graph war with the command :
```
jar -uf blockchain2graph.war WEB-INF/classes/application.properties
```

### Deploy blockchain2graph in Tomcat.
To deploy the war, you just have to copy it to the tomcat webapps directory :
```
mv blockchain2graph.war /var/lib/tomcat8/webapps
```

### Check if blockchain2graph is running.
You can now connect to the blockchain2graph console at : `http://YOUR_IP:8080/blockchain2graph/`.

You should see something like this :  [[https://github.com/straumat/blockchain2graph/blob/gh-pages/images/b2g-console-screenshot.png]]

If it's not working, you can check the tomcat logs by looking at the file `/var/lib/tomcat8/logs/catalina.out`.

### Create index in neo4J to improve performances.
To create the required indexes, launch the neo4j console with the command `cypher-shell` and enter this :
```
CREATE INDEX ON :BitcoinAddress(address);
CREATE INDEX ON :BitcoinTransaction(txId);
```
**You are done ! feel free to contact me.**
