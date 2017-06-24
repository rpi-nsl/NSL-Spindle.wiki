# To run multiple vehicle nodes in the DEV environment (middle-ware + clusterhead+ nodes in a single host). 
---
## There are two ways to do it.
1. Use a preexisting docker image + Continue with rest of the stuff.
2. Build your own docker image + Continue with rest of the stuff.

## Use a pre-existing docker image.
1. Make sure Docker is installed in your computer. If not please refer to [Docker Installation Guide](https://docs.docker.com/engine/installation/). Now before you proceed further, you ***need*** to add yourself to the the docker group so that you can run docker commands as a non-root user. Please refer to [Manage Docker as a non-root user](https://docs.docker.com/engine/installation/linux/linux-postinstall/).

After this, run 
`docker pull nslrpi/spindle-node`
Running this command will download the docker image for the Spindle on your machine from docker hub NSL repository. 

2. Download ***Apache Kafka*** in your computer to some desired folder. You can download Kafka from the following page [Link](http://www-us.apache.org/dist/kafka/0.10.2.0/kafka_2.11-0.10.2.0.tgz) and `un-tar` it to the folder you want i.e. RUN: 
```shell
> tar -xzf kafka_2.11-0.10.2.0.tgz
> mv kafka_2.11-0.10.2.0 kafka
```
In file `~/kafka/config/server.properties` change the `advertised.listeners=PLAINTEXT://127.0.0.1:9092` to `advertised.listeners=PLAINTEXT://$your_Public_IP:9092`, and then start Zookeeper and Kafka. 

The do the following steps:
+ Start the Zookeeper Server (we will start a single node zookeeper instance):  
`bin/zookeeper-server-start.sh config/zookeeper.properties`  
+ Start the Kafka Server:  
`bin/kafka-server-start.sh config/server.properties`  
This will start the kafka+Zookeeper setup in your local machine and will act as your middle-ware device now. Make sure that the Kafka+Zookeeper in your middle-ware is already running before you start any docker container.

3. Go inside `~/NSL-Spindle/Vehicle/Vehicle-Node` folder. 

4. Edit the `runSimulations.sh` file and assign $your_public_ip to all the `middle-ware_HOST_NAME` variables inside the file. This makes the docker containers know where the middle-ware advertised listener port is.
 
5. RUN 
```shell
> ./runSimulations.sh $i
```
where `$i` is the number of node instances you want. The cluster head will be an additional node which will spawn apart from these `$i` nodes.

6. On executing this, the docker nodes should be up and running as separate docker containers. To check the running containers, run, `docker ps`; the clusterhead should be named as `SPINDLE-CLUSTERHEAD` and the rest of the nodes as `SPINDLE-NODE$i`. The following is a sample output:
[[images/docker_ps_output.jpg]]

7. To use spark, go to `~/NSL-Spindle/Test-Spark-Application/` and point the `/src/main/scala/edu/rpi/cs/nsl/spindle/spark/test/Main.scala` to middle-ware IP. Refer to [Quickstart](https://github.com/akaanirban/NSL-Spindle/wiki/QuickStart-Guide) Wiki.

8. You should be able to see results in the Spark output now.


## Build your own docker image + Everything Else.
1. Make sure Docker is installed in your computer. If not please refer to [Docker Installation Guide](https://docs.docker.com/engine/installation/). Now before you proceed further, you ***need*** to add yourself to the the docker group so that you can run docker commands as a non-root user. Please refer to [Manage Docker as a non-root user](https://docs.docker.com/engine/installation/linux/linux-postinstall/).

2. Download ***Apache Kafka*** in your computer to some desired folder. You can download Kafka from the following page [Link](http://www-us.apache.org/dist/kafka/0.10.2.0/kafka_2.11-0.10.2.0.tgz) and `un-tar` it to the folder you want i.e. RUN: 
```shell
> tar -xzf kafka_2.11-0.10.2.0.tgz
> mv kafka_2.11-0.10.2.0 kafka
```
In file `~/kafka/config/server.properties` change the `advertised.listeners=PLAINTEXT://127.0.0.1:9092` to `advertised.listeners=PLAINTEXT://$your_Public_IP:9092`, and then start Zookeeper and Kafka. 

The do the following steps:
+ Start the Zookeeper Server (we will start a single node zookeeper instance):  
`bin/zookeeper-server-start.sh config/zookeeper.properties`  
+ Start the Kafka Server:  
`bin/kafka-server-start.sh config/server.properties`  
This will start the kafka+Zookeeper setup in your local machine and will act as your middle-ware device now. Make sure that the Kafka+Zookeeper in your middle-ware is already running before you start any docker container.

3. Go inside `~/NSL-Spindle/Vehicle/Vehicle-Node` and run `sbt assembly` to build the base Spindle Jar File.

4. Go inside `~/NSL-Spindle/Vehicle/Vehicle-Node` and run `./build.sh'. This will build a docker image on top of the jar and deploy it to `nslrpi` dockerhub account. 
 - [ ] To Do : Make this flag based so that deployment to dockerhub can be skipped.

5. Now you will have the docker image in your computer. I will assume, docker is already installed form 1st step. Go inside `~/NSL-Spindle/Vehicle/Vehicle-Node` folder.
 
5. Edit the `runSimulations.sh` file and assign $your_public_ip to all the `middle-ware_HOST_NAME` variables inside the file. This makes the docker containers know where the middle-ware advertised listener port is.

6. RUN 
```shell
> ./runSimulations.sh $i
```
where `$i` is the number of node instances you want. The cluster head will be an additional node which will spawn apart from these `$i` nodes.

7. On executing this, the docker nodes should be up and running as separate docker containers. To check the running containers, run, `docker ps`; the clusterhead should be named as `SPINDLE-CLUSTERHEAD` and the rest of the nodes as `SPINDLE-NODE$i`. The following is a sample output:
[[images/docker_ps_output.jpg]]

8. To use spark, go to `~/NSL-Spindle/Test-Spark-Application/` and point the `/src/main/scala/edu/rpi/cs/nsl/spindle/spark/test/Main.scala` to middle-ware IP. Refer to [Quickstart](https://github.com/akaanirban/NSL-Spindle/wiki/QuickStart-Guide) Wiki.

9. You should be able to see results in the Spark output now.


### ***To STOP*** the simulation execute the `~/NSL-Spindle/Vehicle/Vehicle-Node/stopSimulation.sh` file. This will copy all log files from inside containers to Host and then kill all the containers and stop the simulation.
- [ ] TO DO: Make simulations Gracefully stop.