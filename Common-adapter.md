The **Common-Adapter** is part of the "**Atomic Setup**", where it provides the Minimal required Common REST API to interface with the MVP
*(this is also referered as the Layer {2.5})*

It will abstract all the Complexity of Document Exchange and Signature Exchange into miningful "RESTful" Object.

The Concept Is as below.
Everything Starts With a "**\<Contract\>**" Object.
Within the "**\<Contract\>**" Object,
you will have 
- "**\<Signature\>**" Object,
- "**\<Usage\>**" Object,
- "**\<Settlement\>**" Object,
- "**\<History\>**" Object,
All of the "sub object" are accessable via RESTFUL Path.

A Basic Simple End-to-End Operation will be as Below. From,
1. Create Contract
2. Sending Contract
3. Signing Contract
4. Adding Usage
5. Sending Usage
6. Generate Settlement

[[images/Common-Adapetr-Flow.png]]
