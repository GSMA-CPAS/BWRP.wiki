## General
The Usage and Settlement discrepancies are the functionalities provided by Common-Adapter and dedicated Discrepancy Service.

Call flows and details abount both discrepancies can be found here: [Usage Discrepancy](https://github.com/GSMA-CPAS/BWRP/wiki/Usage-Discrepancy) and [Settlement Discrepancy](https://github.com/GSMA-CPAS/BWRP/wiki/Settlement-Discrepancy).

## Common-Adapter API

PUT http://localhost:XXXX/contracts/{contractId}/usages/{usageId}/discrepancy?partnerUsageId={partnerUsageId}   
PUT http://localhost:XXXX/contracts/{contractId}/settlements/{settlementId}/discrepancy?partnerSettlementId={partnerSettlementId}

(please replace localhost and XXXX port accordingly) 

## Discrepancy Service API
The Discrepancy Service provides an API to request discrepancy calculation based on provided usages or settlements.
The result is the discrepancy report which can be directly used by settlement related UI.

GET http://localhost:XXXX/usages/{usageId}/discrepancy?partnerUsageId={partnerUsageId}  
GET http://localhost:XXXX/settlements/{settlementId}/discrepancy?partnerSettlementId={partnerSettlementId}

(please replace localhost and XXXX port accordingly) 

### API request body
The API requires usage data or settlement data. In both cases home and partner JSON documents must be sent.
