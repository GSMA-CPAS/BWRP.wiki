# Identity management in Webapp

Each user in the application owns cryptographic keys and certificates used to sign contracts. In order to provide an extra level of security, the UI uses CertAuthManager component as an interface to HSM (Hardware Security Module) which role is to store cryptographic keys and execute cryptographic operations like creating signatures using the keys. Thus, the sensitive operations are abstracted to an external to the UI HSM module eliminating the need to store private keys, certificates in file system or plain configuration and also using other libraries to execute operations with those keys.

## HSM

Operation
- step1
- step2


![image](https://user-images.githubusercontent.com/211480/174271766-230abee0-b48f-4b2c-8fc5-f57e3ed92f5e.png)

SoftHSM library
- docker integration
- setup

Wallet
- 

CertAuthAdapter
- 



