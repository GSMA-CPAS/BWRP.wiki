Shared document are JSON encoded and contain a header and body part. While the body only needs to be processed by downstream modules and is not standardized for the time being, headers are processed by chaincode and therefore have to follow a specific schema.

The document ID is a 32 byte random string that should be hard to guess to mitigate brute-force attacks on the hash result. 

```
{
	"header": {
		"version": "1.0",
		"type": "contract",
		"documentId": "1234",
		"msps": {
			"DTAG": {"minSignatures": 2, "newAttribute": "abc", ... },
			"TMUS": {"minSignatures": 2, "newAttribute": "abc", ...}
		},
		"timestamp": ""
	},
	"body": { 
		...
	}
}
```