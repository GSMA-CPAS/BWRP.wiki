## Option 1: External Document exchange

* Document details are exchanged by a dedicated, self-developed module
  * Needs to be maintained
  * Uses standardized software, e.g. nginx, OpenSSL
* Endpoints are stored on the ledger
* After a document was signed, only the signature or hash is stored on the ledger, but no privacy-sensitive details
* Document details are stored in a dedicated database, e.g. MySQL -> no HLF-specific functionality required
* Middleware is flexible in storing and processing data, sending notification etc.
* Requires additional public port and security audit of software dependencies, e.g. NodeJS

[[images/Document_Exchange_Option1.png]]

## Option 2: Query chaincode on remote Peer

* Document details are exchanged by querying a chaincode on another organization’s peer through a local client
    * No external solution needs to be maintained
    * Feature is not yet tested for exchanging potentially large, privacy sensitive data
* After a document was signed, only the signature or hash is stored on the ledger, but no privacy-sensitive details
* Organizations need to configure a local DB in chaincode
* No ledger interaction in the data exchange process (no tx, no endorsement, no orderer involved)
* No additional Port required
* More dependency on Hyperledger Fabric features (may change in the future)

[[images/Document_Exchange_Option2.png]]

## Direct Comparison

|                                                       | Store signature on ledger only                                                        | Query remote Peer                                                      |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Document detail storage location                      | Each organization maintains an independent DB                                         | Each organization maintains an independent DB                          |
| Document stored at both orgs are equal                | Yes                                                                                   | Yes                                                                    |
| Hash of Document stored on ledger                     | Potentially                                                                           | Potentially                                                            |
| Document exchange                                     | Off-chain process using proven software modules                                       | Query chaincode of target organization’s peer. Chaincode stores in DB. |
| Dependency on HLF-specific features                   | No                                                                                    | Yes                                                                    |
| **Operations considerations**                             ||
| Additional port required                                                              | Yes                                                                    | No |
| Security audit required for additional software stack | Yes                                                                                   | No                                                                     |
| Scalability                                           | High (may depend on operational limitations though, e.g. max. size for Rest-requests) | To be tested                                                           |
| **Privacy**                                               |
| Stored data on ledger                                                                 | Only signature shared on ledger, signer may be visible                 | Hash or signature<br> |
| Document exchange                                     | No visibility to third parties                                                        | No visibility to third parties                                         |
| Transaction creation                                  | Potential timing issue – Potential counter measure: Fake transactions                 | Potential timing issue – Potential counter measure: Fake transactions  |

Based on the advantages provided by using HLF for sharing documents, especially with regards to maintainability, the second solution was selected to proceed with.