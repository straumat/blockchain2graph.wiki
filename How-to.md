# How-to

## Reset the database.
First, stop tomcat8 & neo4j services with the commands : 
```
service tomcat8 stop;service neo4j stop
```

Then, delete all the data : 
```
rm -rdf /var/lib/neo4j/data/
```

Restart the service neo4j service with the command : 
```
service neo4j start
```

You will have to set again the password with the command : 
```
curl -H "Content-Type: application/json" -X POST -d '{"password":"YOUR_NEW_PASSWORD"}' -u neo4j:neo4j http://localhost:7474/user/neo4j/password
```

restart tomcat : 
```
service tomcat8 start
```

## Database backup
```
sudo neo4j-admin dump --database=graph.db --to=/mnt/disk/backup/2016-11-03.dump
```

## Audit tomcat8 and neo4j memory.
On your server create, a file named `jstatd.policy` with this content : 
```
grant codebase "file:${java.home}/../lib/tools.jar" {
        permission java.security.AllPermission;
};
```

Then run on your server :
```
jstatd -J-Djava.security.policy=jstatd.policy

```

On your computer, run `jvisualvm` and connect to your server.

## Commands for deployment.

### Deploy a new application.
```
rm blockchain2graph.war;service tomcat8 stop;rm -rdf /var/lib/tomcat8/logs/*;rm -rdf /var/lib/tomcat8/webapps/*;service tomcat8 start;wget -O blockchain2graph.war https://s3.amazonaws.com/oak-invest/straumat/blockchain2graph/119/119.1/target/blockchain2graph-0.2-SNAPSHOT.war;jar -uf blockchain2graph.war WEB-INF/classes/application.properties;cp blockchain2graph.war /var/lib/tomcat8/webapps
```

### Deploy a new application and reset the database.
```
rm blockchain2graph.war;service tomcat8 stop;service neo4j stop;rm -rdf /var/lib/tomcat8/logs/*;rm -rdf /var/lib/tomcat8/webapps/*;rm -rdf /var/lib/neo4j/data/;service neo4j start;service tomcat8 start;sleep 60;curl -H "Content-Type: application/json" -X POST -d '{"password":"PASSWORD"}' -u neo4j:neo4j http://localhost:7474/user/neo4j/password;rm blockchain2graph.war;wget -O blockchain2graph.war https://s3.amazonaws.com/oak-invest/straumat/blockchain2graph/119/119.1/target/blockchain2graph-0.2-SNAPSHOT.war;jar -uf blockchain2graph.war WEB-INF/classes/application.properties;cp blockchain2graph.war /var/lib/tomcat8/webapps
```
## Make a release.
In the blockchain2graph directory.

### Start the release
First of all, change the docker-compose release number of blockchain2graph.
```
mvn jgitflow:release-start
```
### Finalize the release
```
mvn jgitflow:release-finish
```
### Push all commits and tags
```
git push --tags;git push origin master;git push origin development
```