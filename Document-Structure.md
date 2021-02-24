Shared document are JSON encoded and contain a header and body part. While the body only needs to be processed by downstream modules and is not standardized for the time being, headers are processed by chaincode and therefore have to follow a specific schema.

```
{
	"header": {
		"version": "1.0",
		"type": "usage",
	},
	"body": { 
		...
	}
}
```

Depending on the document type, additional information may be passed via the header.
For instance, contracts require a field `msps` that holds all participating organizations and the amount of minimum signatures for each organization:

```
{
	"header": {
		"version": "1.0",
		"type": "contract",
		"msps": {
			"DTAG": {"minSignatures": 2},
			"TMUS": {"minSignatures": 2}
		}
	},
	"body": { 
		...
	}
}