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

## Option 2: Storing document in partner organization's implicit collection

* Document details are exchanged by using HLF’s implicit collection feature
  * No external solution needs to be maintained
  * Feature is new (unforeseen issues may occur)
* Entire document incl. signature is stored in side-db
* Naïve solution: All business relationships are revealed
* Salt values prevent producing equal hashes on the ledger
* Using fake transactions:
  * An external service queues transactions
  * Service distributes sending valid and fake over a given timeframe
  * Additional benefit: hides business relationships when only few ORGs participate
  * Drawbacks:
    * A self-developed external service needs to be maintained -> complexity is increased
    * Achieving a distribution that does not allow to distinguish between real and fake transactions is difficult
    * The feature is HLF-specific

[[images/Document_Exchange_Option2.png]]


## Option 3: Query chaincode on remote Peer

* Document details are exchanged by querying a chaincode on another organization’s peer through a local client
    * No external solution needs to be maintained
    * Feature is not yet tested for exchanging potentially large, privacy sensitive data
* After a document was signed, only the signature or hash is stored on the ledger, but no privacy-sensitive details
* Organizations need to configure a local DB in chaincode
* No ledger interaction in the data exchange process (no tx, no endorsement, no orderer involved)
* No additional Port required
* The feature is HLF-specific

[[images/Document_Exchange_Option3.png]]

## Direct Comparison

|                                                       | Store signature on ledger only                                                        | Implicit Collection |Query remote Peer                                                      |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------- |--------------------- |--------------------------------------------------------------------- |
| Document detail storage location                      | Each organization maintains an independent DB                                         | Side-DB of each organization’s HLF instance | Each organization maintains an independent DB                          |
| Hash of Document stored on ledger                     | Potentially                                                                           | Yes | Potentially                                                            |
| Document exchange                                     | Off-chain process using proven software modules                                       | Managed by HLF | Query chaincode of target organization’s peer. Chaincode stores in DB. |
| Dependency on HLF-specific features                   | No                                                                                    | Yes | Yes                                                                    |
| **Operations considerations**                             |||
| Additional port required                                                              | Yes                                                                    | No | No |
| Security audit required for additional software stack | Yes                                                                                   | No | No                                                                     |
| Scalability                                           | High (may depend on operational limitations though, e.g. max. size for Rest-requests) | To be tested | To be tested                                                           |
| **Privacy**                                               |
| Stored data on ledger                                                                 | Potentially hash and signature                | Hash and potenitally signature | Hash and potenitally signature<br> |
| Document exchange                                     | No visibility to third parties                                                        | Endorser of implicit collection is visible; third parties may discover business relations – Potential counter measure: Fake transactions | No visibility to third parties                                         |
| Transaction creation                                  | Potential timing issue – Potential counter measure: Fake transactions                 | Potential timing issue – Potential counter measure: Fake transactions | Potential timing issue – Potential counter measure: Fake transactions  |

Based on the advantages provided by using HLF for sharing documents, especially with regards to maintainability, the third solution was selected to proceed with.
While option two requires more maintenance, option two reveals business realtions, which is to be avoided.