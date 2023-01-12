# What is a MaterialSample?

A MaterialSample is a physical, tangible Sample.

# Realizations

|Data model|Concept name|Definition|
|-|-|-|
|OGC OMS|MaterialSample|A MaterialSample is a physical, tangible Sample.|
|[IFC](Conceptual-model#bsi-ifc-tunnel-proposal)|MaterialSample|Same as OGC GeoSciML|
|AGS|SAMP|SAMP includes information for both the sample and the sampling activity|
|DIGGS|Sample|A material sample, either solid, fluid, or gas that is obtained as a result of a sampling activity, for the purpose of observation and/or testing. This is a concrete representation of AbstractSample, which serves as the head of a substitution group for this and other sample specialties.|
|DIGGS|TrialGroutBatch|A specialization of Sample that also contains properties describing the characteristics of a batch of grout developed for testing to determine a grout design mix.|
|DIGGS|GroutBatch|A specialization of Sample that contains properties describing the characteristics of a batch of grout used for production purposes. This object must reference a DesignGroutMix object defined within the GroutingProgram feature.|
|DIGGS|AbstractSpecimen|AbstractSpecimen serves as the head of a substitution group for specimen specializations based on state or type: eg. soil, liquid, gas, rock. A specimen derives from one or more samples, is created as part of a test procedure, and exists only in the context of the test procedure that creates it.|
|DIGGS|GroutSpecimen|A specialization of a specimen that describes the physical conditions of a grout or concrete sample subjected to testing.|
|DIGGS|FluidSpecimen|A specialization of a specimen that describes the physical conditions of a fluid sample or samples subjected to testing.|
|DIGGS|RockSpecimen|A specialization of a specimen that describes the physical conditions of a rock sample or samples subjected to testing.|
|DIGGS|SoilSpecimen|A specialization of a specimen that describes the physical conditions of a soil sample or samples subjected to testing.|
# Properties
# FAQ
## What about Specimen?

In geotechnics, a distinction may appear between the MaterialSample collected on the field and another MaterialSample made from it by sub-sampling.
The first one is often called Sample, while the second(s) is/are often called Specimen(s).

Here in this conceptual model, the term MaterialSample is generic and can be used for both. Attributes can be used to explain the lineage between two (or more) MaterialSample.

Standards like DIGGS yet propose an explicit terminology.

## What about Sampling?

The sampling activity can be described with https://github.com/opengeospatial/Geotech/wiki/Sampling

## GitHub issue
https://github.com/opengeospatial/Geotech/issues/11