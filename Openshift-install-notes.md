# Openshift install notes

install prerequisites:

[https://docs.openshift.com/enterprise/3.1/install_config/install/prerequisites.html#install-config-install-prerequisites](https://docs.openshift.com/enterprise/3.1/install_config/install/prerequisites.html#install-config-install-prerequisites)

Edit the /etc/sysconfig/docker file and add --insecure-registry 172.17.0.1/16 to the OPTIONS parameter. For example:

>
    OPTIONS='--selinux-enabled --insecure-registry 172.17.0.1/16 --log-driver=journald --signature-verification=false'
>

Install base dependencies:

Requirements:

* Ansible >= 2.6.5, Ansible 2.7 is not yet supported and known to fail
* Jinja >= 2.7
* pyOpenSSL
* python-lxml


>
    yum install centos-release-ansible26.noarch -y
    yum install --enablerepo=centos-ansible26 --disablerepo=epel ansible
    yum install --enablerepo=centos-ansible26 --disablerepo=epel pyOpenSSL
    yum install --enablerepo=centos-ansible26 --disablerepo=epel python-jinja2
    yum install --enablerepo=centos-ansible26 --disablerepo=epel python-lxml
>


Table 1. Individual Component Playbook Run Order
Playbook Name	File Location
Health Check

>/usr/share/ansible/openshift-ansible/playbooks/openshift-checks/pre-install.yml

Node Bootstrap

>/usr/share/ansible/openshift-ansible/playbooks/openshift-node/bootstrap.yml

etcd Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-etcd/config.yml

NFS Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-nfs/config.yml

Load Balancer Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-loadbalancer/config.yml

Master Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-master/config.yml

Master Additional Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-master/additional_config.yml

Node Join

>/usr/share/ansible/openshift-ansible/playbooks/openshift-node/join.yml

GlusterFS Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-glusterfs/config.yml

Hosted Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-hosted/config.yml

Monitoring Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-monitoring/config.yml

Web Console Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-web-console/config.yml

Metrics Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-metrics/config.yml

Logging Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-logging/config.yml

Prometheus Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-prometheus/config.yml

Availability Monitoring Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-monitor-availability/config.yml

Service Catalog Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-service-catalog/config.yml

Management Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-management/config.yml

Descheduler Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-descheduler/config.yml

Node Problem Detector Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-node-problem-detector/config.yml

Autoheal Install

>/usr/share/ansible/openshift-ansible/playbooks/openshift-autoheal/config.yml



> 
oc login -u system:admin -n default
>

>
oc adm policy add-cluster-role-to-user cluster-admin ngr --rolebinding-name=cluster-admin
>


>
oc login https://ose39-master01.lanathome.com:8443
Username: ngr
Password: 
Login successful.
>


### ETCD

check that the IP is in the member list:

>
    # etcdctl2 member list
    9e26d4a77579f205: name=ose39-etcd02.lanathome.com peerURLs=https://192.168.1.242:2380 clientURLs=https://192.168.1.242:2379 isLeader=true
    a62112f2cbe844cf: name=ose39-master01.lanathome.com peerURLs=https://192.168.1.201:2380 clientURLs=https://192.168.1.201:2379 isLeader=false
    d554d4f2f40dc88d: name=ose39-etcd01.lanathome.com peerURLs=https://192.168.1.241:2380 clientURLs=https://192.168.1.241:2379 isLeader=false
>

Check the current etcd cluster status:

>
    # etcdctl --cert-file=/etc/etcd/peer.crt           --key-file=/etc/etcd/peer.key           --ca-file=/etc/etcd/ca.crt       \
      --peers="https://ose39-master01.lanathome.com:2379,https://ose39-etcd01.lanathome.com:2379,https://ose39-etcd02.lanathome.com:2379" cluster-health
    member 9e26d4a77579f205 is healthy: got healthy result from https://192.168.1.242:2379
    member a62112f2cbe844cf is unhealthy: got unhealthy result from https://192.168.1.201:2379
    member d554d4f2f40dc88d is healthy: got healthy result from https://192.168.1.241:2379
    cluster is healthy
>


### list docker images

>docker images

### tail docker logs

>docker ps -a
>docker logs -f --tail 10 6bc3af250e69

### useful docker commands:

**docker ps** — Lists running containers. 

Some useful flags include: -a / -all for all containers (default shows just running) and —-quiet /-q to list just their ids (useful for when you want to get all the containers).


**docker pull** — Most of your images will be created on top of a base image from the Docker Hub registry. Docker Hub contains many pre-built images that you can pull and try without needing to define and configure your own. To download a particular image, or set of images (i.e., a repository), use docker pull.

>docker pull gluster/gluster-centos


**docker build** — The docker build command builds Docker images from a Dockerfile and a “context”. A build’s context is the set of files located in the specified PATH or URL. Use the -t flag to label the image, for example docker build -t my_container . with the . at the end signalling to build using the currently directory.


**docker run** — Run a docker container based on an image, you can follow this on with other commands, such as -it bash to then run bash from within the container. Also see Top 10 options for docker run — a quick reference guide for the CLI command. docker run my_image -it bash

  Detached vs foreground
    When starting a Docker container, you must first decide if you want to run the container in the background in a “detached” mode or in the default foreground mode:

    -d=false: Detached mode: Run container in the background, print new container id

    >docker run -d=false <image>

**docker logs** — Use this command to display the logs of a container, you must specify a container and can use flags, such as --follow to follow the output in the logs of using the program. docker logs --follow my_container


**docker volume ls** — This lists the volumes, which are the preferred mechanism for persisting data generated by and used by Docker containers.


**docker rm** — Removes one or more containers. docker rm my_container


**docker rmi** — Removes one or more images. docker rmi my_image


**docker stop** — Stops one or more containers. docker stop my_container stops one container, while docker stop $(docker ps -a -q) stops all running containers. A more direct way is to use docker kill my_container, which does not attempt to shut down the process gracefully first.
Use them together, for example to clean up all your docker images and containers:

kill all running containers with docker **kill $(docker ps -q)**

delete all stopped containers with **docker rm $(docker ps -a -q)**

delete all images with **docker rmi $(docker images -q)**

remove all exited containers with **docker rm $(docker ps -a -f status=exited -q)**


### Browse docker images

from [https://hub.docker.com](https://hub.docker.com)

then use docker pull

>docker pull gluster/gluster-centos

>docker pull docker.io/heketi/heketi:latest
