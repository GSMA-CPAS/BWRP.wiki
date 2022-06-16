This wiki contains conceptual information about the BWRP project.

## Project background
On the direction of the GSMA board, the Blockchain for Wholesale Roaming (BWR) initiative was created to develop a reference industry implementation and common standardised building blocks for future industry blockchain implementations. The remit of BWR is to understand operator business requirements and evaluate how blockchain technology can meet these and to assess the benefits of using blockchain technology in the context of end-to-end wholesale roaming clearing and settlement business. The first Minimal Viable Product (MVP) focused on creating common modular architectural components and developing an application for discounting settlement process. This document sets out the outcome of the first MVP and the benefits of using blockchain technology. The purpose is to inform future MVPs and commercial wholesale roaming solutions.

More information on the project can be found [here](https://www.gsma.com/newsroom/resources/gsma-blockchain-for-wholesale-roaming-mvp-report/).

## General technical descriptions
* [General architecture](https://github.com/GSMA-CPAS/BWRP/wiki/General-architecture)
* [Signatures](https://github.com/GSMA-CPAS/BWRP/wiki/Signatures)
* [How to contribute](https://github.com/GSMA-CPAS/BWRP/wiki/How-to-contribute)
* [Version upgrade instructions](Version-Upgrades)

## Components
Detailed instructions for running and configuring components can be found in the respective repository's readme:
* [Main repository](https://github.com/GSMA-CPAS/BWRP) - Provides a production setup incl. Kubernetes configuration
* [Development setup](https://github.com/GSMA-CPAS/BWRP-development-setup) - Provides a development environment deploying all components locally
* [Web Application](https://github.com/GSMA-CPAS/BWRP-UI/tree/master/webapp) - Web UI and Webapp
* [Common Adapter](https://github.com/GSMA-CPAS/BWRP/wiki/Common-adapter) - Mediation layer between Client and MVP
* [Blockchain Adapter](https://github.com/GSMA-CPAS/BWRP-blockchain-adapter) - Mediation layer to interact with Blockchain Peer / Chaincode
* [Chaincode](https://github.com/GSMA-CPAS/BWRP-chaincode) - Hyperledger Fabric Chaincode
* [Calculation Service](https://github.com/GSMA-CPAS/BWRP-calculation-service) - Calculates the deal value contains a library and an API
* [Discrepancy Service](https://github.com/GSMA-CPAS/BWRP-discrepancy-service) - Handles discrepancies

## Workflows
* [Exhanging documents off-chain](https://github.com/GSMA-CPAS/BWRP/wiki/Off-chain-document-exchange)
* [Signing a document](https://github.com/GSMA-CPAS/BWRP/wiki/Document-Signature-Process)

## Data Structures
* [Document structure used in off-chain communication](https://github.com/GSMA-CPAS/BWRP/wiki/Document-Structure)
* [User certificates](User-certificates)

## Settlement Calculation
* [Calculation Engine](https://github.com/GSMA-CPAS/BWRP/wiki/Calculation-Engine)

## Discrepancy Service
* [Discrepancy Service](https://github.com/GSMA-CPAS/BWRP/wiki/Discrepancy-Service)
* [Usage Discrepancy](https://github.com/GSMA-CPAS/BWRP/wiki/Usage-Discrepancy)
* [Settlement Discrepancy](https://github.com/GSMA-CPAS/BWRP/wiki/Settlement-Discrepancy)
* [Analysis](https://github.com/GSMA-CPAS/BWRP/wiki/Analysis)
* [Discrepancy REST API Specification](https://github.com/GSMA-CPAS/BWRP/wiki/Discrepancy-related-REST-API)

## MVP1
* [Tested Datasets](https://github.com/GSMA-CPAS/BWRP/wiki/Working-Datasets)
* [New Requirements](https://github.com/GSMA-CPAS/BWRP/wiki/New-Requirements)



