### Table of Contents
- [Install Nelson](#install-nelson)
- [Enable Nelson service](#enable-nelson-service)
- [Upgrade Nelson](#upgrade-nelson)

## Install Nelson

1. Install nodejs 8+ and npm:
```bash
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
```

2. Navigate to your home directory and create a nelson directory
```bash
sudo -u nelson mkdir /home/nelson
```

3. Install nelson globally.
```bash
sudo npm install -g nelson.cli
```

4. Run this command and then paste in the config.
```bash
cat << "EOF" | sudo -u iota tee /home/nelson/config.ini
```
Config:
```
[nelson]
cycleInterval = 60
epochInterval = 300
apiPort = 18600
apiHostname = 127.0.0.1
port = 16600
IRIHostname = localhost
IRIPort = 14265
TCPPort = 15600
UDPPort = 14600
dataPath = data/neighbors.db
incomingMax = 7
outgoingMax = 5
isMaster = false
silent = false
gui = false
lazyLimit = 300
lazyTimesLimit = 3
getNeighbors = https://raw.githubusercontent.com/SemkoDev/nelson.cli/master/ENTRYNODES
EOF
```

5. If you haven't started your IRI service, start it now. Start nelson with:
```bash
sudo nelson --config /home/nelson/config.ini
```

6. Keep an eye on your neighbors with the getNeighbors API call. Paste it in and check every 2-4 minutes.
```bash
curl http://localhost:14265 -X POST -H 'Content-Type: application/json' -H 'X-IOTA-API-Version: 1.4' -d '{"command": "getNeighbors"}' | jq
```

7. If you're stuck with a neighbor that's not producing new transactions, like this one (example), or they're producing invalid transactions, remove them:
```json
{
  "address": "example.neighbor:15600",
  "numberOfAllTransactions": 6535,
  "numberOfRandomTransactionRequests": 0,
  "numberOfNewTransactions": 0,
  "numberOfInvalidTransactions": 0,
  "numberOfSentTransactions": 11299,
  "connectionType": "tcp"
}
```

Remove the naughty neighbor manually with this command:

```curl
curl -H 'X-IOTA-API-VERSION: 1.4' -d '{"command":"removeNeighbors", "uris":[
  "tcp://example.neighbor:15600"
]}' http://localhost:14265
```

Remember to have the connection type before their address.

8. If you get stuck on a number **HIGHER** than 243000 for longer than 30 minutes, run this command and start all over:
```bash
sudo service stop iota && sudo rm -r /home/iota/node/mainnet.log && sudo rm -r /home/iota/node/mainnetdb && sudo mkdir /home/iota/node/mainnetdb && cd /home/iota/node && sudo curl -O http://db.iota.partners/IOTA.partners-mainnetdb.tar.gz && sudo tar xzfv ./IOTA.partners-mainnetdb.tar.gz -C /home/iota/node/mainnetdb && sudo rm ./IOTA.partners-mainnetdb.tar.gz && sudo service iota start && sudo nelson --config /home/nelson/config.ini
```

9. It takes patience.

## Enable Nelson Service

***TIP:** Remember if nelson is running now and you want to enable it as a service to stop it with `ctrl+x`.  

1. If you want to have nelson as a service, and you followed the guide up till now, paste the following and press enter:  
```bash
cat << "EOF" | sudo tee /lib/systemd/system/nelson.service
[Unit]
Description=Nelson
After=network.target

[Service]
User=root
Type=simple
ProtectSystem=full
TimeoutStopSec=60
KillMode=mixed
ExecStart=/usr/bin/nelson --config /home/nelson/config.ini
SyslogIdentifier=NELSON
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
EOF
```

2. Then do:  
```
sudo systemctl daemon-reload && sudo systemctl enable nelson.service
```

3. You can now launch nelson as a service with:  
```
sudo service nelson start
```

## Upgrade Nelson

1. Nelson will require upgrading from time to time, I'm writing an automated script for that, but it's not too high on my priorities. For now you must `ctrl+x` out of nelson if it's not a service or `sudo service nelson stop` if it is a service.

2. Go to [nelson.cli NPM page](https://www.npmjs.com/package/nelson.cli) and see what the latest version is in the right sidebar.
```bash
sudo npm install -g nelson.cli@{{ NEW VERSION HERE }}
```

for example:
```bash
sudo npm install -g nelson.cli@0.3.0
```

3. Now you can restart nelson. Be sure to check back here periodically because I will update the nelson config.