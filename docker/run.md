---
title: Running CTAT Docker
---
----

# Running CTAT Docker

## First steps - set up your Host environment.

We'll talk about two different environments during this tutorial - host and docker environment. When you run a container of any kind, you are placed into a whole new logical computer, with it's own operating system and notions about file systems. To make matters even more complicated, cloud computing is usually deployed as virtual machines, which themselves are abstracted computers running on some large mastermind hardware and software system. This allows a cloud company to dole out computing power as needed by 'spinning up' a VM with some dedicated slice of the computing power available to the physical machine underneath. When you run Docker, it doesn't necessarily get a dedicated amount of hardware, but it does its best to isolate itself from the VM's operating system and environment in order to give you consistent behavior no matter where the Docker container is running.

All that said - you will need to prepare your host to run Docker, and then once inside your docker environment, you will need to make final preparations before Galaxy is fully operational.

## Host setup of Docker and Git

Ideally, you would start your tinkering with a fresh VM. I tested these instructions using Ubuntu VMs on both Jetstream and Google Cloud. If you are using CentOS/Red Hat, you can use rpm or yum instead of apt-get, but you may need to tweak the package names a little.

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

``` bash
#Pull this github repo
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