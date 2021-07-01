## General

List of open issues/new requirements that can be analyzed further.

### New Requirements ###

**1. Start timeline again.**

User shall have the option to continue the timeline after the settlement was generated for the first time. So after settlement you have at the end of the timeline you have a button again where you can upload new settlement reports, so start the process again. Of course previously uploaded reports and settlements stay in place.

**2. Add business logic to Accept and Reject buttons.**

User shall have the option to accept or reject the final settlement report. When accepting the settlement, it is the same as the signing process to officially change the status to completed by both partners.  Therefore, both parties must 'accept it' by initiating the signing process (in the back-end).

**3. Full multiple timeline support.**

For now we support multiple timelines i.e. you can generate settlements and discrepancies from any context defined by any contract, in other words from any UI timeline, but there is a constraint: if you have multiple timelines in multiple tabs within your web brower window then you could encounter a race condition which could cause some errors when doing settlement discrepancies.   
At usage discprency func. level there is no such constraint. 
This constraint can be (quite easily) removed using several approaches.

**4. 50:50 split.**

In MVP it’s not in focus, but we could work with thresholds (50:50 split if disputed amount is below threshold).
The system will help in the ‘automatic’ decision in the settlement where we will have the traffic and financial view 
(tolerance to be defined) Tolerance = 2% AND a maximum of 1000 €.

**5. Total revenue commitments shall be set.**

Revenue commitments section in general information tab of the discrepancy report should be completed with numbers, probably using values from the contract.

**6. Signature algorithms specified in the contract.**

Later on such specification can be used to negotiate (based e.g. on priorities) an algorithm that is accepted by both parties.

**7. IDs sent in URL of the discrepancy service shall be validated.**

The usage/settlement ID encoded in URL as the home ID must be validated if it is really home one. The same with partner.
Moreover, RESTful endpoints shall be idempotent, clients can make that same call i.e. with the same IDs repeatedly while producing the same result. In other words, making multiple identical requests has the same effect as making a single request.

**8. Faulty JSON block.**

Block can be incomplete, can have typos, etc.

**9. Settlement JSON to be updated.**

MOC services shall be specified using JSON array just like it is in case of Data services - this could allow for flexible addition of new MOC services.

**10. Handle corresponding zero calculations.**

What about the cases when we have some sub-services included in Usage JSONs but calculations for them included in (corresponding) settlement JSONs are all zeros? From technical point of view it is possible.

Example:
```
{
"service": "MTC",
"includedInCommitment": false,
"prevDefaultUnit": "Min",
"Unit": "Min"
"pricingModel": "Linear rate",
"rate": [
    {
    "id": "tier-0"
    "threshold": 0
    }
]
}
```

**11. Both Min and min units in usage field shall be supported.**

The usage field in a usage report.







