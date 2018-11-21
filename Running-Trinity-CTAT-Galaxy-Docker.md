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

When using Dockerhub, all you really need to know is the name of the repository and the location of the resources on the Host (see the section below on[Setting up resources](#setting-up-resources) for details).
```bash
sudo docker run -i -t -p 80:80 -v /path/to/resource/libs/on/Host:/export/resources cganote/testing_ctat_docker:test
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

From the Host, you will want to create a folder to place all of your resource files in, so that you can easily export them into the Docker container when you run it. You can get the resource libs downloaded using wget or curl from the command line. If you have a GUI client for pulling data from web URLs, you could use that too, but I haven't tested it. The resource libs are located on the [Broad's FTP page here](https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/).

You may download the plug-n-play for the most complete version of the resources, or the source if you wish for a smaller download but more manual work indexing the reference genomes. For instructions on building from source, see [the Fusion-Filter page](https://github.com/FusionFilter/FusionFilter/wiki#installing-fusionfilter).

Note that you will still need to build the GMAP indices even if you downloaded the plug-n-play version. You may run the prep_genome_lib.pl script on the Host, if you wish, to do the final GMAP indexing. Alternatively, you can wrap up the final steps from inside the container, through the Galaxy interface using the Data Manager tools (see below).
<aside class="warning">
Make sure your versions of software are compatible. GMAP-Fusion requires GMAP >=2017.11.15; if you build with an older GMAP on the Host, the GMAP-Fusion inside the container may fail.
</aside>

Once you have downloaded the files successfully and built them (or will build them later inside Docker), you will need to make sure that the those resources will be accessible (and writable) from inside the Docker container. This can be accomplished in a few ways:

1. Make the folder world read-write-executable.
```bash
chmod -R a+rwx /path/to/resource/libs
```
2. Create a user with id galaxy and uid 1450. This user MUST have this name and id. Then, change ownership of the resources folder and contents to that user.
```bash
sudo chown -R galaxy /path/to/resource/libs
```
3. Run the preflight.sh script that is packaged with the Docker image - you will have to clone from github or pull from dockerhub first. This script pretty much does step #2 for you. You MUST set an environment variable before running this if you want it to chown files. Here is how to do this with bash:
```bash
export RESOURCE_LIB=/path/to/resource/libs
sudo bash preflight.sh
```

### Host and Docker, using scripts
If you wish to use scripts to automate the process as much as possible, you will need to acquire the preflight.sh script on the Host. You can either clone from github or pull from dockerhub. Start out by designating a folder on the Host side that will hold the reference data - you need at least ~70GB of space on the file system this folder is in. If you are using Google Cloud, a VM with sufficient space on disk is recommended. If you are running on Jetstream, make sure to attach a large enough volume to your instance and make sure it is appropriately mounted. Then, set an environment variable to point to the location of the designated folder. Here is how to do this with bash: 
```bash
export RESOURCE_LIB=/path/to/resource/libs
sudo bash preflight.sh
sudo docker run -i -t -p 80:80 -v /path/to/resource/libs:/export/resources cganote/testing_ctat_docker:test
```