# Running CTAT Docker

## First steps - set up your Host environment.

We'll talk about two different environments during this tutorial - the Host and the Docker environment. 
If you are familiar with Docker and already have it running, skip ahead.

### VMs and Containers
When you run a container of any kind, you are placed into a whole new logical computer, with its own operating system and notions about file systems. To make matters even more complicated, cloud computing is usually deployed as virtual machines, which themselves are abstracted computers running on some large mastermind hardware and software system. This allows a cloud company to dole out computing power as needed by 'spinning up' a VM with some dedicated slice of the computing power available to the physical machine underneath. When you run Docker, it doesn't necessarily get a dedicated amount of hardware, but it does its best to isolate itself from the VMs operating system and environment in order to give you consistent behavior no matter where the Docker container is running.

All that said - you will need to prepare your host to run Docker, and then once inside your docker environment, you will need to make final preparations before Galaxy is fully operational.

### Host setup of Docker and Git

Ideally, you would start your tinkering with a fresh VM. I tested these instructions using Ubuntu 18 VMs on both Jetstream and Google Cloud. If you are using CentOS/Red Hat, you can use rpm or yum instead of apt-get, but you may need to tweak the package names a little.

See [Docker docs](https://docs.docker.com/install/linux/docker-ce/ubuntu/) for more details.

```bash
# Always start with an update. You wouldn't believe how many systems come broken right out of the box.
sudo apt-get update

# Show love for the poor emacs users
sudo apt-get install -y emacs

# Git git in case its not there
sudo apt-get install git

#Install Docker the right way
sudo apt-get remove docker docker-engine docker.io
sudo apt-get update
sudo apt-get install -y     apt-transport-https     ca-certificates     curl     software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
(lsb_release -cs) \
stable"

sudo apt-get update
sudo apt-get install -y docker-ce
sudo docker run hello-world
```

If all goes well, you should see something like "Hello World" followed by some text from docker.

## Getting Trinity CTAT Galaxy Docker
There are two options for getting ahold of the CTAT Galaxy code - building from source, or pulling from DockerHub.

### DockerHub

When using Dockerhub, all you really need to know is the name of the repository.
```bash
sudo docker run -i -t -p 80:80 -v /export:/export/resources cganote/testing_ctat_docker:test
```
If you so wish, you could first perform a docker pull of the repository name to download the code to a cache location on your local machine before you deploy it. This can be good if you want to make sure you have the latest version when you are deploying it; docker run will only fetch a copy if you don't already have one cached locally, by default.

### Source

``` bash
#Clone this github repo
git clone https://github.com/NCIP/docker-ctat-galaxy.git
cd docker-ctat-galaxy
```

Here you should see a collection of files for supporting Docker. The Dockerfile is the main document for building the Docker image from scratch.

Preflight.sh is there to help you set up your resource libraries. Let's do that now!

## Setting up resources

There are two, even three, ways to set up the resources library for running Trinity CTAT Galaxy.

1. Completely from the Host side, manual downloads
2. Mixture of Host and Docker, using scripts
3. Mixture of Host and Docker, using Galaxy GUI

### Manual Downloads

From the Host, you can get the resource libs downloaded using wget or curl from the command line. If you have a GUI client for pulling data from web URLs, you could use that too, but I haven't tested it. The resource libs are located on the {Broad's FTP page here}[https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/].
You may download the plug-n-play for the most complete version of the resources, or the source if you wish for a smaller download but more manual work indexing the reference genomes.

