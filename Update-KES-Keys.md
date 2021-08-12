# Block producer
## Set cardano home

```
NODE_HOME=/home/blockproducing/cardano-node
```
## Query slot number
```
slotNo=$(cardano-cli query tip --mainnet | jq -r '.slot')
```
## Get Slots per KESPeriod from genesis
```
slotsPerKESPeriod=$(cat $NODE_HOME/block-producing/mainnet-shelley-genesis.json | jq -r '.slotsPerKESPeriod')
```
## Calculate KES Period
```
kesPeriod=$((${slotNo} / ${slotsPerKESPeriod}))
startKesPeriod=${kesPeriod}
echo startKesPeriod: ${startKesPeriod}
```
## Generate KES Keys
```
cd /home/blockproducing/pool-keys

cardano-cli node key-gen-KES \
 --verification-key-file kes.vkey \
 --signing-key-file kes.skey
```
Copy kes.vkey to Air Gapped Node
***

# AIR GAPPED NODE
## Set Poolkeys directory
```
POOLKEYS=/home/amnesia/pool-keys
```
## Set proper rights
```
chmod u+rwx POOLKEYS
```
## Generate operational certificate (node cert)
```
cardano-cli node issue-op-cert \
--kes-verification-key-file $POOLKEYS/kes.vkey \
--cold-signing-key-file $POOLKEYS/cold.skey \
--operational-certificate-issue-counter $POOLKEYS/cold.counter \
--kes-period ### \
--out-file $POOLKEYS/data/node.cert

### Save cold.counter

```
## Set proper rights
```
chmod a-rwx POOLKEYS
```

