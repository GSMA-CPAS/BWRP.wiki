# Below is the proposed JSON model for the contract for the current version

The model is in pseudocode similar to Typescript notation.

## Standard model
This model is the model submitted by the contract creation UI to the common adapter, and is the standard "interchange" format when communicating contracts between operators. It is not the model used internally by the UI to store the contract as its being created, and its not the model you get when "export" or "import"ing directly in the UI, that model is the "UI Model" below.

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
                                        includedInCommitment: Boolean,
					usagePricing?: {
						unit: UnitCode,
						ratingPlan: {
							kind: RatingPlanKind,
							rate: {
								thresholds?: [
									{
										start: Decimal,
										fixedPrice: Decimal,
										linearPrice: Decimal,
									}
								],
                                                                fixedPrice?: Decimal,
                                                                linearPrice?: Decimal,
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

Example model instance:
```
{
   "body":{
      "version":"gsma-bwr-roaming-v1",
      "metadata":{
         "name":"Contract Name",
         "type":"Normal",
         "authors":"Hello,Goodbye"
      },
      "discounts":{
         "DTAG":{
            "condition":{
               "kind":"Unconditional"
            },
            "serviceGroups":[
               {
                  "services":[
                     {
                        "service":"MOC Back Home",
                        "includedInCommitment":false,
                        "usagePricing":{
                           "unit":"XXX",
                           "ratingPlan":{
                              "kind":"Normal",
                              "rate":{
                                 "thresholds":[
                                    {
                                       "start":"0",
                                       "fixedPrice":"124",
                                       "linearPrice":"124"
                                    },
                                    {
                                       "start":"125",
                                       "fixedPrice":"125",
                                       "linearPrice":"125"
                                    }
                                 ]
                              }
                           }
                        }
                     }
                  ],
                  "homeTadigs":[
                     "ABC",
                     "DEF",
                     "GEH"
                  ],
                  "visitorTadigs":[
                     "HIJ",
                     "JLK"
                  ]
               }
            ]
         },
         "TMUS":{
            "condition":{
               "kind":"Contract Revenue Commitment"
            },
            "serviceGroups":[
               {
                  "services":[
                     {
                        "service":"M2M",
                        "includedInCommitment":true,
                        "usagePricing":{
                           "unit":"XXX",
                           "ratingPlan":{
                              "kind":"Balanced/Unbalanced",
                              "balancedRate":{
                                 "thresholds":[
                                    {
                                       "start":"0",
                                       "fixedPrice":"1243",
                                       "linearPrice":"124"
                                    }
                                 ]
                              },
                              "unbalancedRate":{
                                 "thresholds":[
                                    {
                                       "start":"0",
                                       "fixedPrice":"124",
                                       "linearPrice":"124"
                                    }
                                 ]
                              }
                           }
                        },
                        "accessPricing":{
                           "unit":"SSFASF",
                           "ratingPlan":{
                              "kind":"Normal",
                              "rate":{
                                 "thresholds":[
                                    {
                                       "start":"0",
                                       "fixedPrice":"123",
                                       "linearPrice":"123"
                                    }
                                 ]
                              }
                           }
                        }
                     }
                  ],
                  "homeTadigs":[
                     
                  ],
                  "visitorTadigs":[
                     
                  ]
               },
               {
                  "services":[
                     {
                        "service":"MTC",
                        "includedInCommitment":true,
                        "usagePricing":{
                           "unit":"asdg",
                           "ratingPlan":{
                              "kind":"Normal",
                              "rate":{
                                 "thresholds":[
                                    {
                                       "start":"0",
                                       "fixedPrice":"124",
                                       "linearPrice":"124"
                                    }
                                 ]
                              }
                           }
                        }
                     }
                  ],
                  "homeTadigs":[
                     "MNO"
                  ],
                  "visitorTadigs":[
                     
                  ]
               }
            ]
         }
      },
      "framework":{
         "term":{
            "end":"1905-07-13T03:00:00.300Z",
            "start":"1905-07-13T02:00:00.200Z"
         },
         "payment":{
            "taxesIncluded":true
         },
         "signers":{
            "DTAG":[
               {
                  "name":"asdf",
                  "role":"asdf"
               },
               {
                  "name":"gasdg",
                  "role":"asdg"
               }
            ],
            "TMUS":[
               {
                  "name":"asdf",
                  "role":"fdsa"
               }
            ]
         },
         "prolongation":12,
         "contractParties":[
            "DTAG",
            "TMUS"
         ],
         "partyInformation":{
            "DTAG":{
               "tadigGroups":{
                  
               },
               "contractCurrency":"EUR",
               "defaultTadigCodes":[
                  "ABC",
                  "DEF",
                  "GEH"
               ]
            },
            "TMUS":{
               "tadigGroups":{
                  
               },
               "contractCurrency":"JPY",
               "defaultTadigCodes":[
                  "HIJ",
                  "JLK",
                  "MNO"
               ]
            }
         }
      }
   },
   "header":{
      "msps":{
         "DTAG":{
            "minSignatures":2
         },
         "TMUS":{
            "minSignatures":2
         }
      },
      "type":"contract",
      "version":"1.0"
   }
}
```


## UI Model
This model is used internally by the UI to store the contract as its being created, and is the model you get when "export" or "import"ing directly in the UI. It is is not the model submitted by the contract creation UI to the common adapter, and is not the standard "interchange" format when communicating contracts between operators. The standard model is available above.

Example copy of UI model:
```
{
	   "step":3,
	   "partner":"TMUS",
	   "generalInformation":{
		  "name":"Contract Name",
		  "type":"Normal",
		  "startDate":"[native Date Wed Jan 01 2020 02:00:00 GMT+0200 (Israel Standard Time)]",
		  "endDate":"[native Date Sat Aug 01 2020 03:00:00 GMT+0300 (Israel Daylight Time)]",
		  "prolongationLength":12,
		  "taxesIncluded":true,
		  "authors":"Hello,Goodbye",
		  "userData":{
			 "currencyForAllDiscounts":"EUR",
			 "tadigCodes":{
				"codes":"ABC,DEF,GEH",
				"includeContractParty":true
			 }
		  },
		  "partnerData":{
			 "currencyForAllDiscounts":"JPY",
			 "tadigCodes":{
				"codes":"HIJ,JLK,MNO",
				"includeContractParty":true
			 }
		  }
	   },
	   "partnerData":{
		  "signatures":[
			 {
				"id":"signature-0",
				"name":"Person 2",
				"role":"Role 2"
			 }
		  ],
		  "discountModels":{
			 "condition":{
				"selectedConditionName":"Unconditional",
				"selectedCondition":null
			 },
			 "serviceGroups":[
				{
				   "homeTadigs":[
					  "MNO",
					  "JLK"
				   ],
				   "visitorTadigs":[
					  
				   ],
				   "chosenServices":[
					  {
						 "id":"service-0",
						 "name":"NB-IoT",
						 "rate":[
							{
							   "id":"tier-0",
							   "threshold":0,
							   "fixedPrice":"12",
							   "linearPrice":"412"
							}
						 ],
						 "unit":"Minutes",
						 "balancedRate":null,
						 "unbalancedRate":null,
						 "pricingModel":"Normal",
						 "accessPricingModel":"Normal",
						 "accessPricingUnit":"IMSI",
						 "accessPricingRate":[
							{
							   "id":"tier-0",
							   "threshold":0,
							   "fixedPrice":"13",
							   "linearPrice":"15"
							}
						 ]
					  }
				   ]
				}
			 ]
		  }
	   },
	   "userData":{
		  "signatures":[
			 {
				"id":"signature-0",
				"name":"Person 1",
				"role":"Role 1"
			 },
			 {
				"id":"signature-1",
				"name":"What?",
				"role":"Who?"
			 }
		  ],
		  "discountModels":{
			 "condition":{
				"selectedConditionName":"Contract Revenue Commitment",
				"selectedCondition":{
				   "includingTaxes":true,
				   "value":"15",
				   "currency":"CURR"
				}
			 },
			 "serviceGroups":[
				{
				   "homeTadigs":[
					  "ABC",
					  "DEF"
				   ],
				   "visitorTadigs":[
					  
				   ],
				   "chosenServices":[
					  {
						 "id":"service-0",
						 "name":"MOC Back Home",
						 "rate":[
							{
							   "id":"tier-0",
							   "threshold":0,
							   "fixedPrice":"16",
							   "linearPrice":"30"
							},
							{
							   "id":"tier-1",
							   "name":null,
							   "threshold":"1123",
							   "fixedPrice":"12",
							   "linearPrice":"124"
							}
						 ],
						 "unit":"Minutes",
						 "balancedRate":null,
						 "unbalancedRate":null,
						 "pricingModel":"Normal",
						 "accessPricingModel":"Not Charged",
						 "accessPricingUnit":null,
						 "accessPricingRate":null
					  },
					  {
						 "id":"service-1",
						 "name":"SMS MO",
						 "pricingModel":"Balanced/Unbalanced",
						 "unit":"SMS",
						 "balancedRate":[
							{
							   "id":"tier-0",
							   "threshold":0,
							   "fixedPrice":"16",
							   "linearPrice":"12"
							}
						 ],
						 "unbalancedRate":[
							{
							   "id":"tier-0",
							   "threshold":0,
							   "fixedPrice":"15",
							   "linearPrice":"17"
							}
						 ],
						 "accessPricingModel":"Not Charged"
					  }
				   ]
				},
				{
				   "homeTadigs":[
					  
				   ],
				   "visitorTadigs":[
					  "MNO"
				   ],
				   "chosenServices":[
					  {
						 "id":"service-0",
						 "name":"M2M",
						 "rate":[
							{
							   "id":"tier-0",
							   "threshold":0,
							   "fixedPrice":"15",
							   "linearPrice":"32"
							}
						 ],
						 "unit":"DATA",
						 "balancedRate":null,
						 "unbalancedRate":null,
						 "pricingModel":"Normal",
						 "accessPricingModel":"Not Charged",
						 "accessPricingUnit":null,
						 "accessPricingRate":null
					  }
				   ]
				}
			 ]
		  }
	   }
	}
```

