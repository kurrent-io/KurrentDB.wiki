## Prerequisites ##
1. Windows Azure account
2. Basic knowledge of create virtual machine on Azure
3. Basic knowledge of Linux

## Create a new Linux Virtual Machine ##

This guideline is using a small instance of Ubuntu Server 14.04 LTS virtual machine.

![Create VM](http://i.imgur.com/p3hqfmg.png)

The DNS name in this part is important, please write it down as you are going to use it later.

### Edit Endpoints ###

By default, new virtual machine only setup an endpoint for SSH. You need to add two new entries for EventStore, TCP port `2113` and `1113`.

![Endpoints](http://i.imgur.com/FOUyip8.png)

### Add eventStore user and group ###
Use the following commands to add an user and a group called __eventStore__

```bash
sudo groupadd eventStore
sudo useradd -m -g eventStore -s /bin/bash eventStore
passwd evenStore
```

### Attach a data drive ###
If you want to persist EventStore data, it is recommended to add a new data disk to the virtual machine. The following guideline should help you in this situation: [http://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-how-to-attach-disk/](http://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-how-to-attach-disk/)

After following the guideline, you should end up with a mount `/datadrive`

Grant yourself the permission and create two new directories here:

```bash
sudo mkdir -p /datadrive/eventStore/db
sudo mkdir -p /datadrive/eventStore/logs
sudo chown -R eventStore:eventStore /datadrive
```

## Install EventStore release binaries ##
### Install required packages ###
After establishing a SSH connection, we need to install the following packages:

```bash
sudo apt-get install gcc
```

### Install binaries ###
1. Download EventStore Binaries
```bash
su - eventStore
cd /datadrive
wget http://download.geteventstore.com/binaries/EventStore-OSS-Linux-v3.0.0.tar.gz
tar -xzvf EventStore-OSS-Linux-v3.0.0.tar.gz
rm EventStore-OSS-Linux-v3.0.0.tar.gz
cd EventStore-OSS-Linux-v3.0.0
```
2. Update EvenStore configuration.
    - first, find the IP address of this VM by using `ip addr show eth0 | grep inet`. (In this example, it is 100.79.136.24).
    - Fire up your favourite editor and create a __eventStore.config__ with following content:
```yaml
#Database and logs path
Db: /datadrive/eventStore/db
Log: /datadrive/eventStore/logs

# Bind external interface to external IP address
ExtIp: 100.79.136.24
HttpPrefixes: ["http://{your-dns-here}:2113"]

#Run all projections
RunProjections: All
```

### Start EventStore ###
Start a single node eventStore:
```bash
./run-node.sh --config eventStore.config
```

Now visit `http://your_dns:2113/` and you should see the EvenStore admin interface. Enjoy the new UI!