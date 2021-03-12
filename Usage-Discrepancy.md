![usage_discrepancy_context_aggregation](https://user-images.githubusercontent.com/71081273/110914121-3e240800-8316-11eb-87b0-f408749a391f.png)


## General
The Usage Discrepancy functionality is responsible for the discrepancy calculation between usages. 
In order to return required calculations it must be provided with two usages: home & partner

## API
The Discrepancy Service provides an API to request usage discrepancy calculation based on provided usages.
The result is the discrepancy report which can be directly used by Usages related UI.

GET http://localhost:XXXX/usages/{usageId}/discrepancy?partnerUsageId={partnerUsageId}  

(please replace localhost and XXXX port accordingly)  

## Call Flow
![usage_discrepancy_context_aggregation](https://user-images.githubusercontent.com/71081273/110914121-3e240800-8316-11eb-87b0-f408749a391f.png)

### API request body
The API requires home and partner usage JSON documents to be sent.

**NOTICE:**  ```mspOwner``` & ```context``` are ONLY provided over the interface between Common-adapter and Discrepancy Service.   
         There is no need to send these fields over Common-Adapter - UI interface.

**Usage Example:**

```
{
  "header": {
	"version": "1.0",
	"type": "usage",
        "mspOwner": "ORANGE",
        "context": "home"
  },
  "body": { 
	"inbound": [
		{
			"yearMonth": "202001",
			"homeTadig": "TMUS",
			"visitorTadig": "DTAG",
			"service": "SMS MO",
			"usage": "5208.2115",
			"units": "SMS",
			"charges": "104.16423",
			"taxes": "0",
			"currency": "EUR"
		},
		{
			"yearMonth": "202001",
			"homeTadig": "TMUS", 
			"visitorTadig": "DTAG", 
			"service": "MOC Back Home",
			"usage": "2149.896",
			"units": "min",
			"charges": "322.4844",
			"taxes": "0",
			"currency": "EUR"
		}
		],
	"outbound": [
		{
			"yearMonth": "202012",
			"homeTadig": "DTAG",
			"visitorTadig": "TMUS",
			"service": "MOC Back Home",
			"usage": "13554.87133",
			"units": "min",
			"charges": "2033.2306995",
			"taxes": "0",
			"currency": "EUR"
		},
		{
			"yearMonth": "202012",
			"homeTadig": "DTAG",
			"visitorTadig": "TMUS",
			"service": "GPRS",
			"usage": "16101.93585",
			"units": "MB",
			"charges": "4830.580755",
			"taxes": "0",
			"currency": "EUR"
		}
	]
  }
}
```
NOTICE: ```mspOwner```is optional in case of Usage JSON being sent from Common-adapter to Discrepancy Service.

For additional details please refer to https://github.com/GSMA-CPAS/BWRP-UI/issues/56.  