# Calculation Engine
The calculation engine is a library that given a **Usage Data** and a **Contract** calculates the total deal value and
also returns the intermediate results of every service.

The following picture is a general overview of the calculation engine.

[[images/CalculationEngine.png]]



# Charging Models

A charging model defines the specific calculation that is carried out on a service. Every model implements the interface **IChargingCalculator**. Every calculation results in an intermediateresult.

## Flat IOT