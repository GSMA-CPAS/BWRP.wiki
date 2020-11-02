Documents containing confidential information should be shared off-chain between partner organsiations.
The business relationship between partner organisations should not be revealed to other participants of the blockchain network.
As Hyperledger Fabric's (HLF) private data collections reveal such relationships through endorsements or collection definitions, another solution is approached.

Instead of initiating a transaction that is logged on the ledger, documents are sent by initiating a chaincode query on the receiving party's HLF peer that retrieves and stores the document.
Query functions are not distributed among other peers in the network.
As a result, the document transfer remains private between the involved parties.
The chaincode function that retrieves and stores documents is to be kept simple.
After verifying the document header, it is forwarded to the offchain DB adapter that stores the document in a local database for further processing.
The chaincode function is used for storing documents locally as well as for sharing it with partner organizations.
The blockchain adapter is notified about new documents and subscribes to any related updates written to the ledger such as document hash and signatures.

The process of storing and sharing documents is exemplified in the following sequence diagram:

[[images/StoreDocumentSequence.png]]