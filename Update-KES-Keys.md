# Block producer
## Set cardano home

```
NODE_HOME=/node
POOL_KEYS=${NODE_HOME}/pool-keys
CONFIGURATION=${NODE_HOME}/configuration
```
## Query slot number
```
slotNo=$(cardano-cli query tip --mainnet | jq -r '.slot')
```
## Get Slots per KESPeriod from genesis
```
slotsPerKESPeriod=$(cat ${CONFIGURATION}/shelley-genesis.json | jq -r '.slotsPerKESPeriod')
```
## Calculate KES Period
```
kesPeriod=$((${slotNo} / ${slotsPerKESPeriod}))
startKesPeriod=${kesPeriod}
echo startKesPeriod: ${startKesPeriod}
```
## Generate KES Keys
```
cd $POOL_KEYS

cardano-cli node key-gen-KES \
 --verification-key-file kes.vkey \
 --signing-key-file kes.skey
```
## Copy `kes.vkey` to Air Gapped Node

# AIR GAPPED NODE
## Set Poolkeys directory
```
POOLKEYS=/home/amnesia/pool-keys
```
## Copy cold keys to `POOLKEYS` directory

## Generate operational certificate (node cert)
```
cardano-cli node issue-op-cert \
--kes-verification-key-file $POOLKEYS/kes.vkey \
--cold-signing-key-file $POOLKEYS/cold.skey \
--operational-certificate-issue-counter $POOLKEYS/cold.counter \
--kes-period ### \
--out-file $POOLKEYS/data/node.cert
```
## Save new `cold.counter` to cold storage

## Verify Kes info in block producer node
```
cardano-cli query kes-period-info --mainnet  --op-cert-file ${POOL_KEYS}/node.cert
```

