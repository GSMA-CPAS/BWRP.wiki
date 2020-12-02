# Below is the proposed JSON model for the contract for the current version

Missing: Examples (of both an instance and an example of a model in "UI JSON")

The model is in pseudocode similar to Typescript notation.

```
class Contract {
	version: "gsma-bwr-roaming-v1",
	
	metadata: {
		id: String,	
		name?: String,
		type?: String,	
		authors?: String,
	},
	
	framework: {
		contractParties: [PartyId],
		term: {
			start: DateTime,
			end: DateTime | undefined,
			prolongation: TimeSpan,
		},
		payment: {
			taxesIncluded: Boolean,	
		},
		signers: {
			[PartyId]: [
				{
					name: String,
					role: String
				}
			],
		},
		partyInformation: {
			[PartyId]: {
				contractCurrency: Currency,
				defaultTadigCodes: TadigCode[],
				tadigGroups: {
					[GroupCode]: {
						name: String,
						tadigs: TadigCode[],
					}
				},
				alsoContractParty: Boolean,
			}
		}
	},
	
	discounts: {
		[PartyId]: {
			condition: { 
				kind: ConditionKind,
				commitment?: {
					value: Decimal,
					currency: Currency,
					includingTaxes: Boolean
				}
			 },
			serviceGroups: [
				homeTadigs: (TadigCode | GroupCode)[]
				visiorTadigs: (TadigCode | GroupCode)[],
				services: [
					service: ServiceCode,
					usagePricing?: {
						unit: UnitCode,
						ratingPlan: {
							kind: RatingPlanKind,
							rate: {
								thresholds: [
									{
										start: Decimal,
										fixedPrice: Decimal,
										linearPrice: Decimal,
									}
								]
							},
							| (balancedRate, unbalancedRate)...
						}
					},
					accessPricing? :{
						// Same as usage pricing
					}
				]
			]
		}	
	}
  }
}
```