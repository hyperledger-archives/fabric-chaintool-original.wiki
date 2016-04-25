Welcome to the chaintool wiki!

## Example02 cheatsheet

### Build
```
cd /local-dev/git/chaintool/testdata/example02
chaintool build
```

### Run in dev-mode

```
CORE_CHAINCODE_ID_NAME=mycc CORE_PEER_ADDRESS=0.0.0.0:30303 dlv exec ./build/bin/org.hyperledger.chaincode.example02-0.1-SNAPSHOT
```

### Deploy

```
./peer chaincode deploy -n mycc -c '{"Function":"init", "Args": ["{\"partyA\":{\"entity\":\"a\", \"value\":100}, \"partyB\":{\"entity\":\"b\", \"value\":100}}"]}'
```

### Query

```
./peer chaincode query -n mycc -c '{"Function":"org.hyperledger.chaincode.example02/query/1", "Args": ["{\"id\":\"a\"}"]}'
```
