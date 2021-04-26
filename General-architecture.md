BWRP project heavily leverages the Hyperledger Fabric blockchain solution, which uses Docker and Kubernetes to orchestrate application and system level components. The BWRP networks consists of a CORE Network which includes the Orderer and the administrative organisation of the network. There can be multiple other organisations, which connect to the core network and between each other.

The following figure depicts the preliminary architecture:
[[images/WRP_HLF_Architecture_-_Peer_setup.png]]

## Multiple organisation reasoning

Every organisation entity consist of the following components: peer, frontend, database, certificate authority (CA). The components are packaged as docker components and groups as Pods in Kubernetes and can be installed on the premises of each client organisation which joins the BWRP network. There are several reasons for choosing this approach:

* Each participant in BWRP network can have control over its data (contracts) as well as administrative rights to the technical components. Sensitive data can therefore be stored on premise or on private cloud or even dedicated hardware, managed by the organisation.
* Using the distributed blockchain architecture, a copy of the ledger is located on multiple organisations at the same time. Transactions flow is implemented by the orderer in the core network, where the consensus algorithm is implemented. This allows for much higher security, as there is no single point of failure and each organisation participates in the networks at the same level as all other organisations.
* Private certificate authority (CA), allows each organisation or issue cryptographic materials used to connect to the network, sign contracts and manage transactions. This allows for higher security and flexibility compared to a single centralized CA.

## Organisation architecture

Components of each organisation include:
* peer
* webapp
* blockchain adapter
* common adapter
* database
* CA

Components of the core network include:
* all organisation components
* Ordering service

## Metadata 

BWRP uses a single blockchain channel, which contains all transactions by all organisations. This means that all transactions are visible by all participants in the channel. However, no contractual data is stored on the ledger. It contains metadata for each transaction that has been executed, e.g. signing a contract by other party and agreeing to its terms. The hash can be computed by the raw contract data and therefore can be used as proof in case of dispute that the actual parameters in the contract have been agreed by both parties. A copy of the ledger is distributed in all organisations, but the actual sensitive data is located only at each of the organisations respective databases and is not visible to other parties in the network.

## Data exchange and storage

Private data is shared by querying chaincode on the partner organization's peer. As only a query is executed, neither a transaction is stored on the ledger, nor is information leaked to other organizations or orderers. After retrieving a document, it is stored in a local transient storage. The chaincode uses HLF's couch DB to store the retrieved document. For complex queries, the document may be replicated to another database at a later stage.

Click [here](https://github.com/GSMA-CPAS/BWRP/wiki/Off-chain-document-exchange) for a detailed description of the data sharing process.