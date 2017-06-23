_Before using Docker you have to install it on your system with those documentations : [Docker Installation](https://docs.docker.com/engine/installation/) & [Docker Compose Installation](https://docs.docker.com/compose/install/). _

You can easily launch a standalone version for test purpose with docker-compose script provided.
3 containers are provided and link together : 
  - Neo4j
  - Bitcoind
  - Blockchain2graph app
  
You need to first install Docker and Docker Compose with official documentation : 
  - 
  - 
  
Then you can build Blockchain2graph with maven : 

` sudo mvn install docker:build`

And launch all 3 apps :

` sudo docker-compose up -d`

_The first time you launch Neo4j,_ you need to change default password by connecting to http://localhost:7474/ 
and log as neo4j / neo4j. You can set new password to neo4j123 to match docker-compose environment variable and restart app :

` docker-compose restart app`

Blockchain2graph is now available at `http://localhost:8080/`

If you want to view realtime logs :

` docker-compose logs -f`

Note : Bitcoin and Neo4j data are store in data folder.