```
{
	"header": {
		"version": "1.0",
		"type": "settlement",
	},
	"body": {
		"mspOwner": "DTAG"
		"context": "home"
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