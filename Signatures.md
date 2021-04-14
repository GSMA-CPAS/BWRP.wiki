## Document Signature

* Digital signature of a specific document, e.g. roaming contract
* User-specific
    * Signature is performed using the key-pair of an employee
    * Key is part of a certificate issued by the respective organization
    * Certificate can be linkable to employee by employer (e.g. through a pseudonym)
    * Signature can be legally binding
* Signature is issued by an external system to prevent leaking private keys and enable signing using organization-specific key management systems
* Signatures include body and header ([Document Structure](https://github.com/GSMA-CPAS/BWRP/wiki/Document-Structure))
    * Including the header ensures agreement on header content, e.g. min. signatures
    * Header must be available for signing
* [Click here](User-certificates) for a detailed description of the user certificate format and revocation mechanism
* Three signature algorithms are supported and not configurable for the time being. The respective string must be passed within the signature object:
  * "sha256WithRsaEncryption"
  * "dsaWithSha256"
  * "ecdsaWithSha256"

## Document Hash
* Hash is stored on the ledger to facilitate document validation
    * Both partner organizations can validate stored document against the hash on the ledger
    * Both partner organizations can ensure they stored the same document
* Hash can be generated w/o key management system
* Preimage should be aligned with the input of the signature, either:
    * Header & body
    * Body only
* Serialization must be aligned among all software components, e.g.
    * Order of JSON fields
    * Tabs

## Transaction Signature
* Data is written to the ledger through blockchain-transactions
* Each transaction must be signed by the sender
* In the BWRP project, the transaction sender is equivalent to the respective organization, not a person
* Transactions are signed using an organization-specific key
* Every transaction can be traced back to the sending organization
