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

