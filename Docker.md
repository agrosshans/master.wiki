# Docker


### install of boot2docker
[https://hub.docker.com/r/boot2docker/boot2docker/](https://hub.docker.com/r/boot2docker/boot2docker/)


    Creating CA: /Users/grosshaa/.docker/machine/certs/ca.pem
    Creating client certificate: /Users/grosshaa/.docker/machine/certs/cert.pem
    Running pre-create checks...
    Creating machine...
    (default) Copying /Users/grosshaa/.docker/machine/cache/boot2docker.iso to /Users/grosshaa/.docker/machine/machines/default/boot2docker.iso...
    (default) Creating VirtualBox VM...
    (default) Creating SSH key...
    (default) Starting the VM...
    (default) Check network to re-create if needed...
    (default) Found a new host-only adapter: "vboxnet2"
    (default) Waiting for an IP...
    Waiting for machine to be running, this may take a few minutes...
    Detecting operating system of created instance...
    Waiting for SSH to be available...
    Detecting the provisioner...
    Provisioning with boot2docker...
    Copying certs to the local machine directory...
    Copying certs to the remote machine...
    Setting Docker configuration on the remote daemon...
    Checking connection to Docker...
    Docker is up and running!
    To see how to connect your Docker Client to the Docker Engine running on this virtual machine, run: /usr/local/bin/docker-machine env default
    
    
    
    
    
    
    
    
    
    
    
                            ##         .
                      ## ## ##        ==
                   ## ## ## ## ##    ===
               /"""""""""""""""""\___/ ===
          ~~~ {~~ ~~~~ ~~~ ~~~~ ~~~ ~ /  ===- ~~~
               \______ o           __/
                 \    \         __/
                  \____\_______/
    
    
    docker is configured to use the default machine with IP 192.168.99.100
    For help getting started, check out the docs at https://docs.docker.com
    
    


### Start Docker

    $ /usr/local/bin/docker-machine env default
    export DOCKER_TLS_VERIFY="1"
    export DOCKER_HOST="tcp://192.168.99.100:2376"
    export DOCKER_CERT_PATH="/Users/grosshaa/.docker/machine/machines/default"
    export DOCKER_MACHINE_NAME="default"
    # Run this command to configure your shell: 
    # eval $(/usr/local/bin/docker-machine env default)

### setup env variable

    $ eval $(/usr/local/bin/docker-machine env default)


### Build an image from a Dockerfile

    $ cd /Users/grosshaa/Ansible/ansiblebook/ch13/dockerfiles/mezzanine
    $ docker build -t lorin/mezzanine .