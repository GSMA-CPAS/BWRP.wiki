## General
The Usage Discrepancy functionality is responsible for the discrepancy calculation between usages. 
In order to return required calculations it must be provided with two usages: home & partner

## API
The [Discrepancy Service](https://github.com/GSMA-CPAS/BWRP/wiki/Discrepancy-Service) provides an API to request usage discrepancy calculation based on provided usages.
The result is the discrepancy report which can be directly used by usage report related UI.

PUT http://localhost:XXXX/usages/{usageId}/discrepancy?partnerUsageId={partnerUsageId}  

(please replace localhost and XXXX port accordingly)  

## Call Flow
![usage_discrepancy_context_aggregation](https://user-images.githubusercontent.com/71081273/110918273-42065900-831b-11eb-8707-971c0dde1dad.png)

### API request body
The API requires home and partner usage JSON documents to be sent.

**Usage Example:**

```
{
  "header": {
	"version": "1.0",
	"type": "usage",
        "mspOwner": "DTAG",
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
**NOTICE:** ```mspOwner```is optional in case of Usage JSON being sent from Common-adapter to Discrepancy Service.

For additional details please refer to https://github.com/GSMA-CPAS/BWRP-UI/issues/56.

**NOTICE:**  ```mspOwner``` & ```context``` are ONLY provided over the interface between Common-adapter and Discrepancy Service.   
         There is no need to send these fields over Common-Adapter - UI interface.

## Usage Discrepancy Report JSON
Please refer to: https://github.com/GSMA-CPAS/BWRP-discrepancy-service/issues/3

## Screens

### GENERAL INFORMATION
![image](https://user-images.githubusercontent.com/71081273/110917084-cc4dbd80-8319-11eb-9995-45a036dbea29.png)

### INBOUND DETAILS
![image1](https://user-images.githubusercontent.com/71081273/110917094-d079db00-8319-11eb-8a4f-cfce5e30533d.png)

### OUTBOUND DETAILS
![image2](https://user-images.githubusercontent.com/71081273/110917845-ac6ac980-831a-11eb-8341-8cd8479eddea.png)
