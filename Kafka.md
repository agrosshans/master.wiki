# Kafka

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


    $ cd /usr/local/kafka/config ; vi server.properties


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

    $ vi /usr/local/kafka/bin/kafka-server-start.sh

change from:    
> export KAFKA_HEAP_OPTS="-Xmx2G -Xms1G"

to:    
> export KAFKA_HEAP_OPTS="-Xmx300M -Xms200M"

### start Kafka

    $ cd /usr/local/kafka ; kafka-server-start.sh config/server.properties

### logs location

    $ cd /var/log/kafka-logs.   
    $ tail -f 


### Create a topic

Let's create a topic named "test" with a single partition and only one replica:

> bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test


We can now see that topic if we run the list topic command:

> bin/kafka-topics.sh --list --zookeeper localhost:2181.   
test