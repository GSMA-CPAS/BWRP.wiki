# Discrepancy Service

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

NOTICE: ```mspOwner``` & ```context``` were moved from the header to the body. These informations are specific to the discrepancy calculation logic and the header shall be more generic.

Description of the Settlement JSON: https://github.com/GSMA-CPAS/BWRP/wiki/Settlement-JSON-Model

**Usage Example:**

Please refer to https://github.com/GSMA-CPAS/BWRP-UI/issues/56.  


