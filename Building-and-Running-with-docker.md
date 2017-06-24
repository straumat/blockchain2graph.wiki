_Before using Docker you have to install it on your system with those documentations : [Docker Installation](https://docs.docker.com/engine/installation/) & [Docker Compose Installation](https://docs.docker.com/compose/install/). To avoid having to sudo every command, please do `sudo gpasswd -a $USER docker`._

With docker you can easily launch a full platform including _bitcoind_, _neo4j_ and a _tomcat_ including _blockchain2graph.war_.

First step is to build the application and the images with the command : ` mvn install docker:build`

Then you can start the three images with the command : ` sudo docker-compose up -d`

Now you can see blockchain2graph console at [http://localhost:8080/blockchain2graph/](http://localhost:8080/blockchain2graph/) and the neo4j console at [http://localhost:7474/browser/](http://localhost:7474/browser/)

note : if you need to view logs, just type : `sudo docker-compose logs -f`