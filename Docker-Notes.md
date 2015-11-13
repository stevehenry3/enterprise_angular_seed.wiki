# Setting up Virtual Box

If you are using Mac OSX or a PC, you will need to install a virtual machine to run docker in, as the specific kernel commands required are not available.  We will use Virtual Box.

1. Download a [Virtual Box 64-bit](https://www.virtualbox.org/wiki/Downloads) edition and install.

1. Download [Ubuntu Server 14.04 LTS](http://www.ubuntu.com/server) or [CentOS DVD ISO](https://www.centos.org/download/) -- where CentOS is just a community version of Red Hat Enterprise Linux (RHEL).  Will use one of these as the base operating system that will host Docker. Note that only 64-bit versions of these OS's will support docker.

1. Open Virtual Box.

1. Click `New`.

1. Provide a `Name`, `Type`, and `Version`.

1. Use `VDI` hard disk file type, and a `dynamically allocated` physical hard disk.

1. Click `Create`.

1. Select the newly created VM, and click `Settings`.

1. Click `Network` -> `Adapter 2` -> check `Enable Network Adapter` -> set Attached to: `Host-only Adapter`.

1. Click `Storage` -> select `Empty` from within `Controller: IDE`. In the `attributes` section on the right, click the `DVD icon`, and select the OS ISO that you downloaded earlier (Ubuntu or CentOS).

1. Click `OK`.


# Building the Virtual Machine

Now that the virtual machine is configured, need to perform the OS install and setup.

1. In Virtual Box, select the VM you created and click `Start`.  This will launch the VM.

1. Go through all the OS installation steps.


# Installing Docker

Ensure you are in the shell for the running Virtual Machine.

```
# Upgrade to root user. This is often needed for Docker commands to function properly.
sudo su

# Verify we are using a recent enough kernel version. Require 3.10+.
uname -a

# Update packages
apt-get update

# Install Docker
# UBUNTU: Ubuntu has a legacy package called `docker`, so this needed to be called `docker.io`.
apt-get install -y docker.io
# CENTOS:
yum install -y docker
systemctl start docker.service

# Test that Docker installed and is running
service docker status
# Expect result `Docker start/running, process XXXX`

# Check Docker server version
docker -v

# Check Docker client & server versions
docker version

# Check what containers and storage system used
docker info
# NOTE: uses `aufs` for Ubuntu, and `devicemapper` for CentOS
```

# Updating Docker

Ubuntu:

```
# Update docker key
wget -qO- https://get.docker.com/gpg | apt-key add -
# Expect result `OK`

# Add docker repo to APT sources
echo deb http://get.docker.com/ubuntu docker main > /etc/apt/sources.list.d/docker.list

# Update APT sources
apt-get update

# Get latest docker (notice new package name)
apt-get install lxc-docker

# Check docker version
docker version
```

# Permissioning Docker

Docker binds to the socket `/var/run/docker.sock`.

```
# View the docker socket binding
ls -l /run | grep docker

# Notice `docker.sock`, with permissions `srw-rw----`, where `s` indicates it is a socket.
# Notice owned by `root`, but running under group `docker`, which we can add users to, allowing them to create and modify containers without giving them root access.

# Exit the root `su` user.
exit
```


```
# Check that `docker` group exists
cat /etc/group | grep docker

# Add a user to `docker` group. In this example, using user `steve`.
sudo gpasswd -a steve docker

# Group membership is cached on logon. So, need to logoff then login again.
logout

# Try to fire up a docker container.
# -it: make it active, and assign a TTY terminal
# ubuntu: use ubuntu container
# /bin/bash: startup bash process
docker run -it ubuntu /bin/bash

# Notice that the command prompt has changed:
# steve@ubuntu1404 -> root@f8b860893936 (the final GUID is the short form name of the container ID)

# Exit container
exit
```


# Configure Docker to listen on Network Port

```
# Verify docker is NOT already listening on TCP port, looking for docker under `PID/Program name`
# -t: TCP
# -l: listening
# -p: program
netstat -tlp

# Stop docker
sudo service docker stop

# Check IP address of base VM
# Look for the non-localhost IP
cat /etc/hosts
# or look for `eth0` -> `inet`
ip a

# Start docker on base VM IP address
# -H: set network address to listen on (port 2375 is standard for docker)
# -d: run as a daemon
# &: run in background
docker -H 10.0.2.15:2375 -d &

# Tell docker client to connect over TCP
export DOCKER_HOST="tcp://10.0.2.15:2375"

# To bind docker to BOTH the local unix socket AND the network TCP port:
docker -H unix:///var/run/docker.sock -H 10.0.2.15:2375 -d &
```


# CentOS Commands

Install VIM editor:

```
# CentOS uses `yum` as a package manager, whereas Ubuntu uses `apt-get`
yum install -y vim

# Create a new file
vim /tmp/testfile

# Press `i` to insert (ie. to type characters)
# Press `ESC` -> `:wq` -> [Enter] to exit
```


# Docker Commands

```
# List docker processes running
docker ps

# List all docker containers that exist
# NOTE: will use these `Container ID` names when running `docker start`
docker ps -a

# Show actual docker container file storage
ls -l /var/lib/docker/aufs/diff
# Within each of these containers, can see files that were created

# Start a docker container
docker start {container_id}

# Pull image from [Docker Hub](docker.hub.com)
# Pull latest (default) image for (ex.) fedora
docker pull {image_name}
# Pull all images
docker pull -a {image_name}

# Check local images available (already pulled to local)
docker images {image_name}

# Pulled images stored under /var/lib/docker/{storage_driver}
ls -l /var/lib/docker/aufs

# Run a docker image, and launch it into a container
docker run -it {image_name} {process_to_run}
docker run -it ubuntu /bin/bash

# Re-start an existing container
docker start {container_id}

# Connect to container already running
docker attach {container_id}

```


# How Docker Images Work

Docker `images` have 3 layers, each composed of a separate image:

- [sometimes, there is a `bootfs` layer that is only present during launch]
- Base Image (ex. rootfs, Ubuntu 14.04 OS)
- Layer 1 (ex. nginx app)
- Layer 2 (ex. updates, patches)

The 3 layers are combined into a single view of an image using `union mounts`.  Each layer is an image itself, and can have overlapping file system configs.  When union mount operates, it merges these 3 layers into 1, and any conflicts will have the highest layer take precedence.

All 3 layers are mounted as `read only`.  Only the next layer above will be `read/write` in the container.
Write operates on `copy on write` behaviour.  Since only the top layer is R/W, if the file exists in a lower layer, it must be copied to the top, then edited.


