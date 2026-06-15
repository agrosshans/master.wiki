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
CONTAINER ID  IMAGE                             COMMAND     CREATED         STATUS                     PORTS       NAMES
8fa00f76b4d1  docker.io/library/busybox:latest  echo fun    28 minutes ago  Exited (0) 28 minutes ago              focused_moore
```

# Step 3: Create a new image

Once a container has terminated in Docker, the next step is to commit the container to an image, and then tag that image with a relevant name so it can be saved to a repository.

Podman lets us do this in one step with the commit command. To do so, we run the podman commit with the container ID from the previous step and tag it to be a repository under quay.io.

ie.

podman commit 8fa00f76b4d1 quay.io/<your_quay_username>/myimage:latest


```bash
podman commit 8fa00f76b4d1 quay.io/agrosshans/busybox
Getting image source signatures
Copying blob 7f74ca728556 skipped: already exists  
Copying blob 3ce5b6479fbd done   | 
Copying config 365e8c49f3 done   | 
Writing manifest to image destination
365e8c49f37aa118b356dc3f7561dd059b7b0d8c0bb5b3068c1de69b01527f03
```

# Step 4: Push the image to Quay

Now that we've tagged our image with a repository name, we can push the repository to Quay Container Registry :


```bash
podman push quay.io/agrosshans/busybox
Getting image source signatures
Copying blob 3ce5b6479fbd done   | 
Copying blob 7f74ca728556 done   | 
Copying config 365e8c49f3 done   | 
Writing manifest to image destination
```












