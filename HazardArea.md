# What is an HazardArea?

Discrete spatial objects representing a natural hazard.

# Realizations

|Data model|Concept name|Definition|
|-|-|-|
|OGC / INSPIRE Theme III: Natural Risk Zones|Hazard Area|Discrete spatial objects representing a natural hazard.|
|[IFC](Conceptual-model#bsi-ifc-tunnel-proposal)|HazardArea|Same as OGC INSPIRE Natural Risk Zone|

# Properties

| PropertyName          | Definition                                                                                                                                                                                                                             |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HazardType            | A generic classification and a specific classification of the type of hazard.                                                                                                                                                          |
| LikelihoodOfOccurence | Likelihood is a general concept relating to the chance of an event occuring.                                                                                                                                                           |
| LevelOfIntensity      | An expression of the magnitude or the intensity of a phenomenon.                                                                                                                                                                       |
| validityPeriod        | Future finite time frame where the hazard applies                                                                                                                                                                                      |
| DeterminationMethod   | Different ways to delineate the perimeter of a hazard                                                                                                                                                                                  |
| HazardLevel           | The hazard level (red-blue-yellow = high-medium-low or just red and yellow) is a function of likelihood and intensity and represents the degree of threat/hazard to humans, animals and material assets posed by a certain hazard type |


# Existing codelist for HazardType

|Source|Type|Link|Definition|
|-|-|-|-|
|INSPIRE|Codelist|https://inspire.ec.europa.eu/codelist/NaturalHazardCategoryValue|A generic classification of types of natural hazards.|

# FAQ

## GitHub issue
https://github.com/opengeospatial/Geotech/issues/43