# What is a borehole log?
A borehole log is a record detailing the in-situ conditions and aspects of geotechnical exploration activities associated with the drilling and sampling of a borehole. It is typically a graphical representation of the data collected from various locations within the hole, along with properties associated with the borehole, its construction, and associated metadata. 

# What data are presented on geotechnical borehole logs?
The specific kinds of data presented on geotechnical borehole logs varies greatly depending on the application, but most typically include descriptions of the earth materials encountered in the borehole at locations along the borehole's trajectory (lithologic descriptions, perhaps including geological units encountered), location and identification of any material samples collected, summary results of any tests performed in the borehole or on the samples, and related information about the borehole as a whole (eg. name, location), construction/destruction information that may vary along its trajectory, installations, and other metadata.

The following example shows a portion of a representative geotechnical borehole log produced for a landslide investigation by the Ohio Department of Transportation (ODOT) and illustrates the types of imformation that may be included in such a log:
![alt-ODOT Borehole Log](https://github.com/opengeospatial/Geotech/assets/26747679/5c246338-4a49-4c3a-a65d-01a015f4e9d6)
From the log, we can see that the borehole was advanced by continuous Standard Penetration Test sampling to a depth of 21 feet, at which point the advancement method was switched to rotary drilling with continuous rock coring. Material descriptions and RQD results were made by visual inspection of samples recovered from the hole while it was being advanced, and other information resulted from laboratory testing of the recoverd samples. The log contains the following information:
1.  Name, number and type of the project for which the borehole was drilled (eg. Project, PID, Type)
2.  Beginning and end date for the drilling (Start, End)
3.  Driller, Operator, Sampling Firm and Logger 
4.  Drilling and Sampling methods (Drilling Method, Sampling Method)
5.  Drilling and Sampling equipment and associated metadata (Drill Rig, Hammer, Calibration Date, Energy Ratio)
6.  Location data (Station/Offset, Alignment, Elevation, Lat/Long)
7.  Borehole ID (Exploration ID)
8.  Depth-interval defined material descriptions, including lithology and physical properties
9.  Depth-specific remarks (notes) taken during drilling that note drilling or sampling conditions or changes in material properties
10.  A graphic column illustrating the depth-interval defined primary lithology (eg, Sandy Silt, Shale)
11.  A graphic column illustrating depth-interval defined geologic units encountered (eg. Dunkard Group)
12.  Sample identifiers with their locations down hole, and recovery percentages (Sample ID, Rec columns)
13.  Results from the following tests on the samples: a) compressive strength from hand penetrometer (HP column), b) particle size gradation (Gradation columns), c) Atterberg Limits (Atterberg column, LL=liquid limit, PL=plastic limit, PI=plasticity index), d) natural water content
14.  Soil classification of samples above 21 ft depth (ODOT Class (GI) column). This is a modified AASHTO classification assigned based on results of the particle size and Atterberg limits tests
15.  Drive set blow counts and N<sub>60</sub> result values from SPT tests (SPT/RQD column above 21 ft depth, N<sub>60</sub> column).
16.  RQD result from samples (SPT/RQD column below 21 ft) 
17.  A graphic column illustrating the depth interval defined materials used to backfill the hole (in this case a bentonite/cement slurry)

# Application to the STA model
As opposed to the approached of of STA for [CPT](https://github.com/opengeospatial/Geotech/wiki/Approach-for-CPT), [SPT](https://github.com/opengeospatial/Geotech/wiki/Approach-for-SPT) and Atterberg limits discussed elsewhere, a borehole log where the observations apply to a single sensor, a borehole log is a collection of many observations and sensors
1.  Properties and metadata that apply to entire borehole.
2.  Properties and metadata that apply only to points or segments of the borehole that pertain to construction/destruction activities or information that does not directly apply to the earth materials encountered.
3.  Observations about earth materials that occur while advancing the hole (in-situ observations
4.  Sampling activities that occur while advancing the hole
5.  Observations from laboratory tests on samples that occur ex-situ.  


### Sensor

### ObservedProperty and DataStream

### BhCollarThing and BhTrajectory

### BhSampling and BhFeatureOfInterest

### Observation and result
