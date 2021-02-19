Documents containing confidential information should be shared off-chain between partner organsiations.
The business relationship between partner organisations should not be revealed to other participants of the blockchain network.
As Hyperledger Fabric's (HLF) private data collections reveal such relationships through endorsements or collection definitions, another solution is required.

During the conceptualization phase, mainly two approaches were discussed: Using an external data sharing service or utilizing HLF by querying chaincode on another organization's peer. The approaches are explained on [this page](Off-chain-document-exchange-comparison.md). As the HLF-based solution is benefitial from a maintanance standpoint, we proceed with this approach.

Instead of initiating a transaction that is logged on the ledger, documents are sent by initiating a chaincode query on the receiving party's HLF peer that retrieves and stores the document.
Query functions are not distributed among other peers in the network.
As a result, the document transfer remains private between the involved parties.
The chaincode function that retrieves and stores documents is to be kept simple.
The chaincode function is used for storing documents locally as well as for sharing it with partner organizations.
The blockchain adapter is notified about new documents and subscribes to any related updates written to the ledger such as document hash and signatures.

The process of storing and sharing documents is exemplified in the following sequence diagram:

[[images/StoreDocumentSequence.png]]

## 1. CreateReferenceID() - Chaincode

*local query* -> no ledger transaction, cannot be observed by other participants!

**Returns**: Random 32byte number

Random generetor must return number safe to be used as secret key

## 2. StorePrivateDocument() - Chaincode

*local query* -> no ledger transaction, cannot be observed by other participants!

**Parameters**: referenceID, payload

Computes:

```
payloadHash := hash(payload)
storedHash := OffchainDatabaseStore(referenceId, paypload)
assert(storedHash == payloadHash)
```

**Returns**: payloadHash

Stores private document in local database. No private information is leaked to third parties

## 3. CreateReferencePayloadLink() - Chaincode

*local query* -> no ledger transaction, cannot be observed by other participants!

Parameters: referenceId, payloadHash

Computes:

```
referenceKey := hash(referenceId)
rerferenceValue := hash(referenceId <concat> payloadHash)
```

**Returns**: referenceKey, referenceValue

## 4. PublishReferencePayloadLink() - Chaincode

*public transaction* -> writes to ledger, observable by all participants

**Parameters**: referenceKey, referenceValue

Stores reference value at reference key (embedded in composite key)

composite key: ``"owner~type~key~txid"``
with type = {'SIGNATURE', 'PAYLOADLINK'}