## General
The Settlement Discrepancy functionality is responsible for the discrepancy calculation between settlements. 
In order to return required calculations it must be provided with two settlements: home & partner

## API
The [Discrepancy Service](https://github.com/GSMA-CPAS/BWRP/wiki/Discrepancy-Service) provides an API to request settlement discrepancy calculation based on provided settlements.
The result is the discrepancy report which can be directly used by settlement related UI.

PUT http://localhost:XXXX/settlements/{settlementId}/discrepancy?partnerSettlementId={partnerSettlementId}  

(please replace localhost and XXXX port accordingly)  

## Call Flow

![settlement_discrepancy_with_context](https://user-images.githubusercontent.com/71081273/111119995-1b3e6180-856b-11eb-92c8-fb52b888ec4a.png)

### API request body
The API requires home and partner settlement JSON documents to be sent.

**Settlement Example:**

```
{
	"header": {
		"version": "1.0",
		"type": "settlement",
                "mspOwner": "DTAG"
		"context": "home"
	},
	"body": {
		"fromdate": "",
		"todate": "",
		"inbound": {
			"currency": "EUR",
			"services": {
				"voice": {
					"MOC": {
						"local": 8192.25,
						"backHome": 278.56,
						"international": 897.14,
						"premium": 92.78,
						"ROW": 34.11,
					},
					"MTC": 2918.56
				},
				"SMS": {
					"MO": 254.67,
					"MT": 0.00
				},
				"data": [{
						"name": "GPRS",
						"value": 967.00
					},
					{
						"name": "M2M",
						"value": 0.00
					},
					{
						"name": "NB-IOT",
						"value": 5.65
					},
					{
						"name": "LTE-M",
						"value": 4.23
					},
					{
						"name": "VoLTE",
						"value": 7834.98
					},
					{
						"name": "ViLTE",
						"value": 4.34
					},
					{
						"name": "signalling",
						"value": 0.00
					}
				]
			}
		},
		"outbound": {
			"currency": "EUR",
			"services": {
				"voice": {
					"MOC": {
						"local": 8309.07,
						"backHome": 83.00,
						"premium": 309.00,
						"international": 135.09,
						"ROW": 0.00,
					},
					"MTC": 89.49
				},
				"SMS": {
					"MO": 342.09,
					"MT": 0.00
				},
				"data": [{
						"name": "GPRS",
						"value": 534.67
					},
					{
						"name": "M2M",
						"value": 2.11
					},
					{
						"name": "NB-IOT",
						"value": 0.0
					},
					{
						"name": "LTE-M",
						"value": 0.0
					},
					{
						"name": "VoLTE",
						"value": 1243.67
					},
					{
						"name": "ViLTE",
						"value": 2.65
					},
					{
						"name": "signalling",
						"value": 0.00
					}
				]
			}
		}
	}
}
```
```mspOwner``` – defines perspective i.e. the MSP for which a settlement was created  
```context``` – defines context: home/partner

Description of the Settlement JSON: https://github.com/GSMA-CPAS/BWRP/wiki/Settlement-JSON-Model

**NOTICE:**  ```mspOwner``` & ```context``` are ONLY provided over the interface between Common-adapter and Discrepancy Service.   
         There is no need to send these fields over Common-Adapter - UI interface.

### Settlement Discrepancy Report

Settlement Discrepancy Report JSON: https://github.com/GSMA-CPAS/BWRP-discrepancy-service/issues/3.

### Settlement Report

![settlementReport](https://user-images.githubusercontent.com/71081273/111144914-fd332a00-8587-11eb-969b-8fc4923a17c3.png)

The Settlement Report is by definition a discrepancy report as a whole. Colloquially also known as a _dashboard_.

### Screens

**HOME PERSPECTIVE:**

![image](https://user-images.githubusercontent.com/71081273/111121334-ce5b8a80-856c-11eb-9009-550cc6fffb7f.png)

![image1](https://user-images.githubusercontent.com/71081273/111121394-e0d5c400-856c-11eb-8947-4c39a34a7bea.png)

**PARTNER PERSPECTIVE:**

![imageParter](https://user-images.githubusercontent.com/71081273/111121646-37430280-856d-11eb-8cae-2bcf94bd5186.png)

![imagePartner1](https://user-images.githubusercontent.com/71081273/111121665-3c07b680-856d-11eb-9b96-3a4466907609.png)