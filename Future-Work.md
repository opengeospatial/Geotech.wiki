# Plans for Future Work
"Paths are made by walking" - Franz Kafka

## Endorsement of the proposed extensions by the differents SWGs

## JSON-LD Context for properties

Adding JSON-LD features to the SensorThings API has been a feature request for a long time, but making the entire API compatible with JSON-LD is not likely to happen very soon. A possible intermediate approach may be to add a JSON-LD context to the properties of each entity type. This won't make the entire response JSON-LD compatible, but may help with interpreting the free-form properties objects available in the SensorThings API.


## Thing vs. FeatureOfInterest

In this edition of the GeoTech IE (assuming there will be more) borehole collars and trajectories are mapped to Things, while all samples are mapped to FeatureOfInterest. Although this split works, it is not ideal, and thus in the WaterQuality IE an experiment is being done with mapping all domain features into the FeatureOfInterest entity type, together with a new FeatureType entity type. This moves slightly further away from the STA core model, but results in a cleaner model and is currently considered as a basis for the SensorThings API version 2.0.

The Sampling, Sampler, SamplingProcedure, PreparationStep and PreparationProcedure entity types from this GeoTechIE have been taken up and improved by the WaterQualityIE, and are very likely to also be adopted as standard extensions to the SensorThings API v2.0.

The many extra self-relations that were added to many entities (RelatedBhCollarThings, RelatedDatastreams, RelatedObservations and RelatedFeatures) have also been improved upon in the WaterQualityIE and will most likely also be added as a standard extension to version 2 of the SensorThings API.

## GeoSciML
Needs an update

## Ground Water ML
???
## Geophysics

## Profiles and 2D sections

Trial pit, trench walls

## 3D subsurface models

## Semantic transposition
Approach for providing geometry & number, simple views on STA data

## Simple import options for complex models

## Visualization options for results