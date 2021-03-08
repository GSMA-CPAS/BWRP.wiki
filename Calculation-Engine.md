# Calculation Engine

## General
The calculation module consists of APIs and a engine package.  
Conversion takes place from the API model to the engine model.  

## API
The Calculation Engine module provides an API to request calculation of a discount agreements for given usage data.
The result is the deal value that can be used for settlements

POST http://localhost:XXXX/calculate (please replace localhost and XXXX port accordingly, the engine listens to port 8080 internally)  

There is also an API to get the status information of the Calculation engine module, providing the version and md5hash of the executable
GET http://localhost:XXXX/status

### API request body
The API requires discount agreement information and usage data

Example:
```
{
   "discounts":{
      "DTAG":{
         "condition":{
            "kind":"Unconditional"
         },
         "serviceGroups":[
            {
               "homeTadigs":[
                  "AAZOR",
                  "GRCPF"
               ],
               "visitorTadigs":[
                  "AAZVF",
                  "AAZTD"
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
                                    "start":"0",
                                    "linearPrice":"5"
                                 },
                                 {
                                    "start":"1500",
                                    "linearPrice":"3"
                                 }
                              ]
                           }
                        }
                     }
                  },
                  {
                     "service":"MOC",
                     "usagePricing":{
                        "ratingPlan":{
                           "rate":{
                              "thresholds":[
                                 {
                                    "start":"0",
                                    "fixedPrice":"1500"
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
                                    "start":"0",
                                    "linearPrice":"15"
                                 }
                              ]
                           },
                           "unbalancedRate":{
                              "thresholds":[
                                 {
                                    "start":"0",
                                    "linearPrice":"20",
                                    "fixedPrice":"1000"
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
                                    "start":"0",
                                    "linearPrice":"12"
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
      "TMUS":{
         "condition":{
            "kind":"Unconditional"
         },
         "serviceGroups":[
            {
               "homeTadigs":[
                  "AAZVF",
                  "AAZTD"
               ],
               "visitorTadigs":[
                  "AAZOR",
                  "GRCPF"
               ],
               "services":[
                  {
                     "service":"SMSMO",
                     "usagePricing":{
                        "ratingPlan":{
                           "rate":{
                              "thresholds":[
                                 {
                                    "start":"0",
                                    "fixedPrice":"5000"
                                 }
                              ]
                           }
                        }
                     }
                  },
                  {
                     "service":"MOC",
                     "usagePricing":{
                        "ratingPlan":{
                           "rate":{
                              "thresholds":[
                                 {
                                    "start":"0",
                                    "fixedPrice":"3000"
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
                                    "start":"0",
                                    "linearPrice":"15"
                                 }
                              ]
                           },
                           "unbalancedRate":{
                              "thresholds":[
                                 {
                                    "start":"0",
                                    "linearPrice":"20.5",
                                    "fixedPrice":"1000"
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
                                    "start":"0",
                                    "linearPrice":"15"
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
   "usage":[
      {
         "service":"SMSMO",
         "usage":"3000.5",
         "charges":"1007",
         "homeTadig":"AAZVF",
         "visitorTadig":"AAZOR"
      },
      {
         "service":"SMSMO",
         "usage":"3000",
         "charges":"1007",
         "homeTadig":"GRCPF",
         "visitorTadig":"AAZTD"
      },
      {
         "service":"MOC",
         "usage":"2000",
         "charges":"1005",
         "homeTadig":"AAZTD",
         "visitorTadig":"AAZOR"
      },
      {
         "service":"MOC",
         "usage":"5000",
         "charges":"3003",
         "homeTadig":"AAZOR",
         "visitorTadig":"AAZVF"
      },
      {
         "service":"VOLTE",
         "usage":"3000",
         "charges":"1000",
         "homeTadig":"GRCPF",
         "visitorTadig":"HOR2"
      },
      {
         "service":"VOLTE",
         "usage":"2000",
         "charges":"800",
         "homeTadig":"AAZVF",
         "visitorTadig":"GRCPF"
      },
      {
         "service":"MOC EU",
         "usage":"6000",
         "charges":"800",
         "homeTadig":"GRCPF",
         "visitorTadig":"AAZVF"
      },
      {
         "service":"MOC EU",
         "usage":"4000",
         "charges":"800",
         "homeTadig":"AAZTD",
         "visitorTadig":"AAZOR"
      }
   ]
}
```
### API response
```
{
    "intermediateResults": [
        {
            "service": "SMSMO",
            "homeTadigs": [
                "AAZOR",
                "GRCPF"
            ],
            "visitorTadigs": [
                "AAZVF",
                "AAZTD"
            ],
            "dealValue": "12000"
        },
        {
            "service": "MOC",
            "homeTadigs": [
                "AAZOR",
                "GRCPF"
            ],
            "visitorTadigs": [
                "AAZVF",
                "AAZTD"
            ],
            "dealValue": "1500"
        },
        {
            "service": "VOLTE",
            "homeTadigs": [
                "AAZOR",
                "GRCPF"
            ],
            "visitorTadigs": [
                "AAZVF",
                "AAZTD"
            ],
            "dealValue": "0"
        },
        {
            "service": "MOC EU",
            "homeTadigs": [
                "AAZOR",
                "GRCPF"
            ],
            "visitorTadigs": [
                "AAZVF",
                "AAZTD"
            ],
            "dealValue": "72000"
        },
        {
            "service": "SMSMO",
            "homeTadigs": [
                "AAZVF",
                "AAZTD"
            ],
            "visitorTadigs": [
                "AAZOR",
                "GRCPF"
            ],
            "dealValue": "5000"
        },
        {
            "service": "MOC",
            "homeTadigs": [
                "AAZVF",
                "AAZTD"
            ],
            "visitorTadigs": [
                "AAZOR",
                "GRCPF"
            ],
            "dealValue": "3000"
        },
        {
            "service": "VOLTE",
            "homeTadigs": [
                "AAZVF",
                "AAZTD"
            ],
            "visitorTadigs": [
                "AAZOR",
                "GRCPF"
            ],
            "dealValue": "42000"
        },
        {
            "service": "MOC EU",
            "homeTadigs": [
                "AAZVF",
                "AAZTD"
            ],
            "visitorTadigs": [
                "AAZOR",
                "GRCPF"
            ],
            "dealValue": "60000"
        }
    ]
}
```

## Conversion
The API body is converted to the Engine contract model, usage data is aggregated by service and homeTadig/visitorTadig set.  

## Engine
The calculation engine is a library that given a **Usage Data** and a **Contract** calculates the deal value of every service.

The following picture is a general overview of the calculation engine.

[[https://github.com/GSMA-CPAS/BWRP-calculation-service/blob/main/pkg/engine/BWRP-calc-engine-diagram.png]]



# Charging Models

A charging model defines the specific calculation that is carried out on a service. 

## Charging plan

A charging plan is list of tiers/threshold and a formula in the form of `FP + LP * Volume`. The total charge is the sum over
these tiers. For every tier the volume can be calculate as follow. `V = max(0, min((VI-X1), X2-X1))` Where `X1` and `X2` are from and to
and `VI` is the input volume. If To is INF then X2 = int64.max