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