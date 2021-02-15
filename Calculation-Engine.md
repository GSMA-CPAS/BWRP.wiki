# Calculation Engine
## API
The Calculation Engine module provides an API to request calculation of a discount agreements for given usage data.
The result is the deal value that can be used for settlements

POST http://<ip address>:8080/calculate

### API request body
The API requires discount agreement information and usage data

Example:
```
{   
  "discounts":{
    "HOME":{
      "serviceGroups":[
      {
        "homeTadigs":["HOR1"],
        "visitorTadigs":["HOR2"],
        "services":[
        {
          "service" : "SMSMO",
          "usagePricing": 
          {
            "ratingPlan": {
              "rate": {
                "thresholds": [
                {
                  "start": 0,
                  "linearPrice":5
                },
                {
                  "start": 1500,
                  "linearPrice":3
                }]
              }
            }
          }
        },
        {
          "service" : "MOC",
          "usagePricing": {
            "ratingPlan": {
              "rate": {
                "thresholds": [
                {
                  "start": 0,
                  "fixedPrice":1500
                }]
              }
            }
          }
        },
        {
          "service" : "VOLTE",
          "usagePricing": 
          {
            "ratingPlan": 
            {
              "balancedRate": 
              {
                "value": 10
              },
              "unbalancedRate": {
                "value": 20
              }
            }
          }
        },
        {
          "service" : "MOC EU",
          "usagePricing": {
            "ratingPlan": {
              "rate": {
                "linearPrice": 12
              }
            }
          }
        }]
      }]
    },
    "VISITOR": {
      "serviceGroups":[
      {
       "homeTadigs":["HOR2"],
       "visitorTadigs":["HOR1"],
       "services":[
       { 
         "service" : "SMSMO",
         "usagePricing": {
           "ratingPlan": {
             "rate": {
               "thresholds": [
               {
                "start": 0,
                "fixedPrice":5000
               }]
             }
           }
         }
       },
       {
         "service" : "MOC",
         "usagePricing": {
           "ratingPlan": {
             "rate": {
               "thresholds": [
               {
                 "start": 0,
                 "fixedPrice":3000
               }]
             }
           }
         }
       },
       {
         "service" : "VOLTE",
         "usagePricing": {
           "ratingPlan": {
             "balancedRate": {
               "value": 10
             },
             "unbalancedRate": {
               "value": 20
             }
           }
         }
       },
       {
         "service" : "MOC EU",
         "usagePricing": {
           "ratingPlan": {
             "rate": {
               "linearPrice": 15
             }
           }
         }
       }]
     }]
   }
  },
  "usage":[
  {
    "service": "SMSMO", 
    "volume": 3000,
    "charge": 1007,
    "homeTadig": "HOR1",
    "visitorTadig": "HOR2"
   },
   {
     "service": "MOC", 
     "volume": 2000,
     "charge": 1005,
     "homeTadig": "HOR2",
     "visitorTadig": "HOR1" 
   },
   {
     "service": "MOC",
     "volume": 5000, 
     "charge": 3003,
     "homeTadig": "HOR1",
     "visitorTadig": "HOR2"
   },
   {
     "service": "VOLTE",
     "volume": 3000,
     "charge": 1000,
     "homeTadig": "HOR1",
     "visitorTadig": "HOR2"
   },
   {
     "service": "VOLTE",
     "volume": 2000,
     "charge": 800,
     "homeTadig": "HOR2",
     "visitorTadig": "HOR1"
   },
   {
     "service": "MOC EU",
     "volume": 6000,
     "charge": 800,
     "homeTadig": "HOR1",
     "visitorTadig": "HOR2"
   },
   {
     "service": "MOC EU",
     "volume": 4000,
     "charge": 800,
     "homeTadig": "HOR2",
     "visitorTadig": "HOR1"
   }]
}
```
### API response

{
    "intermediateResults": [
        {
            "service": "SMSMO",
            "homeTadigs": [
                "HOR1"
            ],
            "visitorTadigs": [
                "HOR2"
            ],
            "dealValue": 12000
        },
        {
            "service": "MOC",
            "homeTadigs": [
                "HOR1"
            ],
            "visitorTadigs": [
                "HOR2"
            ],
            "dealValue": 1500
        },
        {
            "service": "VOLTE",
            "homeTadigs": [
                "HOR1"
            ],
            "visitorTadigs": [
                "HOR2"
            ],
            "dealValue": 40000
        },
        {
            "service": "MOC EU",
            "homeTadigs": [
                "HOR1"
            ],
            "visitorTadigs": [
                "HOR2"
            ],
            "dealValue": 72000
        },
        {
            "service": "SMSMO",
            "homeTadigs": [
                "HOR2"
            ],
            "visitorTadigs": [
                "HOR1"
            ],
            "dealValue": 0
        },
        {
            "service": "MOC",
            "homeTadigs": [
                "HOR2"
            ],
            "visitorTadigs": [
                "HOR1"
            ],
            "dealValue": 3000
        },
        {
            "service": "VOLTE",
            "homeTadigs": [
                "HOR2"
            ],
            "visitorTadigs": [
                "HOR1"
            ],
            "dealValue": 20000
        },
        {
            "service": "MOC EU",
            "homeTadigs": [
                "HOR2"
            ],
            "visitorTadigs": [
                "HOR1"
            ],
            "dealValue": 60000
        }
    ]
}


## Engine
The calculation engine is a library that given a **Usage Data** and a **Contract** calculates the total deal value and
also returns the intermediate results of every service.

The following picture is a general overview of the calculation engine.

[[images/CalculationEngine.png]]



# Charging Models

A charging model defines the specific calculation that is carried out on a service. 

## Charging plan

A charging plan is list of tiers/threshold and a formula in the form of `FP + LP * Volume`. The total charge is the sum over
these tiers. For every tier the volume can be calculate as follow. `V = max(0, min((VI-X1), X2-X1))` Where `X1` and `X2` are from and to
and `VI` is the input volume. If To is INF then X2 = int64.max