## General

List of new requirements that can be analyzed further.

### New Requirements ###

**1. Start timeline again.**

User shall have the option to continue the timeline after the settlement was generated for the first time. So after settlement you have at the end of the timeline you have a button again where you can upload new settlement reports, so start the process again. Of course previously uploaded reports and settlements stay in place.

**2. Add business logic to Accept and Reject buttons.**

User shall have the option to accept or reject the final settlement report. When accepting the settlement, it is the same as the signing process to officially change the status to completed by both partners.  Therefore, both parties must 'accept it' by initiating the signing process (in the back-end).

**3. Multiple timeline support.**

For now we support multiple contracts i.e. you can generate settlements and discrepancies from any context defined by any contract, in other words from any UI timeline, but there is a constraint: if you have multiple timelines in multiple tabs within your web brower window then you could encounter a race condition which could cause some errors when doing settlement discrepancies.   
At usage discprency func. level there is no such constraint.
This constraint can be removed using several approaches.

**4. 50:50 split.**

In MVP it’s not in focus, but we could work with thresholds (50:50 split if disputed amount is below threshold).
The system will help in the ‘automatic’ decision in the settlement where we will have the traffic and financial view 
(tolerance to be defined) Tolerance = 2% AND a maximum of 1000 €.

**5. Total revenue commitments shall be set.**

Revenue commitments section in general information tab of the discrepancy report should be completed with numbers, probably using values from the contract.

**6. Signature algorithms specified in the contract.**

Later on such specification can be used to negotiate (based e.g. on priorities) an algorithm that is accepted by both parties.








