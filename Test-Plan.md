Blockchain Wholesale Roaming

# **Blockchain Wholesale Roaming Project**

# Test Plan

_Purpose: To describe the scope of testing of BWRP_

**Revision History**

| **Date** | **Version** | **Author** | **Description** |
| --- | --- | --- | --- |
| 06-01-2021 | 0.1 | Dhruv Agarwal and Tilak Vardhan | Initial Document |
|
 |
 |
 |
 |
|
 |
 |
 |
 |
|
 |
 |
 |
 |

**Table of Contents**

**[1. Overview 3](#_Toc60999914)**

[1.1. Purpose 3](#_Toc60999915)

[1.2. Scope 3](#_Toc60999916)

**[2. Testing Summary 4](#_Toc60999917)**

[2.1. Scope of Testing 4](#_Toc60999918)

**[3. Analysis of Scope and Test Focus Areas 5](#_Toc60999919)**

[3.1. Components Specific Testing 5](#_Toc60999920)

[3.2. Chaincode Testing 6](#_Toc60999921)

[3.3. General Testing 6](#_Toc60999922)

**[4. Test Strategy 7](#_Toc60999923)**

[4.1. Test level responsibility 7](#_Toc60999924)

[4.2. Facility provision plan 7](#_Toc60999925)

[4.3. Testing Tools 7](#_Toc60999926)

**[5. Assumptions and Dependencies 8](#_Toc60999927)**

[5.1. Assumptions 8](#_Toc60999928)

[5.2. Dependencies 8](#_Toc60999929)

**[6. Definitions 9](#_Toc60999930)**

1.
# Overview

  1.
## Purpose

The purpose of this document is to define the scope of testing which is required for Blockchain Wholesale Roaming project. It covers the following:

- Test scope, focus areas, and objectives.
- Test strategy for the levels and types of test for this release.
- Any risks, issues, assumptions, and test dependencies.

  1.
## Scope

This document details the testing that will be performed by the Mobileum team for the Blockchain Wholesale Roaming project. It defines the overall testing requirements and provides an integrated view of the project test activities. Its purpose is to document the following:

- The components of BWR which are to be tested.
- Test environment and assumptions.
- Issue reporting, tracking, and closing.

1.
# Testing Summary

  1.
## Scope of Testing

    1.
### In scope

Testing scope of the BWRP project includes the unit testing and integration testing of the following defined BWR modules as checked in to Github till January 7, 2021:

- BWRP-UI
- BWRP-chaincode
- BWRP-common-adapter
- BWRP-blockchain-adapter

Sprint cycle of testing is 2 weeks.

    1.
### Out of scope

Currently, User Acceptance test or Regression test is not in the scope of the BWRP document.

1.
# Analysis of Scope and Test Focus Areas

BWR will be tested based on the following components and features:

  1.
## Components Specific Testing

- Blockchain Adapter and common adapter
  - Testing the APIs of adapter from postman, record responses, and verify if appropriate HTTP status codes are returned.
  - Response time must be recorded. Also, to check if the APIs follow OpenAPI specifications.
  - Validate all Dockerfiles to check if any component is bloating up the image which is not required.
  - Testing fault tolerant for nodejs code of the adapter.
  - Load testing (with large payload) of APIs of the adapter and produce results of nodejs profiling and node event loop latency.
  - Testing common adapter local db: Mongodb.
- Webapp
  - To verify if user can create contract, sign and submit the same successfully.
  - Test the usage and settlement processes.
- Web-App-DB
  - Testing DB crash tolerance and verify if it is self-reconnecting.
- Certificate Authority
  - Review method to register, enrol, revoke users, and storage of their certificates.
- HLF Peer
  - Ensuring if data is persisted and container can auto recover after crash.
- CouchDB-peer
  - DB Availability.
  - Crash tolerance and verify if it is self-reconnecting.
- CouchDB-off chain
- CLI
  - Testing chaincode with all functions triggered through peer invoke commands from CLI.
- Certificate Authority DB
- Nginx
  - Reviewing nginx config parameters and crosschecking if all the OWASP rules are adhered. Also, suggest additional helpful parameters which can be included.

  1.
## Chaincode Testing

- Testing the following functions from chaincode:

(GetOffchainDBConfig, GetCertificate, CreateDocumentID, CreateStorageKey, GetSignatures, IsValidSignature, GetStorageLocation, StoreDocumentHash, StorePrivateDocument, FetchPrivateDocument, FetchPrivateDocumentIDs)

- Check if proper logging is present at each step and verify if no actual transaction payload data is present in the logs.
- Verify if all the invoked transactions get endorsed before the execution timeout.
- Evaluate the test script _ **offchain\_test.go** _ written as parts of the mock stub interface of fabric.
- Ensure that all emitted events are having relevant data and are formatted consistently.
- Try identifying scenarios where invoking a transaction withcertain request malfunctions and the chaincode exists. Also, suggest error handling for those areas.
- Run SAST and SCA on chaincode and produce results.

  1.
## General Testing

- Following are the testing of the scripts for start-up, chaincode deployment, network configuration, and ensuring proper logging at all the required places:
  - setup.sh
  - All other scripts present in scripts folder at - [https://github.com/GSMA-CPAS/BWRP/tree/master/atomic\_setup/scripts](https://github.com/GSMA-CPAS/BWRP/tree/master/atomic_setup/scripts)
- Testing and validating configtx.yaml and docker-compose.yaml with optimal configuration as defined by Hyperledger fabric.
- Testing crash and fault tolerance for all the containers.
- Review the process in which the certificates are generated, managed, and renewed by the parties. Ensure that best practices are followed and suggest ways to eliminate certificate compromise.

1.
# Test Strategy

  1.
## Test level responsibility

The following details the testing levels expected to be applied and the primary (P) and secondary (S) responsibility for performing this testing:

| **Test Level** | **BWRP Dev Teams** | **Mobileum Team** | **Business** |
| --- | --- | --- | --- |
| Unit Testing | P | S |
 |
| Integration Testing | S | P |
 |

  1.
## Facility provision plan

    1.
### Test environment

BWR project and its components must be tested on two server system (per say App01 and App02). The Operator specific HLF nodes, GSMA, and orderer nodes are distributed as per the following format:

1. App01
  1. Orderer Node
  2. DTAG HLF Node
2. App02
  1. TMUS HLF Node
  2. GSMA HLF Node

![](RackMultipart20210114-4-3q1bn_html_662ab252bc2fb936.png)

  1.
## Testing Tools

The following tools and documents are used for testing:

| **Process** | **Tool** |
| --- | --- |
| Test case execution | Manual/ Swagger/ Postman |
| --- | --- |
| Test case management | Microsoft Excel |
| Defect management | Defects will be raised/ tracked on GitHub |

1.
# Assumptions

  1.
## Assumptions

- The official images of HLF components from Dockerhub will be used as per the code committed in GitHub.
- Testing will be done on single orderer node setup and will not include scenarios of failover in case of orderer selection.
- Certificates will be generated from Fabric CA.
- Dummy contract, usage data will be used to test various transaction flows and respective APIs&#39;
- All the databases used will have required indexes.

1.
# Definitions

The following acronyms and terms have been used throughout this document:

| **Term/Acronym** | **Definition** |
| --- | --- |
|
 |
 |
|
 |
 |
|
 |
 |
|
 |
 |
|
 |
 |
|
 |
 |

Blockchain Wholesale Roaming, version 0.1 Page 1 of 11