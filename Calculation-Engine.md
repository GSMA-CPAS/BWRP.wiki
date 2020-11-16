# Calculation Engine
## Contract structure proposal.
The following is a proposal of the contract as a JSON document. The fields displayed here are those needed by the engine to run.
This could mean that things like human-readable names etc.. need to be added to this structure, but it is not needed by the engine to do it's work.

```
{
  "contract": {
    "parts": [
      {
        "operators": [
          "BELMO",
          "FRF1",
          "ESPRT"
        ],
        "condition": {},
        "models": [
          {
            "service": "SMS",
            "ratingplan": {
              "unit": "MB",
              "plan": [
                {
                  "from": "0",
                  "to": "1500",
                  "fixed": "0",
                  "linear": "2"
                }
              ]
            }
          }
        ]
      }
    ]
  }
}
```

## Engine
The calculation engine is a library that given a **Usage Data** and a **Contract** calculates the total deal value and
also returns the intermediate results of every service.

The following picture is a general overview of the calculation engine.

[[images/CalculationEngine.png]]



# Charging Models

A charging model defines the specific calculation that is carried out on a service. Every model implements the interface **IChargingCalculator**. Every calculation results in an intermediateresult.

## Flat IOT