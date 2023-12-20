# What is Sampling?

Sampling is an act applying a SamplingProcedure (https://github.com/opengeospatial/Geotech/wiki/SamplingProcedure) to create or transform one or more MaterialSamples (https://github.com/opengeospatial/Geotech/wiki/MaterialSample).

# What is a Sampling Procedure?

# Realizations

|Data model|Concept name|Definition|
|-|-|-|
|OGC OMS|Sampling|Sampling is an act applying a SamplingProcedure to create or transform one or more Sample(s).|
|AGS|SAMP|SAMP includes information for both the sample and the sampling activity|
|DIGGS|SamplingActivity|The action taken to obtain or produce material samples even if the activity fails to produce a sample (eg. a core run that produces no recovery). The activity type must be specified, and indicates if the produced sample(s) are a result of collection at a sampling feature, sub-sampling, aggregation of two or more samples, or a sample created as a test or blank sample. All samples must refer to a SamplingActivity feature. SamplingActivity is restricted to the collection or creation of a new material sample, or a subsampling or aggregation of existing collected or created samples. The activity of transforming a material sample into a specimen that is being tested is described in the preparationProcedure property of a specimen object that derives from an existing material sample.|


# Properties

# FAQ
