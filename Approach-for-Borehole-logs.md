# What is a borehole log?
A borehole log is a record detailing the in-situ conditions and aspects of geotechnical exploration activities associated with the drilling and sampling of a borehole. It is typically presented as a graphical representation of the data collected from the hole along with properties typically associated with the borehole itself (eg. name, location) as well as it's construction. 

# What data are presented on geotechnical borehole logs?
The kinds of information presented on geotechnical borehole logs varies greatly, but most typically includes descriptions of the materials encountered in the borehole with depth (lithologic descriptions, perhaps including geological units encountered), location and identification of any material samples collected, and summary results of any tests performed in the borehole or on the samples. These can be seen in the following example of a typical geotechnical borehole log produced for a landslide investigation by the Ohio Department of Transportation (ODOT):
![ODOT Borehole Log](https://github.com/opengeospatial/Geotech/assets/26747679/5c246338-4a49-4c3a-a65d-01a015f4e9d6)
Note the following information contained on this log:
1. * Name, number and type of the project for which the borehole was drilled (eg. Project, PID, Type)
2. * Beginning and end date for the drilling (Start, End)
3. * Driller, Operator, Sampling Firm and Logger 
4. * Drilling and Sampling methods (Drilling Method, Sampling Method)
5. * Drilling and Sampling equipment and associated metadata (Drill Rig, Hammer, Calibration Date, Energy Ratio)
6. * Location data (Station/Offset, Alignment, Elevation, Lat/Long)
7. * Borehole ID (Exploration ID)
8. * Depth-interval defined material descriptions, including lithology and physical properties
9. * Depth-specific remarks (notes) taken during drilling that note drilling or sampling conditions or changes in material properties
10. * A graphic column illustrating the depth-interval defined primary lithology (eg, Sandy Silt, Shale)
11. * A graphic column illustrating depth-interval defined geologic units encountered (eg. Dunkard Group)
12. * Sample identifiers with their locations down hole, and recovery percentages (Sample ID, Rec columns)
13. * Results from the following tests on the samples: a) compressive strength from hand penetrometer (HP column), b) particle size gradation (Gradation columns), c) Atterberg Limits (Atterberg column, LL=liquid limit, PL=plastic limit, PI=plasticity index), d) natural water content
14. * Soil classification of samples above 21 ft depth (ODOT Class (GI) column). This is a modified AASHTO classification assigned based on results of the particle size and Atterberg limits tests.
15. * A graphic column illustrating the depth interval defined materials used to backfill the hole (in this case a bentonite/cement slurry).

# Application to the STA model

### Sensor

### ObservedProperty and DataStream

### BhCollarThing and BhTrajectory

### BhSampling and BhFeatureOfInterest

### Observation and result
