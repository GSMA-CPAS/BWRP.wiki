**Settlement JSON Document**

This document explains the structure of Settlement JSON document which is to be used in BWR.

It is assumed that MSP initiating the settlement is considered as &quot;fromMSP&quot; or &quot;senderMSP&quot;, whereas the partner MSP with whom settlement is to be made is considered as &quot;toMSP&quot; or &quot;receiverMSP&quot;.

# Header Format

Following parameters are included in the document header –

1. **Version (&quot;version&quot;)**: Document version, any change in the document will cause change in the version.
2. **Type (&quot;type&quot;)**: Described the type of the document. E.g., &quot;contract&quot;, &quot;usage&quot;, &quot;settlement&quot;, etc.
3. **DocumentId (&quot;documentId&quot;)**: Unique document ID assigned the Blockchain&#39;s offchain Adapter.
4. **ContractId (&quot;contractId&quot;)**: Any &quot;usage&quot; or &quot;settlement&quot; document will be associated to a specific contact. Thus, this attribute&#39;s value describes the &quot;documentID&quot; of the Contract document.
5. **Usage document Reference ID (&quot;usageRefer&quot;)**: It&#39;s an array of all the Usage document&#39;s &quot;documentId&quot; for which settlement is to be made. It can have multiple values, as there can multiple usage documents based on daily or monthly basis. This attribute is mandatory for settlement document.
6. **From MSP (&quot;fromMSP&quot;)**: Information of the sender MSP generating the Settlement process
7. **To MSP (&quot;toMSP&quot;)**: Information of the target MSP to with which Settlement is to be made.
8. **Creation Date (&quot;creationDate&quot;)**: Timestamp at which the settlement process is initiated or the timestamp of the original settlement document creation.
9. **Last modification date (&quot;lastModificationDate&quot;)**: Timestamp of the latest settlement document creation. It can happen that there can be multiple copies of the document, which are edited one after the other before finalizing the settlement.

| **Block** | **Value Type** | **Mandatory/Optional** | **Remarks** |
| --- | --- | --- | --- |
| Header | JSON Block | M |
 |
| Version | String | M |
 |
| Type | String | M |
 |
| Document ID | String | M |
 |
| Contract ID | String | M | Not mandatory for Contract document |
| Usage Refer | JSON Array | M | Mandatory for settlement document |
| From MSP | JSON Block | M |
 |
| To MSP | JSON Block | M |
 |
| Creation Date | TimeStamp | M |
 |
| Last Modification Date | TimeStamp | M |
 |

## MSP Attribute

Format of the &quot;fromMSP&quot; and &quot;toMSP&quot; JSON attribute:

1. **MSP ID (&quot;mspId&quot;)**: TADIG code of the &quot;sender&quot; MSP initiating the Settlement process.
2. **Minimum Signatures (&quot;minSignatures&quot;)**: Integer value defining the minimum number of signatories required to sign the document to provide the final approval. This value comes from the settlement policy of any operator.
3. **Signatories (&quot;signatories&quot;)**: Array of the values containing the authorized signatories involved in signing the document.
4. **State (&quot;state&quot;)**: State of the document if it has been &quot;APPROVED&quot; or &quot;NOT APPROVED&quot; by the authorized signatory. A document is not considered as finalized or account settled till document is approved by both the MSPs full filling the minimum criteria of authorizing signatories.

| **Block** | **Value Type** | **Mandatory/Optional** | **Remarks** |
| --- | --- | --- | --- |
| MSP ID | String | M |
 |
| Minimum Signatures | Number | O | As per MSP&#39;s policy, minimum signatures required can be defined |
| Signatories | JSON Block | M |
 |
| State | String | M | APPROVED/ NOT APPROVED |

## Signatories Attribute

Format of the &quot;signatories&quot; JSON attribute:

1. **ID (&quot;id&quot;)**: ID of the authorized signatory as per the ABAC format JSON string.
2. **Name (&quot;name&quot;)**: Name of the authorized signatory. This textual parameter is for human consumption only.
3. **Role (&quot;role&quot;)**: Role of the authorized signatory as per the ABAC format JSON string.
4. **Signed At (&quot;signedAt&quot;)**: Timestamp at which authorized signatory has signed the document.

| **Block** | **Value Type** | **Mandatory/Optional** | **Remarks** |
| --- | --- | --- | --- |
| ID | String | M | User ID as per ABAC attribute |
| Name | String | O |
 |
| Role / designation | String | M | As per ABAC attribute string |
| Signed At | TimeStamp | M |
 |

# Body Format

Body of the &quot;settlement&quot; document will contain the array of settlement amount (per service) with respect to TADIG codes from &quot;fromMSP&quot; and &quot;toMSP&quot;.

Following parameters are added in settlement blocks

1. **From TADIG Code (&quot;from&quot;)**: TADIG Code of the visited MSP &quot;fromMSP&quot; from which settlement is initiated.
2. **To TADIG Code (&quot;to&quot;)**: TADIG Code of the home MSP &quot;toMSP&quot; for which settlement is initiated.
3. **From Date (&quot;fromDate&quot;)**: Start timestamp of the period for which settlement is to be done.
4. **To Date (&quot;toDate&quot;)**: End timestamp of the period for which settlement is to be done.
5. **Tax (&quot;tax&quot;)**: JSON block containing information about the Tax applied for specific settlement block with respect to &quot;from&quot; and &quot;to&quot; TADIG Code.
6. **Services (&quot;services&quot;)**: JSON block containing information regarding various services and their respective revenues.

## Services

Various services and their respective revenue details are defined under &quot;services&quot; attribute value. Service are segregated based on &quot;bearer&quot;.

1. Voice (&quot;voice&quot;)
  1. MOC (&quot;MOC&quot;)
    1. Local (&quot;local&quot;)
    2. Back Home (&quot;backHome&quot;)
    3. International (&quot;international&quot;)
    4. European Union (&quot;EU&quot;)
    5. European Economic Area (&quot;EEA&quot;)
    6. Rest of World (&quot;ROW&quot;)
    7. Premium (&quot;premium&quot;)
    8. Satellite (&quot;satellite&quot;)
    9. Video Telephony (&quot;ViTEL&quot;)
    10. Special Destinations
  2. MTC (&quot;MTC&quot;)
2. SMS (&quot;SMS&quot;)
  1. MO (&quot;MO&quot;)
  2. MT (&quot;MT&quot;)
3. Data (&quot;data&quot;)
  1. GPRS (&quot;GPRS&quot;)
  2. M2M (&quot;M2M&quot;)
  3. M-IoT (&quot;M-IoT&quot;)
    1. NB (&quot;NB&quot;)
    2. LTE-M (&quot;LTE-M&quot;)
  4. IMS (&quot;IMS&quot;)
    1. VoLTE (&quot;VoLTE&quot;)
    2. ViLTE (&quot;ViLTE&quot;)
    3. Signalling (&quot;signalling&quot;)

## Sub-services

Every service or its sub-service is further defined as per below JSON format.

1. **Inward revenue (&quot;in&quot;)**: Revenue which is to be charged from &quot;toMSP&quot; TADIG code, by the &quot;fromMSP&quot; TADIG code.
2. **Outward revenuw (&quot;out&quot;)**: Revenue which is to be charged by &quot;fromMSP&quot; TADIG code, from the &quot;fromMSP&quot; TADIG code.
3. **Adjusted Value (&quot;adjusted&quot;)**: – Difference between revenue which is to be charged from &quot;toMSP&quot; by &quot;fromMSP&quot; with respect to given TADIG Codes per service or at sub-service level.

## Zones

Special destinations are categorized as zones which are considered by both the MSPs and referred in contract, along with their respective charging details. For example, calls to China, India, Pakistan can be considered in Zone 1 with name as &quot;South Asia&quot;.

There can be multiple zones with their respective countries and separate charging details.

### Inzones Format

InZones JSON block will have below format –

1. **Name of the zone (&quot;name&quot;)**: Name of the zone
2. **Inward Revenue (&quot;value&quot;)**: Amount to be charged for zone.

### OutZones Format

Similarly, OutZones JSON block will have below format –

1. **Name of the zone (&quot;name&quot;):** Name of the zone.
2. **Outward Revenue (&quot;value&quot;):** Amount to be given for zone.

# Sample JSON

{

&quot;header&quot;: {

&quot;version&quot;: &quot;1.0&quot;,

&quot;type&quot;: &quot;settlement&quot;,

&quot;documentId&quot;: &quot;4iguho8d3a74c66fad90ec230a7a35342e24df459040d7c6880asldjcnasbod0&quot;,

&quot;contractId&quot;: &quot;a289739e86y87tuiyec230a7a35342e24df459040d7c68800d63826a753b043e&quot;,

&quot;usageRefer&quot;: [

&quot;ahalsdaiwepqr6y87t230a7a35342e24df459040d7c68800d63826a753b043e&quot;,

&quot;tfqdyt2641e25r6y87t230a7a35342e24df459040d7c68800d1837douahcia3e&quot;

],

&quot;fromMsp&quot;: {

&quot;mspId&quot;: &quot;DTAG&quot;,

&quot;minSignatures&quot;: 2,

&quot;signatories&quot;: [{

&quot;id&quot;: &quot;89&quot;,

&quot;name&quot;: &quot;Bob&quot;,

&quot;role&quot;: &quot;AsstManager&quot;,

&quot;signedAt&quot;: &quot;2020-12-09T10:38:11.008Z&quot;

},

{

&quot;id&quot;: &quot;12&quot;,

&quot;name&quot;: &quot;Alice&quot;,

&quot;role&quot;: &quot;Manager&quot;,

&quot;signedAt&quot;: &quot;2020-12-13T13:48:11.108Z&quot;

}

],

&quot;state&quot;: &quot;APPROVED&quot;

},

&quot;toMsp&quot;: {

&quot;mspId&quot;: &quot;TMUS&quot;,

&quot;signatories&quot;: [{

&quot;id&quot;: &quot;34&quot;,

&quot;name&quot;: &quot;Mark&quot;,

&quot;role&quot;: &quot;AsstManager&quot;,

&quot;signedAt&quot;: &quot;2020-12-12T09:26:11.008Z&quot;

},

{

&quot;id&quot;: &quot;56&quot;,

&quot;name&quot;: &quot;Kong&quot;,

&quot;role&quot;: &quot;Manager&quot;,

&quot;signedAt&quot;: &quot;2020-12-15T15:48:11.108Z&quot;

}

],

&quot;state&quot;: &quot;NOT APPROVED&quot;

},

&quot;creationDate&quot;: &quot;2020-12-09T09:48:58.833Z&quot;,

&quot;lastModificationDate&quot;: &quot;2020-12-15T15:48:11.008Z&quot;

},

&quot;body&quot;: [{

&quot;from&quot;: &quot;ABCDE&quot;,

&quot;to&quot;: &quot;IOUYQ&quot;,

&quot;fromdate&quot;: &quot;&quot;,

&quot;todate&quot;: &quot;&quot;,

&quot;tax&quot;: {

&quot;rate&quot;: 456

},

&quot;services&quot;: {

&quot;voice&quot;: {

&quot;MOC&quot;: {

&quot;local&quot;: {

&quot;in&quot;: 8192.25,

&quot;out&quot;: 8309.07

},

&quot;backHome&quot;: {

&quot;in&quot;: 278.56,

&quot;out&quot;: 83.00

},

&quot;premium&quot;: {

&quot;in&quot;: 92.78,

&quot;out&quot;: 309.00

},

&quot;EU&quot;: {

&quot;in&quot;: 4.11,

&quot;out&quot;: 1.02

},

&quot;EEA&quot;: {

&quot;in&quot;: 6.34,

&quot;out&quot;: 3.02

},

&quot;ROW&quot;: {

&quot;in&quot;: 34.11,

&quot;out&quot;: 0.00

},

&quot;inzones&quot;: [{

&quot;name&quot;: &quot;NorthAfrica&quot;,

&quot;value&quot;: 67.00

},

{

&quot;name&quot;: &quot;Asia&quot;,

&quot;value&quot;: 84.02

}

],

&quot;outzones&quot;: [{

&quot;name&quot;: &quot;NorthAmerica&quot;,

&quot;value&quot;: 12.48

},

{

&quot;name&quot;: &quot;SouthAmerica&quot;,

&quot;value&quot;: 3.63

}

],

&quot;adjusted&quot;: 37.95

},

&quot;MTC&quot;: {

&quot;in&quot;: 2918.56,

&quot;out&quot;: 89.49,

&quot;adjusted&quot;: 2829.07

}

},

&quot;SMS&quot;: {

&quot;MO&quot;: {

&quot;in&quot;: 254.67,

&quot;out&quot;: 342.09,

&quot;adjusted&quot;: -87.42

},

&quot;MT&quot;: {

&quot;in&quot;: 0.00,

&quot;out&quot;: 0.00,

&quot;adjusted&quot;: 0.00

}

},

&quot;data&quot;: {

&quot;GPRS&quot;: {

&quot;in&quot;: 967.00,

&quot;out&quot;: 534.67,

&quot;adjusted&quot;: 432.33

},

&quot;M2M&quot;: {

&quot;in&quot;: 0.00,

&quot;out&quot;: 2.11,

&quot;adjusted&quot;: -2.11

},

&quot;M-IoT&quot;: {

&quot;NB&quot;: {

&quot;in&quot;: 5.65,

&quot;out&quot;: 0.0

},

&quot;LTE-M&quot;: {

&quot;in&quot;: 4.23,

&quot;out&quot;: 0.0

},

&quot;adjusted&quot;: 9.88

},

&quot;IMS&quot;: {

&quot;VoLTE&quot;: {

&quot;in&quot;: 7834.98,

&quot;out&quot;: 1243.67

},

&quot;ViLTE&quot;: {

&quot;in&quot;: 4.34,

&quot;out&quot;: 2.65

},

&quot;signalling&quot;: {

&quot;in&quot;: 0.00,

&quot;out&quot;: 0.00

},

&quot;adjusted&quot;: 6593.00

}

}

}

},

{

&quot;from&quot;: &quot;ABCDE&quot;,

&quot;to&quot;: &quot;IOUYQ&quot;,

&quot;fromdate&quot;: &quot;&quot;,

&quot;todate&quot;: &quot;&quot;,

...

}

]

}