**Settlement JSON Document**

This document explains the structure of Settlement JSON document which is to be used in BWR.

It is assumed that Settlement is made between 2 partnering MSPs with respect to the Contract Terms (discount model) signed between them and further as per the Usage done by their respective subscriber.

# Header Format

Following parameters are included in the document header –

1. **Version (&quot;version&quot;)**: Document version, any change in the document will cause change in the version.
2. **Type (&quot;type&quot;)**: Described the type of the document. E.g., &quot;contract&quot;, &quot;usage&quot;, &quot;settlement&quot;, etc.
3. **MSPs (&quot;msps&quot;):** Partner MSPs JSON block containing the Minimum signature required to sign the document.
4. **State (&quot;state&quot;):** State of the Settlement document (e.g., APPROVED/ NOT APPROVED) as per the settlement JSON exchanged between the MSPs.

| **Block** | **Value Type** | **Mandatory/Optional** | **Remarks** |
| --- | --- | --- | --- |
| Version | String | M |
 |
| Type | String | M |
 |
| MSPs | JSON Block | M |
 |
| State | String | O | State of the Settlement JSON when exchanged between MSPs |

## MSP JSON Block

Format of the &quot;MSP&quot; attribute:

1. **MSP Name** : Name of the Partnering MSP containing the minimum number of signatures required to sign the document.

| **Block** | **Value Type** | **Mandatory/Optional** | **Remarks** |
| --- | --- | --- | --- |
| MSP Name | JSON Block | M |
 |
| Minimum Signatures | Number | M | As per MSP&#39;s policy, minimum signatures required can be defined |

# Body Format

Body of the &quot;settlement&quot; document will contain the single block of settlement amount (per service) with respect to all the TADIG codes of partnering MSPs, including all their respective TAGID codes.

Following parameters are added in settlement blocks.

1. **From Date (&quot;fromDate&quot;)**: Start timestamp of the period for which settlement is to be done.
2. **To Date (&quot;toDate&quot;)**: End timestamp of the period for which settlement is to be done.
3. **Calculation Engine Version (&quot;ceVersion&quot;)**: Calculation engine version used to generate the Inbound and Outbound charges.
4. **Inbound Revenue (&quot;inBound&quot;)**: JSON block containing information about the inbound Revenue from the respective partner over various services and sub-services.
5. **OutBound Charges (&quot;outBound&quot;)**: JSON block containing information about the outbound charges need to be paid to respective partner over various services and sub-services.

| **Block** | **Value Type** | **Mandatory/Optional** | **Remarks** |
| --- | --- | --- | --- |
| From Date | TimeStamp | M | Date from Which settlement period starts |
| To Date | TimeStamp | M | Date to which settlement period ends |
| Calculation Engine Version | String | M |
 |
| InBound Revenue | JSON Block | M |
 |
| OutBound Charges | JSON Block | M |
 |

## Revenue / Charges

This JSON blocks categorizes the revenue to be received and charges to be paid for the various services and sub-services used by the subscribers of the partner network in VPLMN.

&quot;Revenue&quot; is the amount which is to be received on behalf of the services and sub-services used by Inbound subscribers from partner network, whereas &quot;charges&quot; is the amount which is to be paid on behalf of outbound subscribers roaming in partner network.

Following parameters are present in &quot;inbound/outBound&quot; JSON blocks.

1. **Tax (&quot;tax&quot;)**: Assuming tax is levied between the 2 operators based on tax regime in their respective countries and over and above all the services combined.
2. **Currency (&quot;currency&quot;)**: Since settlement report mentions the monetary transactions, hence currency is also included in settlement report JSON.
3. **Services (&quot;services&quot;)**: JSON block containing information regarding various services and their respective revenues.

##

## Services / Sub-Services

Various services and their respective revenue details are defined under &quot;services&quot; attribute value. Services are segregated based on &quot;bearer&quot;.

1. Voice (&quot;voice&quot;)
  1. MOC (&quot;MOC&quot;)
    1. Local (&quot;local&quot;)
    2. Back Home (&quot;backHome&quot;)
    3. International (&quot;international&quot;)
    4. Rest of World (&quot;ROW&quot;)
    5. Premium (&quot;premium&quot;)
    6. Satellite (&quot;satellite&quot;)
    7. Video Telephony (&quot;ViTEL&quot;)
    8. Zones (&quot;zones&quot;)
      1. European Union (&quot;EU&quot;)
      2. European Economic Area (&quot;EEA&quot;)
      3. …
  2. MTC (&quot;MTC&quot;)
2. SMS (&quot;SMS&quot;)
  1. MO (&quot;MO&quot;)
  2. MT (&quot;MT&quot;)
3. Data (&quot;data&quot;)
  1. GPRS (&quot;GPRS&quot;)
  2. M2M (&quot;M2M&quot;)
  3. NB (&quot;NB-IOT&quot;)
  4. LTE-M (&quot;LTE-M&quot;)
  5. VoLTE (&quot;VoLTE&quot;)
  6. ViLTE (&quot;ViLTE&quot;)
  7. Signalling (&quot;signalling&quot;)

Each service or sub-service value contains the amount as Revenue (to be received) or charged (to be paid) from the partner network depending upon the &quot;inBound&quot; or &quot;outBound&quot; block under which they are mentioned.

Zones (&quot;zones&quot;) under MOC are defined as JSON array to accommodate more than one zones defined under special rates.

Sub-services under &quot;data&quot; services are defined as JSON array to accommodate more than one sub-service in case any new addition to the list is made.

# Sample JSON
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


## MS Word version:    
[BWR_Settlement-Document-Structure_v2.0.docx](https://github.com/GSMA-CPAS/BWRP-discrepancy-service/files/6163439/BWR_Settlement-Document-Structure_v2.0.docx)