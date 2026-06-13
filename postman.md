# Podman working with registries

## Quay


# Step 1: Login to Quay

The first step when using Quay Container Registry is to login via the docker login command.

Enter your Quay Container Registry username and your password when prompted.


```bash
podman login quay.io
```


# Step 2: Create a new container

The first step to creating an image is to create a container and fill it with some data.

First we'll create a container with a single new file based off of the busybox base image:

```bash
podman run busybox echo "fun" > newfile
```


The container will immediately terminate (because its one command is echo), so we'll use podman ps -l to list it:

```bash
podman ps -l
CONTAINER ID        IMAGE               COMMAND             CREATED
07f2065197ef          busybox:latest        echo fun            31 seconds ago
```




