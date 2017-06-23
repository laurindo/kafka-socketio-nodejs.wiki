Welcome to the kafka-socketio-nodejs wiki!

### Requirements to run the project in local
* install zookeeper (version used: zookeeper-3.4.8)
[http://apache.mirrors.hoobly.com/zookeeper/zookeeper-3.4.8/](http://apache.mirrors.hoobly.com/zookeeper/zookeeper-3.4.8/)

* install kafka (version used: kafka_2.11-0.10.2.1)
[https://www.apache.org/dyn/closer.cgi?path=/kafka/0.10.2.1/kafka_2.10-0.10.2.1.tgz](https://www.apache.org/dyn/closer.cgi?path=/kafka/0.10.2.1/kafka_2.10-0.10.2.1.tgz)

### Setting up zookeeper
* See this tutorial: https://dzone.com/articles/running-apache-kafka-on-windows-os

### Setting up kafka
* See this tutorial: https://dzone.com/articles/running-apache-kafka-on-windows-os

### Concepts initial
* **zookeeper** - Zookeeper provides multiple features for distributed applications like distributed configuration management , self election / consensus building , coordination and locks. See good explanation about it [https://www.quora.com/What-is-the-actual-role-of-ZooKeeper-in-Kafka](https://www.quora.com/What-is-the-actual-role-of-ZooKeeper-in-Kafka)

* **kafka** - is a distributed streaming platform good to use pub/sub to streams records similar to message queue or similar messaging system, build real time streaming applications that transform or react to the streams of data.
_see more_ : [http://kafka.apache.org/documentation/#gettingStarted](http://kafka.apache.org/documentation/#gettingStarted)

* **producer** - allows an application publish a stream of records

* **consumer** - allows an application to subscribe to one or more topics and process the stream of records produced to them

* **topic** - is a category or feed name which records are published.

* In resume - producers(write) and consumer(reads)
* See more about kafka [http://kafka.apache.org/intro](http://kafka.apache.org/intro)
* Our ptoject on nodej use kafka-node [https://www.npmjs.com/package/kafka-node](https://www.npmjs.com/package/kafka-node)

### Getting Started our backend

``
npm install
``

### Run server

``
npm run dev
``

### Testing communication between kafka -> socket.io -> frontend
    POST
    http://localhost:3000/api/kafka/send?topic=socketTopicTest
    Body JSON
    {"type": "TASK"}





