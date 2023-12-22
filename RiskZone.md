# What is an RiskZone?

Discrete spatial objects representing a natural hazard.

# Realizations

|Data model|Concept name|Definition|
|-|-|-|
|OGC / INSPIRE Theme III: Natural Risk Zones|Hazard Area|Discrete spatial objects representing a natural hazard.|
|[IFC](Conceptual-model#bsi-ifc-tunnel-proposal)|GeotechTypicalSection|See|

Note : In IFC, Risks are infrastructructure (tunnel, bridge) focused and their expression is limited to the GeotechTypicalSection

# Properties

| PropertyName          | Definition                                                                                                                                                                                                                             |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HazardType            | A generic classification and a specific classification of the type of hazard.                                                                                                                                                          |
| LikelihoodOfOccurence | Likelihood is a general concept relating to the chance of an event occuring.                                                                                                                                                           |
| LevelOfIntensity      | An expression of the magnitude or the intensity of a phenomenon.                                                                                                                                                                       |
| validityPeriod        | Future finite time frame where the hazard applies                                                                                                                                                                                      |
| DeterminationMethod   | Different ways to delineate the perimeter of a hazard                                                                                                                                                                                  


# Existing codelist for HazardType

|Source|Type|Link|Definition|
|-|-|-|-|
|INSPIRE|Codelist|https://inspire.ec.europa.eu/codelist/NaturalHazardCategoryValue|A generic classification of types of natural hazards.|

# FAQ

## GitHub issue
https://github.com/opengeospatial/Geotech/issues/43