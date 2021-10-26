# Test Plan


This document details the testing that will be performed by the Mobileum team for the Blockchain Wholesale Roaming project. It defines the overall testing requirements and provides an integrated view of the project test activities. Its purpose is to document the following:

- The components of BWR which are to be tested.
- Test environment and assumptions.
- Issue reporting, tracking, and closing.

## Scope of Testing

Testing scope of the BWRP project includes the unit testing and integration testing of the following defined BWR modules as checked in to Github till January 7, 2021:

- BWRP-UI
- BWRP-chaincode
- BWRP-common-adapter
- BWRP-blockchain-adapter


### Out of scope

Currently, User Acceptance test or Regression test is not in the scope of the BWRP document.

## Analysis of Scope and Test Focus Areas

BWR will be tested based on the following components and features:

### Components Specific Testing

- Blockchain Adapter and common adapter
  - Testing the APIs of adapter from the postman, record responses, and verify if appropriate HTTP status codes are returned.
  - Response time must be recorded. Also, to check if the APIs follow OpenAPI specifications.
  - Validate all Dockerfiles to check if any component is bloating up the image which is not required.
  - Testing fault tolerance for nodejs code of the adapter.
  - Load testing (with large payload) of APIs of the adapter and produce results of nodejs profiling and node event loop latency.
  - Testing common adapter local db: Mongodb.
- Webapp
  - To verify if the user can create a contract, sign, and submit the same successfully.
  - Test the usage and settlement processes.
- Web-App-DB
  - Testing DB crash tolerance and verify if it is self-reconnecting.
- Certificate Authority
  - Review method to register, enroll, revoke users, and storage of their certificates.
- HLF Peer
  - Ensuring if data is persisted and container can auto recover after a crash.
- CouchDB-peer
  - DB Availability.
  - Crash tolerance and verify if it is self-reconnecting.
- CouchDB-off chain
- CLI
  - Testing chaincode with all functions triggered through peer invoke commands from CLI.
- Certificate Authority DB
- Nginx
  - Reviewing nginx config parameters and crosschecking if all the OWASP rules have adhered. Also, suggest additional helpful parameters which can be included.

### Chaincode Testing

- Testing the following functions from chaincode:

(GetOffchainDBConfig, GetCertificate, CreateDocumentID, CreateStorageKey, GetSignatures, IsValidSignature, GetStorageLocation, StoreDocumentHash, StorePrivateDocument, FetchPrivateDocument, FetchPrivateDocumentIDs)

- Check if proper logging is present at each step and verify if no actual transaction payload data is present in the logs.
- Verify if all the invoked transactions get endorsed before the execution timeout.
- Evaluate the test script _ **offchain\_test.go** _ written as parts of the mock stub interface of fabric.
- Ensure that all emitted events are having relevant data and are formatted consistently.
- Try identifying scenarios where invoking a transaction withcertain request malfunctions and the chaincode exists. Also, suggest error handling for those areas.
- Run SAST and SCA on chaincode and produce results.

### General Testing

- Following are the testing of the scripts for start-up, chaincode deployment, network configuration, and ensuring proper logging at all the required places:
  - setup.sh
  - All other scripts present in scripts folder at - [https://github.com/GSMA-CPAS/BWRP/tree/master/atomic\_setup/scripts](https://github.com/GSMA-CPAS/BWRP/tree/master/atomic_setup/scripts)
- Testing and validating configtx.yaml and docker-compose.yaml with optimal configuration as defined by Hyperledger fabric.
- Testing crash and fault tolerance for all the containers.
- Review the process in which the certificates are generated, managed, and renewed by the parties. Ensure that best practices are followed and suggest ways to eliminate certificate compromise.

## Test Strategy

### Test level responsibility

The following details the testing levels expected to be applied and the primary (P) and secondary (S) responsibility for performing this testing:

| **Test Level** | **BWRP Dev Teams** | **Mobileum Team** | **Business** |
| --- | --- | --- | --- |
| Unit Testing | P | S |
 |
| Integration Testing | S | P |
 |

## Test environment

BWR project and its components must be tested on two server system (per say App01 and App02). The Operator specific HLF nodes, GSMA, and orderer nodes are distributed as per the following format:

1. App01
  1. Orderer Node
  2. DTAG HLF Node
2. App02
  1. TMUS HLF Node
  2. GSMA HLF Node

![](RackMultipart20210114-4-3q1bn_html_662ab252bc2fb936.png)

## Testing Tools

The following tools and documents are used for testing:

| **Process** | **Tool** |
| --- | --- |
| Test case execution | Manual/ Swagger/ Postman |
| --- | --- |
| Test case management | Microsoft Excel |
| Defect management | Defects will be raised/ tracked on GitHub |

## Assumptions

- The official images of HLF components from Dockerhub will be used as per the code committed in GitHub.
- Testing will be done on single orderer node setup and will not include scenarios of failover in case of orderer selection.
- Certificates will be generated from Fabric CA.
- Dummy contract, usage data will be used to test various transaction flows and respective APIs&#39;
- All the databases used will have required indexes.

# Key Results

## This is a list of all the test cases performed on the different modules. 

* Chaincode - Tested directly through peer commands and below is spreadsheet with test cases and results - [Link](https://github.com/GSMA-CPAS/BWRP-chaincode/wiki/test/BWR_Chaincode_Testing.xlsx)

* Blockchain Adapter - Tested directly through postman test suite. Attached postman collection - [Link](https://github.com/GSMA-CPAS/BWRP-blockchain-adapter/BlockchainAdapterPostman.json)

* Common Adapter - Tested directly through postman test suite. Also chai/mocha test suite can be found at - [Link](https://github.com/GSMA-CPAS/BWRP-common-adapter/tree/master/server/test)

* Atomic Setup - Tested scripts manually and added results here - [Link](https://github.com/GSMA-CPAS/BWRP/tree/master/atomic_setup/tests/Atomic_Setup_TestCases.xlsx)

* BWRP Ledger Benchmark Testing - Stress testing on single peer with simultaneous requests - [Link](https://github.com/GSMA-CPAS/BWRP/wiki/test/BWRP_Ledger_Benchmark_Testing.docx)


# Important Note on Network Performance

- The network is expected to grow with such a huge number of nodes added onto it eventually. It has been observed in a few instances in the atomic setup where the transactions are taking much longer to get through than expected time.
- One of the contributing factors to the above is speculated to be the endorsement policy which is set to MAJORITY in the channel config file. Once we have a significant number of nodes running across geography on public IPs, we might need to revisit the endorsement policy or find some other solution to address latency issue.
- Some selected peers are placed under monitoring in Grafana which might help us figure out the latency root cause.

- Regarding endorsement policy, it can be anything we agree to collectively. For instance:-
  - A simple majority (as long X% vote higher vote wins)
  - Threshold-based (the moment we get x positive endorsements, commit.. if negative x endorsements, abort)
  - A small-dedicated endorser group (right now the model is operator only nodes, but in future, if vendor nodes might be required, it could be collective)