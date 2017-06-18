# To run multiple vehicle nodes in the DEV environment (middleware + clusterhead+ nodes in a single host). 
---
## There are two ways to do it.
1. Build your own docker image + Everything Else.
2. Use a preexisting docker image + Everything Else.

## Build your own docker image + Everything Else.
1. Download ***Apache Kafka*** in your computer to some desired folder. In file `~/kafka/config/server.properties` change the `advertised.listeners=PLAINTEXT://127.0.0.1:9092` to `advertised.listeners=PLAINTEXT://$your_Public_IP:9092`, and then start Zookeeper and Kafka. This will act as your middleware device now. Make sure before you start any docker container, the Kafka+Zookeeper in your middleware is already running.

2. Go inside `~/NSL-Spindle/Vehicle/Vehicle-Node` and run `sbt assembly` to build the base Spindle Jar File.

3. Go inside `~/NSL-Spindle/Vehicle/Vehicle-Node` and run `./build.sh'. This will build a docker image on top of the jar and deploy it to `nslrpi` dockerhub account. 
 - [ ] To Do : Make this flag based so that deployment to dockerhub can be skipped.

4. Now you have the docker image in your computer. I will assume, docker is already installed. If not please refer to [Docker Installation Guide](https://docs.docker.com/engine/installation/). Also don't forget to add yourself to the docker group to run docker commands as non-root user. [Manage Docker as a non-root user](https://docs.docker.com/engine/installation/linux/linux-postinstall/).
 
5. Edit the `runSimulations.sh` file and assign $your_public_ip to all the `MIDDLEWARE_HOST_NAME` variables inside the file. This makes the docker containers know where the middleware advertised listener port is.

6. RUN `./runSimulations.sh $i` where `$i` is the number of node instances you want. The cluster head will be an additional node which will spawn apart from these `$i` nodes.

7. Your docker nodes should be up and running. Also don't forget to add yourself to the docker group to run docker commands as non-root user. [Manage Docker as a non-root user](https://docs.docker.com/engine/installation/linux/linux-postinstall/). To check run, `docker ps`; the clusterhead should be named as `SPINDLE-CLUSTERHEAD` and the rest of the nodes as `SPINDLE-NODE$i`.

8. To use spark, go to `~/NSL-Spindle/Test-Spark-Application/` and point the `/src/main/scala/edu/rpi/cs/nsl/spindle/spark/test/Main.scala` to Middleware IP. Refer to [Quickstart](https://github.com/akaanirban/NSL-Spindle/wiki/QuickStart-Guide) Wiki.

9. Should see results now.


## Use a pre-existing docker image.
1. Download ***Apache Kafka*** in your computer to some desired folder. In file `~/kafka/config/server.properties` change the `advertised.listeners=PLAINTEXT://127.0.0.1:9092` to `advertised.listeners=PLAINTEXT://$your_Public_IP:9092`, and then start Zookeeper and Kafka. This will act as your middleware device now. Make sure before you start any docker container, the Kafka+Zookeeper in your middleware is already running.

2. Go inside `~/NSL-Spindle/Vehicle/Vehicle-Node` and run `sbt assembly` to build the base Spindle Jar File.

3. Make sure Docker is installed in your computer. Do a `docker pull nslrpi/spindle-node`. Now you have the docker image in your computer. 

4. Execute steps 5-9 of the previous procedure.

### ***To STOP*** the simulation execute the `~/NSL-Spindle/Vehicle/Vehicle-Node/stopSimulation.sh` file. This will kill all the containers and stop the simulation.
- [ ] TO DO: Make simulations Gracefully stop.