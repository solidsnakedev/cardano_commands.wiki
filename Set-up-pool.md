## Create EnviromentFiles
```
cat > $HOME/node/cardano-node.service << EOF
HOSTADDR="0.0.0.0"
PORT="3000"
TOPOLOGY="home/cardano/node/mainnet-topology.json"
CONFIG="/home/cardano/node/mainnet-config.json"
DBPATH="home/cardano/node/db"
SOCKETPATH="home/cardano/node/db/node.socket"
NODECERT="/home/cardano/pool-keys/node.cert"
KESKEY="/home/cardano/pool-keys/kes.skey"
VRFKEY="/home/cardano/pool-keys/vrf.skey"
EOF
```