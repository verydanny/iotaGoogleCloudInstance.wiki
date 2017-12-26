We have to do a bit of maintenance on the server and upgrade all the things we need to get up and running.

1. Lets upgrade as needed:
```bash
sudo apt update -qqy --fix-missing && sudo apt-get upgrade -y && sudo apt-get clean -y && sudo apt-get autoremove -y --purge
```  
2. We're going to install the Oracle version of Java 8, make sure you accept the license agreement.
```bash
sudo apt install software-properties-common -y && sudo add-apt-repository ppa:webupd8team/java -y && sudo apt update && sudo apt install oracle-java8-installer curl wget jq git -y && sudo apt install oracle-java8-set-default -y
```
3. Lets add 2 users, one for IOTA and one for nelson in the future. This is for security.
```bash
sudo useradd -s /usr/sbin/nologin -m iota
sudo useradd -s /usr/sbin/nologin -m nelson
```
4. Lets create directories where everything will live.
```bash
sudo -u iota mkdir -p /home/iota/node /home/iota/node/ixi /home/iota/node/mainnetdb
```
5. Lets download the latest IRI and put it in the node directory.
```bash
sudo -u iota wget -O /home/iota/node/iri-1.4.1.4.jar https://github.com/iotaledger/iri/releases/download/v1.4.1.4/iri-1.4.1.4.jar
```
6. We want to create a service for IRI, just in case you reboot or if you want to start it then stop it.
```bash
sudo nano /lib/systemd/system/iota.service
```
***IMPORTANT:*** Then paste, but remember to remove `{{ SUBSTITUTE }}` and substitute with your server's ram. Here's a simple chart:
- 4gb: `-Xmx3g`
- 6gb: `-Xmx4500m` or `-Xmx4g`
- 8gb: `-Xmx6144m` or `-Xmx6g`
- 10gb: `-Xmx8192m` or `-Xmx8g`
- 12gb: `-Xmx10240m` or `-Xmx10g`
- 16gb: `-Xmx14336m` or `-Xmx14g`  

So the line will read:   
```bash
ExecStart=/usr/bin/java -Xmx6144m -Djava.net.preferIPv4Stack=true -jar iri-1.4.1.4.jar -c iota.ini` for an 8gb server.
```

Paste this:  

```bash
[Unit]
Description=IOTA (IRI) full node
After=network.target

[Service]
WorkingDirectory=/home/iota/node
User=iota
PrivateDevices=yes
ProtectSystem=full
Type=simple
ExecReload=/bin/kill -HUP $MAINPID
KillMode=mixed
KillSignal=SIGTERM
TimeoutStopSec=60
ExecStart=/usr/bin/java {{ SUBSTITUTE }} -Djava.net.preferIPv4Stack=true -jar iri-1.4.1.4.jar -c iota.ini
SyslogIdentifier=IRI
Restart=on-failure
RestartSec=30

[Install]
WantedBy=multi-user.target
Alias=iota.service
```

7. Save with `Ctrl + X`, then `Y`, then `Enter`
8. To enable the service type:
```bash
sudo systemctl daemon-reload && sudo systemctl enable iota.service
```
You can now start/stop/restart the service with: `sudo service iota start|stop|restart|status`

9. Now we have to configure IRI. Type this into the terminal:
```bash
cat << "EOF" | sudo -u iota tee /home/iota/node/iota.ini
```
Then paste the following, remember to add a few RELIABLE neighbors. Reliable neighbors have NEW incoming transactions. You can ask for neighbors on the iotatangle.slack. People are having luck with TCP vs. UDP. I have no idea because syncing is out of whack. Press enter once you pasted and entered neighbors.
```bash
[IRI]
PORT = 14265
UDP_RECEIVER_PORT = 14600
TCP_RECEIVER_PORT = 15600
API_HOST = 0.0.0.0
IXI_DIR = ixi
HEADLESS = true
DEBUG = false
TESTNET = false
DB_PATH = mainnetdb
RESCAN_DB = false
REMOTE_LIMIT_API="removeNeighbors, addNeighbors, interruptAttachingToTangle, attachToTangle, getNeighbors"
NEIGHBORS = {{ NEIGHBORS GO HERE }}
EOF
```

10. Now we have to add a Database so IRI has a starting point for syncing. First we made (previously) the directory for the db, then we download the database inside. Lets navigate to the iota directory.
```bash
cd /home/iota/node/
```
Then download and copy the database into the directory, then delete the download (it's big, like 8gb). ***This will take some time.***
```bash
sudo curl -O http://db.iota.partners/IOTA.partners-mainnetdb.tar.gz && sudo tar xzfv ./IOTA.partners-mainnetdb.tar.gz -C ./mainnetdb && sudo rm ./IOTA.partners-mainnetdb.tar.gz && sudo service iota start
```

11. We are ready to start the IRI node for the first time.
```bash
sudo service iota start
```

12. Lets enable auto-updating of the IRI if there's a new version. This will check for a new version every 15 minutes.
```bash
echo '*/15 * * * * root bash -c "bash <(curl -s https://gist.githubusercontent.com/zoran/48482038deda9ce5898c00f78d42f801/raw)"' | sudo tee /etc/cron.d/iri_updater > /dev/null
```