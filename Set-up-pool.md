## Download Config files
```
wget -P $HOME/node https://hydra.iohk.io/build/6510764/download/1/mainnet-config.json
wget -P $HOME/node https://hydra.iohk.io/build/6510764/download/1/mainnet-byron-genesis.json
wget -P $HOME/node https://hydra.iohk.io/build/6510764/download/1/mainnet-shelley-genesis.json
wget -P $HOME/node https://hydra.iohk.io/build/6510764/download/1/mainnet-alonzo-genesis.json
```

## Modify TraceBlockFetchDecisions
```
sed -i 's/\"TraceBlockFetchDecisions\": false/\"TraceBlockFetchDecisions\": true/' $HOME/node/mainnet-config.json
```

## Create Start Script
```
cat > $HOME/node/start-cardano-node.sh << EOF
#!/bin/bash
HOSTADDR="0.0.0.0"
PORT="6000"
TOPOLOGY="\$HOME/node/mainnet-topology.json"
CONFIG="\$HOME/node/mainnet-config.json"
DBPATH="\$HOME/node/db"
SOCKETPATH="\$HOME/node/db/node.socket"
NODECERT="\$HOME/pool-keys/node.cert"
KESKEY="\$HOME/pool-keys/kes.skey"
VRFKEY="\$HOME/pool-keys/vrf.skey"

echo -e "TOPOLOGY: \$TOPOLOGY\n" \\
        "CONFIG: \$CONFIG\n" \\
        "DBPATH: \$DBPATH\n" \\
        "SOCKETPATH: \$SOCKETPATH\n" \\
        "NODECERT: \$NODECERT\n" \\
        "KESKEY: \$KESKEY\n" \\
        "VRFKEY: \$VRFKEY"
    
\$HOME/.local/bin/cardano-node run    --topology \$TOPOLOGY \\
                    --database-path \$DBPATH \\
                    --socket-path \$SOCKETPATH \\
                    --host-addr \$HOSTADDR \\
                    --port \$PORT \\
                    --config \$CONFIG \\
#                    --shelley-kes-key \$KESKEY \\
#                    --shelley-vrf-key \$VRFKEY \\
#                    --shelley-operational-certificate \$NODECERT    
EOF
```
Give Permission to execute
```
chmod +x $HOME/node/start-cardano-node.sh
```
# Create service
```
cat > $HOME/node/cardano-node.service << EOF
[Unit]
Description     = Cardano node service
Wants           = network-online.target
After           = network-online.target 
[Service]
User=cardano
Type=simple
WorkingDirectory=/home/cardano/.local/bin
ExecStart=/home/cardano/node/start-cardano-node.sh
SyslogIdentifier=cardano-node
LimitNOFILE=32768
Restart=on-failure
RestartSec=15s
[Install]
WantedBy=multi-user.target
EOF
```
```
sudo mv $HOME/node/cardano-node.service /etc/systemd/system
sudo systemctl daemon-reload
sudo systemctl enable cardano-node
sudo systemctl status cardano-node
```
# Update .bashrc
```
echo export CARDANO_NODE_SOCKET_PATH="$HOME/node/db/socket" >> $HOME/.bashrc
source $HOME/.bashrc
```

# Create Topology
```
cat > \$HOME/node/mainnet-topology.json << EOF 
{
  "Producers": [
    {
      "addr": "relays-new.cardano-mainnet.iohk.io",
      "port": 3001,
      "valency": 2
    }
,
    {
      "addr": "35.193.171.154",
      "port": 3000,
      "valency": 1
    }
,
    {
      "addr": "35.209.162.106",
      "port": 3001,
      "valency": 1
    }
  ]
}
EOF
```
