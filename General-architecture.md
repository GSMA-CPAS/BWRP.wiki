BWRP project heavily leverages the Hyperledger Fabric blockchain solution, which uses Docker and Kubernetes to orchestrate application and system level components. The BWRP networks consists of a CORE Network which includes the Orderer and the administrative organisation of the network. There can be multiple other organisations, which connect to the core network and between each other.

The following figure depicts the preliminary architecture:
[[images/WRP_HLF_Architecture_-_Peer_setup.png]]

## Multiple organisation reasoning

Every organisation entity consist of the following components: peer, frontend, database, certificate authority (CA). The components are packaged as docker components and groups as Pods in Kubernetes and can be installed on the premises of each client organisation which joins the BWRP network. There are several reasons for choosing this approach:

* Each participant in BWRP network can have control over its data (contracts) as well as administrative rights to the technical components. Sensitive data can therefore be stored on premise or on private cloud or even dedicated hardware, managed by the organisation.
* Using the distributed blockchain architecture, a copy of the ledger is located on multiple organisations at the same time. Transactions flow is implemented by the orderer in the core network, where the consensus algorithm is implemented. This allows for much higher security, as there is no single point of failure and each organisation participates in the networks at the same level as all other organisations.
* Private certificate authority (CA), allows each organisation or issue cryptographic materials used to connect to the network, sign contracts and manage transactions. This allows for higher security and flexibility compared to a single centralized CA.

## Layered architecture

Each organization hosts its own software stack. A layered architecture is provided that enables permits plugging in any organization-specific software. In the following, the default stack is presented and explained in detail. Note that only the chaincode is agreed between organizations and used for data exchange and agreements. While the presented versions utilizes a single shared chaincode, future implementations may include multiple chaincodes or blockchains.

### UI - Web app (Layer 1)
The UI layer presents a usable interface to domain experts that facilitates creating, sharing and signing contracts. Due to its modular structure, it is extensible and configurable to meet each organisations needs. Furthermore, it can be substituted with an organisation-specific implementation or legacy system.

### Dependencies - Web app (Layer 2)
The web application utilizes connected systems for storing data in a dedicated data base or, optionally, user authentication and authorization through SSO. These connected systems are subsumed under Layer 2 - dependencies.

### Common adapter (Layer 2.5)
The common adapter performs preprocessing of data and is directly connected to Layer 1 and 3. It handles created and received contracts as well as validation. In the future, it may be connected to multiple blockchain adapters, depending on the given use-case.

### Blockchain adapter (Layer 3)
The BWRP architecture is agnostic to the utilized blockchain implementation. To provide a common interface to Layer 2.5, the blockchain adapter translates all requests into blockchain transactions applicable to the given blockchain implementation.

### Blockchain - Chaincode (Layer 4)
Layer 4 connects all participants via a distributed ledger. It provides functions to store data such as contract signatures on the ledger, share data confidentially and verify signatures. The layer describes the blockchain setup as well as the shared chaincode. 

### Additional components
Each organization must also run a Certificate Authority (CA) service to sign and verify transactions.

Furthermore, an ordering service has to be executed by one, more or all organizations.

## Metadata 

BWRP uses a single blockchain channel, which contains all transactions by all organisations. This means that all transactions are visible by all participants in the channel. However, no contractual data is stored on the ledger. It contains metadata for each transaction that has been executed, e.g. signing a contract by other party and agreeing to its terms. The hash can be computed by the raw contract data and therefore can be used as proof in case of dispute that the actual parameters in the contract have been agreed by both parties. A copy of the ledger is distributed in all organisations, but the actual sensitive data is located only at each of the organisations respective databases and is not visible to other parties in the network.

## Data exchange and storage

Private data is shared by querying chaincode on the partner organization's peer. As only a query is executed, neither a transaction is stored on the ledger, nor is information leaked to other organizations or orderers. After retrieving a document, it is stored in a local transient storage. The chaincode uses HLF's couch DB to store the retrieved document. For complex queries, the document may be replicated to another database at a later stage.

Click [here](https://github.com/GSMA-CPAS/BWRP/wiki/Off-chain-document-exchange) for a detailed description of the data sharing process.

## Test Network Administration and Governance

For technical and operational reasons one organisation on the network is operating as the main/admin organisation of the network.
This admin organisation (GSMA) currently has the full control and permissions to:

* update the channel configuration
* adding organisations to the channel
* control and provide access to central CA service for issuing intermediate certs for starting organisation CA service
* approve chaincode commits on the channel

A majority of organisations is needed to endorse all other transactions on the ledger. When it comes to production use, these policies can be changed depending on the requirements that the participating members define.