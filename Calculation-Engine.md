# Calculation Engine

## General
The calculation engine module consists of a set of APIs and an engine package.  
Conversion takes place from the API model into the engine model.  

## Charging Models

A charging model defines the specific calculation that is carried out on a service. 

### Charging plan

A charging plan is either a ratingplan or a ratioplan.  
* A ratingplan is a list of tiers/threshold and a formula in the form of `FixedPrice + LinearPrice * Volume`. The total charge is the sum over these tiers. For every tier the volume can be calculate as follow. `V = max(0, min((VI-X1), X2-X1))` Where `X1` and `X2` are from and to and `VI` is the input volume. If To is INF then X2 = float64.max.  
* A ratioplan is used for balanced / unbalanced calculations, usage data for both inbound and outbound is required for this calculation to be successful. Both balanced and unbalanced are a set of tiers/threshold and use the same formula as for the ratingplan. The VI(balanced) = min(VH, VV), where VH is the home volume, and VV is the visitor volume. With this VI(balanced) the balanced rate is calculated. The unbalanced rate is calculated with VI(unbalanced) = max(0, HV-VI(balanced)) and VI(unbalanced) > 0.

### Roadmap

As of MVP-1, BWR supports charging models such as flat rate, tiers (incremental / back-to-first), etc.
Certain other charging models which were discussed, but were not part of MVP-1, are listed below:

* International calling tariff
  * This is similar to flat rate but focusses on international calls

* Threshold rate
  * Different rates are dependent on volumes. For example - Stepped rates/Incremental/Tiered charging model - Volumes rated differently at different tiers. For example - 0-10,000MB charged at 50 SDRs per MB && 10,001-25,000 charged at 25 SDRs per MB

* Traffic commitment
  * Roaming Partner commits to a certain level of traffic usage. Need to pay for committed traffic regardless of whether commitment met or not.

* Revenue commitment
  * Roaming Partner commits to a certain level of payment based on the ‘standard IOT’. RP commits to payment of 10,000 SDRs per month regardless of usage for a specific period

* Access charge/Network usage with or without bonus
  * Financial commitment per year that may be paid in installments. RP commits to a payment of 100,000 SDRs per year for unlimited usage

* Wholesale day pass/Fixed-charge/Count
  * One price per day/agreed period regardless of usage. It may be applied for a specific Event/Period E.g. Rugby World Cup

* Bill & Keep or Cost Cap
  * No payment made up to a certain value or flat rate up until an agreed value

* Sponsored
  * Sponsored Roaming is where one MNO manages roaming for another – could be network extension or an MNO hosting an MVNO

## API
The calculation engine module provides an API to request the calculation of a given discount agreement and usage data.
The result is the deal value per (sub)service that can be used for settlements.  

URL:  
POST http://localhost:XXXX/calculate (please replace localhost and XXXX port accordingly, the engine listens to port 8080 internally)  

There is also an API to get the status information of the calculation engine module, providing the version and md5hash of the executable.  
GET http://localhost:XXXX/status

**Important:**   
* In case a contract condition is set in the discount agreement, like Contract Revenue Commitment or Deal Revenue Commitment, and the **condition is not reached**, there is **no deal** and the calculation engine will **not provide a deal value**.  

* The calculation engine matches the service name in the discount agreement with the service name in the usage data. Therefore it is import that these match, e.g. in case the service in the discount agreement is SMSMO, it should also be SMSMO in the usage data, not SMS MO.  

* The calculation engine assumes that the currency used in the discount agreement is equal to the currency used in the usage data, no currency conversion is performed.  



### API request body
The API requires discount agreement information and usage data

Example:
```
{
   "discounts":{
      "ORLABMSP":{
         "condition":{
            "kind":"Unconditional"
         },
         "serviceGroups":[
            {
               "homeTadigs":[
                  "BELMO",
                  "FRAF1"
               ],
               "visitorTadigs":[
                  "NLDDT",
                  "DEUD1"
               ],
               "services":[
                  {
                     "service":"SMSMO",
                     "includedInCommitment":true,
                     "usagePricing":{
                        "ratingPlan":{
                           "rate":{
                              "thresholds":[
                                 {
                                    "start":0,
                                    "linearPrice":5
                                 },
                                 {
                                    "start":1500,
                                    "linearPrice":3
                                 }
                              ]
                           }
                        }
                     }
                  },
                  {
                     "service":"MOC International",
                     "usagePricing":{
                        "ratingPlan":{
                           "rate":{
                              "fixedPrice":1500
                           }
                        }
                     }
                  },
                  {
                     "service":"VOLTE",
                     "usagePricing":{
                        "ratingPlan":{
                           "balancedRate":{
                              "thresholds":[
                                 {
                                    "start":0,
                                    "linearPrice":15
                                 }
                              ]
                           },
                           "unbalancedRate":{
                              "thresholds":[
                                 {
                                    "start":0,
                                    "linearPrice":20,
                                    "fixedPrice":1000
                                 }
                              ]
                           }
                        }
                     }
                  },
                  {
                     "service":"MOC EU",
                     "usagePricing":{
                        "ratingPlan":{
                           "rate":{
                              "linearPrice":12
                           }
                        }
                     }
                  },
                  {
                     "service":"NB-IOT",
                     "accessPricing":{
                        "ratingPlan":{
                           "rate":{
                              "thresholds":[
                                 {
                                    "start":0,
                                    "linearPrice":12
                                 },
                                 {
                                    "start":1000,
                                    "linearPrice":5
                                 }
                              ]
                           }
                        }
                     }
                  }
               ]
            }
         ]
      },
      "DTLABMSP":{
         "condition":{
            "kind":"Unconditional"
         },
         "serviceGroups":[
            {
               "homeTadigs":[
                  "NLDDT",
                  "DEUD1"
               ],
               "visitorTadigs":[
                  "BELMO",
                  "FRAF1"
               ],
               "services":[
                  {
                     "service":"SMSMO",
                     "usagePricing":{
                        "ratingPlan":{
                           "rate":{
                              "thresholds":[
                                 {
                                    "start":0,
                                    "fixedPrice":5000
                                 }
                              ]
                           }
                        }
                     }
                  },
                  {
                     "service":"MOC International",
                     "usagePricing":{
                        "ratingPlan":{
                           "rate":{
                              "thresholds":[
                                 {
                                    "start":0,
                                    "fixedPrice":3000
                                 }
                              ]
                           }
                        }
                     }
                  },
                  {
                     "service":"VOLTE",
                     "usagePricing":{
                        "ratingPlan":{
                           "balancedRate":{
                              "thresholds":[
                                 {
                                    "start":0,
                                    "linearPrice":15
                                 }
                              ]
                           },
                           "unbalancedRate":{
                              "thresholds":[
                                 {
                                    "start":0,
                                    "linearPrice":20.5,
                                    "fixedPrice":1000
                                 }
                              ]
                           }
                        }
                     }
                  },
                  {
                     "service":"MOC EU",
                     "usagePricing":{
                        "ratingPlan":{
                           "rate":{
                              "thresholds":[
                                 {
                                    "start":0,
                                    "linearPrice":15
                                 }
                              ]
                           }
                        }
                     }
                  },
                  {
                     "service":"NB-IOT",
                     "accessPricing":{
                        "ratingPlan":{
                           "rate":{
                              "thresholds":[
                                 {
                                    "start":0,
                                    "linearPrice":12
                                 },
                                 {
                                    "start":500,
                                    "linearPrice":8
                                 }
                              ]
                           }
                        }
                     }
                  }
               ]
            }
         ]
      }
   },
   "usage":{
      "inbound":[
         {
            "service":"SMSMO",
            "usage":3000,
            "charges":1007,
            "taxes":15,
            "homeTadig":"FRAF1",
            "visitorTadig":"DEUD1"
         },
         {
            "service":"MOC International",
            "usage":5000,
            "charges":3003,
            "taxes":15,
            "homeTadig":"BELMO",
            "visitorTadig":"NLDDT"
         },
         {
            "service":"VOLTE",
            "usage":3000,
            "charges":1000,
            "taxes":10,
            "homeTadig":"FRAF1",
            "visitorTadig":"NLDDT"
         },
         {
            "service":"MOC EU",
            "usage":6000,
            "charges":900,
            "taxes":9,
            "homeTadig":"FRAF1",
            "visitorTadig":"NLDDT"
         },
         {
            "service":"NB-IOT",
            "usage":2000,
            "charges":600,
            "taxes":6,
            "homeTadig":"FRAF1",
            "visitorTadig":"NLDDT"
         }
      ],
      "outbound":[
         {
            "service":"SMSMO",
            "usage":3000.5,
            "charges":1007,
            "taxes":15,
            "homeTadig":"NLDDT",
            "visitorTadig":"BELMO"
         },
         {
            "service":"MOC International",
            "usage":2000,
            "charges":1005,
            "taxes":15,
            "homeTadig":"DEUD1",
            "visitorTadig":"BELMO"
         },
         {
            "service":"VOLTE",
            "usage":2000,
            "charges":800.5,
            "taxes":8,
            "homeTadig":"NLDDT",
            "visitorTadig":"FRAF1"
         },
         {
            "service":"MOC EU",
            "usage":4000,
            "charges":1200,
            "taxes":12,
            "homeTadig":"DEUD1",
            "visitorTadig":"BELMO"
         },
         {
            "service":"NB-IOT",
            "usage":3000,
            "charges":800,
            "taxes":8,
            "homeTadig":"DEUD1",
            "visitorTadig":"BELMO"
         }
      ]
   }
}
```
### API response
```
{
    "header": {
        "version": "0.0.1",
        "md5hash": "2a5e9d56757c85d3679d7416763783ee"
    },
    "intermediateResults": [
        {
            "service": "SMSMO",
            "homeTadigs": [
                "BELMO",
                "FRAF1"
            ],
            "visitorTadigs": [
                "NLDDT",
                "DEUD1"
            ],
            "dealValue": 12000,
            "usage": 3000,
            "type": "inbound"
        },
        {
            "service": "MOC International",
            "homeTadigs": [
                "BELMO",
                "FRAF1"
            ],
            "visitorTadigs": [
                "NLDDT",
                "DEUD1"
            ],
            "dealValue": 1500,
            "usage": 5000,
            "type": "inbound"
        },
        {
            "service": "VOLTE",
            "homeTadigs": [
                "BELMO",
                "FRAF1"
            ],
            "visitorTadigs": [
                "NLDDT",
                "DEUD1"
            ],
            "dealValue": 51000,
            "usage": 3000,
            "type": "inbound"
        },
        {
            "service": "MOC EU",
            "homeTadigs": [
                "BELMO",
                "FRAF1"
            ],
            "visitorTadigs": [
                "NLDDT",
                "DEUD1"
            ],
            "dealValue": 72000,
            "usage": 6000,
            "type": "inbound"
        },
        {
            "service": "NB-IOT",
            "homeTadigs": [
                "BELMO",
                "FRAF1"
            ],
            "visitorTadigs": [
                "NLDDT",
                "DEUD1"
            ],
            "dealValue": 17000,
            "usage": 2000,
            "type": "inbound"
        },
        {
            "service": "SMSMO",
            "homeTadigs": [
                "NLDDT",
                "DEUD1"
            ],
            "visitorTadigs": [
                "BELMO",
                "FRAF1"
            ],
            "dealValue": 5000,
            "usage": 3000.5,
            "type": "outbound"
        },
        {
            "service": "MOC International",
            "homeTadigs": [
                "NLDDT",
                "DEUD1"
            ],
            "visitorTadigs": [
                "BELMO",
                "FRAF1"
            ],
            "dealValue": 3000,
            "usage": 2000,
            "type": "outbound"
        },
        {
            "service": "VOLTE",
            "homeTadigs": [
                "NLDDT",
                "DEUD1"
            ],
            "visitorTadigs": [
                "BELMO",
                "FRAF1"
            ],
            "dealValue": 30000,
            "usage": 2000,
            "type": "outbound"
        },
        {
            "service": "MOC EU",
            "homeTadigs": [
                "NLDDT",
                "DEUD1"
            ],
            "visitorTadigs": [
                "BELMO",
                "FRAF1"
            ],
            "dealValue": 60000,
            "usage": 4000,
            "type": "outbound"
        },
        {
            "service": "NB-IOT",
            "homeTadigs": [
                "NLDDT",
                "DEUD1"
            ],
            "visitorTadigs": [
                "BELMO",
                "FRAF1"
            ],
            "dealValue": 26000,
            "usage": 3000,
            "type": "outbound"
        }
    ]
}
```

## Conversion
The API body is converted to the Engine contract model, usage data is aggregated by service and homeTadig/visitorTadig set.  

## Engine
The calculation engine is a library that gives a **Usage Data** and a **Contract** calculates the deal value of every service.  

**Important:**  
The usage data and discount agreement are linked through the homeTadig(s) and visitorTadig(s):  
Discount homeTadig <--> usage data record homeTadig  
Discount visitorTadig <---> usage data record visitorTadig  

The following picture is a general overview of the calculation engine.

[[https://github.com/GSMA-CPAS/BWRP-calculation-service/blob/main/pkg/engine/BWRP-calc-engine-diagram.png]]




