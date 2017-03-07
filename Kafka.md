# Kafka

[https://kafka.apache.org/quickstart](https://kafka.apache.org/quickstart).   
[http://blog.d2-si.fr/2015/11/05/apache-kafka-3/](http://blog.d2-si.fr/2015/11/05/apache-kafka-3/)

### install

from Aureliens-MacBook-Pro:

    $ cd /usr/local/etc/ansible 
    $ ansible-playbook install_kafka.yml

### zookeeper config

    $ cd /usr/local/kafka/config ; vi zookeeper.properties


> \# the directory where the snapshot is stored.
> dataDir=/usr/share/_zookeeper-2_/tmp/
> \# the port at which the clients will connect
> clientPort=2181
> \# disable the per-ip limit on the number of connections since this is a non-production config
> maxClientCnxns=0


### Kafka config


    $ cd /usr/local/kafka ; vi config/server.properties


> \# The id of the broker. This must be set to a unique integer for each broker.  
> **broker.id=1**

> \# A comma seperated list of directories under which to store log files. 
> log.dirs=/var/log/kafka-logs

> \# Zookeeper connection string (see zookeeper docs for details).  
> \# This is a comma separated host:port pairs, each corresponding to a zk. 
> \# server. e.g. "127.0.0.1:3000,127.0.0.1:3001,127.0.0.1:3002".  
> \# You can also append an optional chroot string to the urls to specify the. 
> \# root directory for all kafka znodes.  
> **zookeeper.connect=zoo1:2181,zoo2:2181,zoo3:2181**


### change the memory allocation

    $ cd /usr/local/kafka ; vi bin/kafka-server-start.sh

change from:    
> export KAFKA_HEAP_OPTS="-Xmx2G -Xms1G"

to:    
> export KAFKA_HEAP_OPTS="-Xmx300M -Xms200M"

### start Kafka

    $ cd /usr/local/kafka ; bin/zookeeper-server-start.sh -daemon config/zookeeper.properties  
    $ cd /usr/local/kafka ; bin/kafka-server-start.sh -daemon config/server.properties

    debug.   
    $ cd /usr/local/kafka ; bin/kafka-server-start.sh -daemon config/server.properties

### stop Kafka

    $ cd /usr/local/kafka ; bin/kafka-server-stop.sh    
    $ cd /usr/local/kafka ; bin/zookeeper-server-stop.sh


### logs location

    $ cd /var/log/kafka-logs.   
    $ tail -f 


### Create a topic

Let's create a topic named "test" with a single partition and only one replica:

    $ cd /usr/local/kafka ; bin/kafka-topics.sh --create --zookeeper zoo1:2181 --replication-factor 1 --partitions 1 --topic test


We can now see that topic if we run the list topic command:

    $ cd /usr/local/kafka ; bin/kafka-topics.sh --list --zookeeper zoo1:2181
test


delete a topic

    $ cd /usr/local/kafka ; bin/kafka-topics.sh --delete --topic test --zookeeper zoo1:2181
    Topic test2 is marked for deletion.    
    Note: This will have no impact if delete.topic.enable is not set to true.    

### Send some messages

Kafka comes with a command line client that will take input from a file or from standard input and send it out as messages to the Kafka cluster. By default, each line will be sent as a separate message.

Run the producer and then type a few messages into the console to send to the server.

    $ cd /usr/local/kafka ; bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test.   
    This is a message.   
    This is another message.   

#### Start a consumer

Kafka also has a command line consumer that will dump out messages to standard output.

    $ cd /usr/local/kafka ; bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning.   
    This is a message.   
    This is another message.    

If you have each of the above commands running in a different terminal then you should now be able to type messages into the producer terminal and see them appear in the consumer terminal.

All of the command line tools have additional options; running the command with no arguments will display usage information documenting them in more detail.