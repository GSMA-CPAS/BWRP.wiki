User certificates are used for signing documents.
They are issued by the user's respective organization and hold an attribute that attests the user's authority to sign a document.

Hyplerledger Fabric supports attribute-based access control through x509 certificate extensions.
Attributes are represented in JSON format under the OID ` 1.2.3.4.5.6.7.8.1`.
We use attribute-based access control to limit the signing functionality to authorized users.
Every signing user's x509 certificate must hold the following attribute: `'{"attrs":{"CanSignDocument":"yes"}}'`

The certificate hierarchy is derived from the ledger:
* Root certificate of each organization is stored on the ledger
* Signatures must include user certificate and certificate chain to root certificate
* Each certificate in chain must contain CA attribute

### Certificate revocation
* Certificates are revoked via on-chain Certificate Revocation Lists (CRL)
* Certificate is checked against a list of revoked certificates when verifying a signature
* Lists must be updated regularly
