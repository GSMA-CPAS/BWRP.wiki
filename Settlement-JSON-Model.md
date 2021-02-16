This section explains the structure of Settlement JSON document which is to be used in BWR.
It is assumed that MSP initiating the settlement is considered as “fromMSP” or “senderMSP”, whereas the partner MSP with whom settlement is to be made is considered as “toMSP” or “receiverMSP”.

Header Format

Following parameters are included in the document header –

1.	Version (“version”): Document version, any change in the document will cause change in the version.
2.	Type (“type”): Described the type of the document. E.g., “contract”, “usage”, “settlement”, etc.
3.	DocumentId (“documentId”): Unique document ID assigned the Blockchain’s offchain Adapter.
4.	ContractId (“contractId”): Any “usage” or “settlement” document will be associated to a specific contact. Thus, this attribute’s value describes the “documentID” of the Contract document.
5.	Usage document Reference ID (“usageRefer”): It’s an array of all the Usage document’s “documentId” for which settlement is to be made. It can have multiple values, as there can multiple usage documents based on daily or monthly basis. This attribute is mandatory for settlement document.
6.	From MSP (“fromMSP”): Information of the sender MSP generating the Settlement process
7.	To MSP (“toMSP”): Information of the target MSP to with which Settlement is to be made.
8.	Creation Date (“creationDate”): Timestamp at which the settlement process is initiated or the timestamp of the original settlement document creation.
9.	Last modification date (“lastModificationDate”): Timestamp of the latest settlement document creation. It can happen that there can be multiple copies of the document, which are edited one after the other before finalizing the settlement.

Block	Value Type	Mandatory/Optional	Remarks
Header	JSON Block	M	
Version	String	M	
Type	String	M	
Document ID	String	M	
Contract ID	String	M	Not mandatory for Contract document
Usage Refer	JSON Array	M	Mandatory for settlement document
From MSP	JSON Block	M	
To MSP	JSON Block	M	
Creation Date	TimeStamp	M	
Last Modification Date	TimeStamp	M	


MSP Attribute

Format of the “fromMSP” and “toMSP” JSON attribute:

1.	MSP ID (“mspId”): TADIG code of the “sender” MSP initiating the Settlement process.
2.	Minimum Signatures (“minSignatures”): Integer value defining the minimum number of signatories required to sign the document to provide the final approval. This value comes from the settlement policy of any operator.
3.	Signatories (“signatories”): Array of the values containing the authorized signatories involved in signing the document.
4.	State (“state”): State of the document if it has been “APPROVED” or “NOT APPROVED” by the authorized signatory. A document is not considered as finalized or account settled till document is approved by both the MSPs full filling the minimum criteria of authorizing signatories.

Block	Value Type	Mandatory/Optional	Remarks
MSP ID	String	M	
Minimum Signatures	Number	O	As per MSP’s policy, minimum signatures required can be defined
Signatories	JSON Block	M	
State	String	M	APPROVED/ NOT APPROVED


Signatories Attribute

Format of the “signatories” JSON attribute:

1.	ID (“id”): ID of the authorized signatory as per the ABAC format JSON string.
2.	Name (“name”): Name of the authorized signatory. This textual parameter is for human consumption only.
3.	Role (“role”): Role of the authorized signatory as per the ABAC format JSON string.
4.	Signed At (“signedAt”): Timestamp at which authorized signatory has signed the document.

Block	Value Type	Mandatory/Optional	Remarks
ID	String	M	User ID as per ABAC attribute
Name	String	O	
Role / designation	String	M	As per ABAC attribute string
Signed At	TimeStamp	M	

Body Format

Body of the “settlement” document will contain the array of settlement amount (per service) with respect to TADIG codes from “fromMSP” and “toMSP”.

Following parameters are added in settlement blocks 

1.	From TADIG Code (“from”): TADIG Code of the visited MSP “fromMSP” from which settlement is initiated.
2.	To TADIG Code (“to”): TADIG Code of the home MSP “toMSP” for which settlement is initiated.
3.	From Date (“fromDate”): Start timestamp of the period for which settlement is to be done.
4.	To Date (“toDate”): End timestamp of the period for which settlement is to be done.
5.	Tax (“tax”): JSON block containing information about the Tax applied for specific settlement block with respect to “from” and “to” TADIG Code.
6.	Services (“services”): JSON block containing information regarding various services and their respective revenues.

Services

Various services and their respective revenue details are defined under “services” attribute value. Service are segregated based on “bearer”.

1.	Voice (“voice”)
a.	MOC (“MOC”)
i.	Local (“local”)
ii.	Back Home (“backHome”)
iii.	International (“international”)
iv.	European Union (“EU”)
v.	European Economic Area (“EEA”)
vi.	Rest of World (“ROW”)
vii.	Premium (“premium”)
viii.	Satellite (“satellite”)
ix.	Video Telephony (“ViTEL”)
x.	Special Destinations 
b.	MTC (“MTC”)
2.	SMS (“SMS”)
a.	MO (“MO”)
b.	MT (“MT”)
3.	Data (“data”)
a.	GPRS (“GPRS”)
b.	M2M (“M2M”)
c.	M-IoT (“M-IoT”)
i.	NB (“NB”)
ii.	LTE-M (“LTE-M”)
d.	IMS (“IMS”)
i.	VoLTE (“VoLTE”)
ii.	ViLTE (“ViLTE”)
iii.	Signalling (“signalling”)

Sub-services

Every service or its sub-service is further defined as per below JSON format.

1.	Inward revenue (“in”): Revenue which is to be charged from “toMSP” TADIG code, by the “fromMSP” TADIG code.
2.	Outward revenuw (“out”): Revenue which is to be charged by “fromMSP” TADIG code, from the “fromMSP” TADIG code.
3.	Adjusted Value (“adjusted”): – Difference between revenue which is to be charged from “toMSP” by “fromMSP” with respect to given TADIG Codes per service or at sub-service level.

Zones 

Special destinations are categorized as zones which are considered by both the MSPs and referred in contract, along with their respective charging details. For example, calls to China, India, Pakistan can be considered in Zone 1 with name as “South Asia”.
There can be multiple zones with their respective countries and separate charging details.

Inzones Format

InZones JSON block will have below format –
1.	Name of the zone (“name”):  Name of the zone
2.	Inward Revenue (“value”): Amount to be charged for zone.

OutZones Format

Similarly, OutZones JSON block will have below format –
1.	Name of the zone (“name”): Name of the zone.
2.	Outward Revenue (“value”): Amount to be given for zone.

Sample JSON

{
	"header": {
		"version": "1.0",
		"type": "settlement",
		"documentId": "4iguho8d3a74c66fad90ec230a7a35342e24df459040d7c6880asldjcnasbod0",
		"contractId": "a289739e86y87tuiyec230a7a35342e24df459040d7c68800d63826a753b043e",
		"usageRefer": [
			"ahalsdaiwepqr6y87t230a7a35342e24df459040d7c68800d63826a753b043e",
			"tfqdyt2641e25r6y87t230a7a35342e24df459040d7c68800d1837douahcia3e"
		],
		"fromMsp": {
			"mspId": "DTAG",
			"minSignatures": 2,
			"signatories": [{
					"id": "89",
					"name": "Bob",
					"role": "AsstManager",
					"signedAt": "2020-12-09T10:38:11.008Z"
				},
				{
					"id": "12",
					"name": "Alice",
					"role": "Manager",
					"signedAt": "2020-12-13T13:48:11.108Z"
				}
			],
			"state": "APPROVED"
		},
		"toMsp": {
			"mspId": "TMUS",
			"signatories": [{
					"id": "34",
					"name": "Mark",
					"role": "AsstManager",
					"signedAt": "2020-12-12T09:26:11.008Z"
				},
				{
					"id": "56",
					"name": "Kong",
					"role": "Manager",
					"signedAt": "2020-12-15T15:48:11.108Z"
				}
			],
			"state": "NOT APPROVED"
		},
		"creationDate": "2020-12-09T09:48:58.833Z",
		"lastModificationDate": "2020-12-15T15:48:11.008Z"
	},

	"body": [{
		"from": "ABCDE",
		"to": "IOUYQ",
		"fromdate": "",
		"todate": "",
		"tax": {
			"rate": 456
		},
		"services": {
			"voice": {
				"MOC": {
					"local": {
						"in": 8192.25,
						"out": 8309.07
					},
					"backHome": {
						"in": 278.56,
						"out": 83.00
					},
					"premium": {
						"in": 92.78,
						"out": 309.00
					},
					"EU": {
						"in": 4.11,
						"out": 1.02
					},
					"EEA": {
						"in": 6.34,
						"out": 3.02
					},
					"ROW": {
						"in": 34.11,
						"out": 0.00
					},
					"inzones": [{
							"name": "NorthAfrica",
							"value": 67.00
						},
						{
							"name": "Asia",
							"value": 84.02
						}
					],
					"outzones": [{
							"name": "NorthAmerica",
							"value": 12.48
						},
						{
							"name": "SouthAmerica",
							"value": 3.63
						}
					],
					"adjusted": 37.95
				},
				"MTC": {
					"in": 2918.56,
					"out": 89.49,
					"adjusted": 2829.07
				}
			},
			"SMS": {
				"MO": {
					"in": 254.67,
					"out": 342.09,
					"adjusted": -87.42
				},
				"MT": {
					"in": 0.00,
					"out": 0.00,
					"adjusted": 0.00
				}
			},
			"data": {
				"GPRS": {
					"in": 967.00,
					"out": 534.67,
					"adjusted": 432.33
				},
				"M2M": {
					"in": 0.00,
					"out": 2.11,
					"adjusted": -2.11
				},
				"M-IoT": {
					"NB": {
						"in": 5.65,
						"out": 0.0
					},
					"LTE-M": {
						"in": 4.23,
						"out": 0.0
					},
					"adjusted": 9.88
				},
				"IMS": {
					"VoLTE": {
						"in": 7834.98,
						"out": 1243.67
					},
					"ViLTE": {
						"in": 4.34,
						"out": 2.65
					},
					"signalling": {
						"in": 0.00,
						"out": 0.00
					},
					"adjusted": 6593.00
				}
			}
		}
	},
	{
	 	"from": "ABCDE",
		"to": "IOUYQ",
		"fromdate": "",
		"todate": "",
	  	...
	}
	]
}
