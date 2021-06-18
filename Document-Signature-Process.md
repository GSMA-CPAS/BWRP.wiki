Document signautures are created by an organization-specific component using a user-specific key-pair.
The signature is shared on the ledger and visible to all participants.
By appending salt values, brute-force attacks are prevented.

The signaure process is depicted in the following diagram, please also note the respective descriptions:

[[images/SigningProcess.png]]

# 1. sign() - Key Management System

**Parameter**: signaturePayload := hash(MSP `<concat>` referenceId `<concat>` referenceValue)

`` <concat> := `:` ``

`referenceValue := hash(referenceId <concat> payloadHash)`

`referenceValue` refers to the reference payload link.

**Returns**: signature: {algrorithm, certificate, signature}

* algorithm: describes the signature algorithm to sign the payload as string, e.g. `ecdsaWithSHA256` or `sha256WithRSAEncryption`
* certificate: user-specific certificate holding the `CanSignDocument:yes` attribute and the public key for verifying the signature. Should be issued by a CA that is either the root CA stored in the chaincode or part of a certificate chain thereof.
* signature: issued signature for given payload using the user-specfic key pair

# 2. createStorageKey() - Chaincode

**Parameter**: mspid, referenceId

**Returns**: hash(msp ``<concat>`` referenceId)

# 3. VerifySignatures() - Chaincode

**Parameter**: mspid, referenceId

**Returns**: mapping txId => signature

Computes:

```
storageKey := createStorageKey(mspid, referenceId)
signatures := getSignatures(storageKey)
signaturePayload := hash(MSP <concat> referenceId <concat> ledger[hash(referenceId)])

forEach s in signatures:
     verifySignature(s.signatur, s.certs, signaturePayload)
return valid signatures
```