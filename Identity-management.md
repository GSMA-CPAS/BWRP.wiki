# Identity management in Webapp

User's identities are used to sign contracts, which prove the users identity and that those users can be trusted and have the rights to sign the contract. Identities are represented by TLS certificates (public and private key pairs). 

The identities are generated and used by the Web UI for each user and a signature is created whenever a contract is signed. To do so, the Web UI uses a Hardware Security Module (HSM) to store the key and certifacte pairs and also to create users' signatures. This has several advantages:
- private keys are stored securely and encrypted in HSM
- cryptographic operations are delegated to HSM

## Identity management diagram

![image](https://user-images.githubusercontent.com/211480/174271766-230abee0-b48f-4b2c-8fc5-f57e3ed92f5e.png)

# Modules

## HSM

Reference - [SoftHSMv2 at Github](https://github.com/opendnssec/SoftHSMv2)

We use a SoftHSMv2 which is an open-source implementation of the PKCS11 protocol used to communicate with any HSMs. It is integrated as linux shared library along with several CMD utilities on the same Docker container where the web UI is running. 

Operations:
- generate private key and CSR
- retrie CSR (used to generate certificate by external CA)
- create signature

Docker setup:
```docker
RUN git clone https://github.com/opendnssec/SoftHSMv2
WORKDIR /tmp/SoftHSMv2/
RUN sh autogen.sh \
    && ./configure --disable-gost --disable-dependency-tracking \
    && make && make install
```

Initial configuration:
```sh
docker exec -ti webapp-dtag softhsm2-util --init-token --slot 0 --label "fabric" --pin 71811222 --so-pin 1234
```

## Wallet

A library used by the frontend to store users' identities. The users' keys and certificates are stored in HSM but references are stored as part of the users' identity in the wallet.

## CertAuthAdapter

A library in web UI using Wallet and HSM

Configuration in default.json
```json
    "CertAuthAdapter": {
      "classPath": "/adapters/ca/v1/CertAuthAdapter",
      "config": {
        "url": "",
        "caName": "",
        "adminEnrollmentId": "admin",
        "adminEnrollmentSecret": "",
        "userEnrollmentSecret": "",
        "userEnrollmentRole": "client",
        "userEnrollmentAffiliation": "",
        "userEnrollmentMax": -1,
        "tlsOptions": {
          "trustedRoots": [],
          "verify": false
        },
        "hsm": {
          "enabled": false,
          "lib": "/usr/local/lib/softhsm/libsofthsm2.so",
          "pin": "",
          "slot": 0,
          "usertype": 1,
          "readwrite": false
        }
      }
    },

```

## Certificate Authority

The creation of certificates is done by an external certificate authority. It is called by the web UI once the users' private key and CSR are generated and it retures the created certificate, which is stored back in the HSM. The CA exposes 2 endpoints used for identity management - **enroll** and **register**.

