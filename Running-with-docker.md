_Before using Docker you have to install it on your system thanks to the documentations : [Docker Installation](https://docs.docker.com/engine/installation/) & [Docker Compose Installation](https://docs.docker.com/compose/install/). To avoid having to sudo every command, do `sudo gpasswd -a $USER docker`._

With docker you can easily launch a complete platform with _bitcoind_, _neo4j_ and a _tomcat_ including _blockchain2graph.war_.

After building the application with `mvn clean package`, go to the blockchain2graph source directory and type : ` docker-compose up -d`.

You can bow see the blockchain2graph console at [http://localhost:8080/blockchain2graph/](http://localhost:8080/blockchain2graph/) and the neo4j console at [http://localhost:7474/browser/](http://localhost:7474/browser/).

_note : if you need to view logs, just type : `docker-compose logs -f`_.