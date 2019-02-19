# 1. OS and software pre-requisites 

## 1.1. OS
Make sure your OS fulfills the following requisites:

* Linux (Ubuntu >=Trusty/14.04, 64-bit)
* Mac (OS X El Capitán >=10.11)
* Windows 7/8/10

## 1.2. Bash/Docker

### Linux and Mac
The Bash shell is available on Linux and Mac OS. Read the documentation at Docker website to install [Docker for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/) or [Docker for Mac](https://docs.docker.com/docker-for-mac/install/).

### Windows
Use [VirtualBox](https://www.virtualbox.org/) or [VMWare player](https://www.vmware.com/es/products/workstation-player.html) to import this virtual machine with Ubuntu 18.04 and Docker pre-installed. Follow the instructions provided [here](https://public-docs.crg.es/rguigo/Data/dgarrido/instructionsUbuntuVMwithDocker.pdf).

# 2. Docker tutorial

## 2.1. Docker basics

### Run a container from a build image

**Example:** The following command runs the *ubuntu* container from the ubuntu image, attaches interactively to your local command-line session, and runs **ls**.

```bash
docker run -i -t ubuntu ls
```

**Considerations**:

1. If you do not have the ubuntu image locally, Docker pulls it from your configured registry (as if you had run docker pull manually).

2. Docker creates a new container (as if you had run docker create manually).

3. Docker allocates a read-write filesystem to the container, as its final layer. This allows a running container to create or modify files and directories in its local filesystem.

4. Docker creates a network interface to connect the container to the default network, since you did not specify any networking options. This includes assigning an IP address to the container. By default, containers can connect to external networks using the host machine’s network connection.

5. Docker starts the container and executes ls. Because the container is running interactively (-i) and attached to your terminal (-t), you can provide input using your keyboard while the output is printed to your terminal. Within the container, you have root permissions.

6. When you type exit, the container stops but is not removed. You can start it again or remove it.

### Download an image (examples)

```bash
docker pull ubuntu
docker pull debian
docker pull debian:stretch
docker pull centos:7
docker pull rocker/r-ver:3.5.1
docker pull continuumio/miniconda:4.5.4
````

### Run a container interactively

```bash
docker run -ti --name mycontainer ubuntu /bin/bash
````

### Run container in background and print container ID (detach

```bash
docker run -d --name mycontainer2 ubuntu tail -f /dev/null
````

### Execute on a running container

Run the container (in detached mode and in the terminal):

```bash
docker run -t -d --name mycontainer ubuntu /bin/bash
````

Confirm that the container is running:

```bash
docker ps
````

Execute on a running container:

```bash
docker exec mycontainer echo "Hello"
````

Execute on a running container interactively:

```bash
docker exec -ti mycontainer /bin/bash
````

### Other Docker commands

**Containers actions**

* List runninng containers

```bash
docker ps
```

* List all containers (even stopped ones)

```bash
docker ps -a
```

* Log and info of container

```bash
docker log mycontainer
docker inspect mycontainer
````

* Status actions on containers

```bash
docker stop mycontainer
docker start mycontainer
docker restart mycontainer
```

* Remove container

It is not possible to remove a container if you had not stop it before.

```bash
docker rm mycontainer
```

**Image actions**

* Remove image

```bash
docker rmi myimage
```

* List all images

```bash
docker images
````

* Inspect image

```bash
docker inspect image
```

## 2.2. Build your own Docker image 

### 2.2.1. BLAST example

**Alignment of sequences**

Let's download sequences in a directory (e. g., /db/test), which has to be previously created in your local.

```bash
mkdir db/test
cd /db/test
curl https://www.uniprot.org/uniprot/O75976.fasta -o O75976.fasta
curl https://www.uniprot.org/uniprot/Q90240.fasta -o Q90240.fasta
```

**1. Write a Dockerfile (Instructions)**

This *recipe* file (**Dockerfile**) contains a set of instructions, where every instruction generates an image layer:

* FROM: use a base image (notice tag)
* ADD, COPY: add files to image filesystem
* RUN: execute command in image
* ENV, ARG: Run and build environment variables
* CMD, ENTRYPOINT: Command to execute when generated container starts
* USER: User to run a following process (fallback: root)
* WORKDIR: Location where following processes will be executed
* VOLUME: Definition of mounting point (with host)
* EXPOSE: Ports to be accessible from the container

**1.1. Dockerfile.simple**

```
FROM debian

# File Author / Maintainer
MAINTAINER Aida Ripoll Cladellas <aida.ripoll@crg.eu> 

RUN apt-get update

RUN apt-get install -y ncbi-blast+;

# Clean cache
RUN apt-get clean
RUN set -x; rm -rf /var/lib/apt/lists/*
```

**1.2. Dockerfile.volume.stretch**

Consider **docker service mappings**: Ports and volumes (directories/files) -host:container-. We need to have /blastdb VOLUME defined in the Dockerfile recipe (Dockerfile.volume.stretch)

```
FROM debian:stretch

# File Author / Maintainer
MAINTAINER Aida Ripoll Cladellas <aida.ripoll@crg.eu> 

RUN apt-get update

RUN apt-get install -y ncbi-blast+;

# Default location of BLAST databases
VOLUME /blastdb
ENV BLASTDB /blastdb

# Clean cache
RUN apt-get clean
RUN set -x; rm -rf /var/lib/apt/lists/*
```

**2. Build docker image**

* Using **Dockerfile.simple**, and tagged as blast-debian:

```bash
docker build -t blast-debian -f Dockerfile.simple .
```
* Using **Dockerfile.volume.stretch**, and tagged as blast-debian:stretch:

```bash
docker build -t blast-debian:stretch -f Dockerfile.volume.stretch .
```

*Important*: If you see ‘no permission’ error, try to prefix above command with ‘sudo’ as shown in above snapshot.

**3. Check your latest build** 

```bash
docker images
```

**4. Run your images**

* Using **Dockerfile.simple**, and tagged as blast-debian:

```bash
docker run debian:stretch blastp -query /blastdb/O75976.fasta -subject /blastdb/Q90240.fasta

docker run debian:stretch blastp -query /blastdb/O75976.fasta -subject /blastdb/Q90240.fasta > out.blast

docker run debian:stretch blastp -query /blastdb/O75976.fasta -subject /blastdb/Q90240.fasta -out /blastdb/output.blast
```

* Using **Dockerfile.volume.stretch**, and tagged as blast-debian:stretch:

```bash
docker run -v /db/test:/blastdb debian:stretch blastp -query /blastdb/O75976.fasta -subject /blastdb/Q90240.fasta

docker run -v /db/test:/blastdb debian:stretch blastp -query /blastdb/O75976.fasta -subject /blastdb/Q90240.fasta > out.blast

docker run -v /db/test:/blastdb debian:stretch blastp -query /blastdb/O75976.fasta -subject /blastdb/Q90240.fasta -out /blastdb/output.blast
```

### 2.2.2. RStudio server example




