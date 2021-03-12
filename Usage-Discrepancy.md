![usage_discrepancy_context_aggregation](https://user-images.githubusercontent.com/71081273/110914121-3e240800-8316-11eb-87b0-f408749a391f.png)


## General
The Discrepancy Service is responsible for the discrepancy calculation between usages and settlements. 
In order to return required calculations it must be provided with two usages or settlements: home & partner

## API
The Discrepancy Service provides an API to request discrepancy calculation based on provided usages or settlements.
The result is the discrepancy report which can be directly used by settlement related UI.

GET http://localhost:XXXX/usages/{usageId}/discrepancy?partnerUsageId={partnerUsageId}  
GET http://localhost:XXXX/settlements/{settlementId}/discrepancy?partnerSettlementId={partnerSettlementId}

(please replace localhost and XXXX port accordingly)  

### API request body
The API requires usage data or settlement data. In both cases home and partner JSON documents must be sent.

**NOTICE:**  ```mspOwner``` & ```context``` are ONLY provided over the interface between Common-adapter and Discrepancy Service.   
         There is no need to send these fields over Common-Adapter - UI interface.

**Settlement Example:**

```
{