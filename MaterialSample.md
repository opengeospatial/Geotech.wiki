# What is a MaterialSample?

A MaterialSample is a physical, tangible Sample.

# Realizations

|Data model|Concept name|Definition|
|-|-|-|
|OGC Observations Measurements and Samples|MaterialSample|A MaterialSample is a physical, tangible Sample.|
|IFC|MaterialSample|Same as OGC GeoSciML|
|AGS|SAMP|Sample Reference Information|
|DIGGS|Sample|A material sample, either solid, fluid, or gas, that results from a sampling activity for the purpose of observation and/or testing.|
|DIGGS|Specimen||

# Properties
# FAQ
## What about Specimen?

In geotechnics, a distinction may appear between the MaterialSample collected on the field and another MaterialSample made from it by sub-sampling.
The first one is generally called Sample, while the second(s) is/are called Specimen(s).

Here in this conceptual model, the term MaterialSample is generic and can be used for both conditions. Attributes can be used to explain the lineage between two (or more) MaterialSample.

Standards like DIGGS yet propose an explicit terminology.

## What about Sampling?

The sampling activity can be described with https://github.com/opengeospatial/Geotech/wiki/Sampling

## GitHub issue
https://github.com/opengeospatial/Geotech/issues/11