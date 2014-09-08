## Prerequisites ##
1. Windows Azure account
2. Basic knowledge of create virtual machine on Azure
3. Basic knowledge of Linux

## Create a new Linux Virtual Machine ##

This guideline is using a small instance of Ubuntu Server 13.04 virtual machine.

![Create VM](http://i.imgur.com/QPQxXXM.png)

The DNS name in this part is important, please write it down as you are going to use it later.

### Edit Endpoints ###

By default, new virtual machine only setup an endpoint for SSH. You need to add two new entries for EventStore, TCP port `2113` and `1113`.

![Endpoints](http://i.imgur.com/FOUyip8.png)

### Attach a data drive ###
If you want to persist EventStore data, it is recommended to add a new data disk to the virtual machine. The following guideline should help you in this situation: [http://www.windowsazure.com/en-us/manage/windows/how-to-guides/attach-a-disk](http://www.windowsazure.com/en-us/manage/windows/how-to-guides/attach-a-disk)

After following the guideline, you should end up with a mount `/mnt/datadrive`

Grant yourself the permission and create two new directories here:

```bash
sudo chown azureuser:root /mnt/datadrive
mkdir -p /mnt/datadrive/eventStore/db
mkdir -p /mnt/datadrive/eventStore/logs
```

## Compile EventStore from Source ##

### Install required packages ###
After establishing a SSH connection, we need to install the following packages:

```bash
sudo apt-get install git subversion gcc
```

### Install EventStore binaries ###

1. Clone EventStore source
```bash
git clone https://github.com/EventStore/EventStore.git
```

2. Install patched mono to `/opt/mono`
```bash
cd EventStore
sudo ./src/Scripts/get-mono-3012p.sh
```

3. Add /opt/mono to PATH
```bash
sudo apt-get purge mono-runtime
echo 'export PATH=/opt/mono/bin:$PATH' | sudo tee -a mono.sh
```
   After this `mono -V` should give you:

   > Mono JIT compiler version (EventStore patched build: ThreadPool.c) 3.0.12

4. Download EventStore Binaries
```bash
cd ~
wget -P eventstore-2.0.1 http://download.geteventstore.com/binaries/eventstore-mono-2.0.1.tgz
cd eventstore-2.0.1
tar -xzvf eventstore-mono-2.0.1.tgz
```

5. Update EvenStore configuration.
    - first, find the IP address of this VM by using `ifconfig eth0`. (In this example, it is 10.78.232.17).
    - Find the recorded DNS name and modify the `config.json` in the eventStore installation directory. The `httpPrefixes` is important here.
```json
{
    "db": "/mnt/datadrive/eventStore/db",
    "logsDir": "/mnt/datadrive/eventStore/logs",
    "ip": "{Your IP Address here}",
    "httpPrefixes": ["http://{Your DNS here}:2113/"]
}
```

6. Update `PATH` to enable projection:
```bash
echo 'export LD_LIBRARY_PATH=/home/azureuser/eventstore-2.0.1/' | sudo tee -a eventStore.sh
```

### Start EventStore ###

```bash
mono-sgen EventStore.SingleNode.exe
```

Now visit `http://your_dns:2113/` and you should see the EvenStore admin interface. Have fun with chat sample (It has just been fixed!!).