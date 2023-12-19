# What is a CPT?



# Exposing CPT with the FROST Geotech Plugin

### Sensor

### ObservedProperty and DataStream

### BhCollarThing and BhTrajectory

### BhSampling and BhFeatureOfInterest

### Observation and result


# Instance diagram

In the first diagram, we see a set of three Datastreams and Observations on a single Sounding Point FoI sampled from a BoreholeTrajectory, with the following ObservedProperties:
- tip_resistance
- sleeve_friction
- pore_water_pressure_u2

![cpt](https://github.com/opengeospatial/Geotech/assets/17067226/922859b3-607b-4bcf-8464-a5f42b160e40)

In the second diagram, we have added an additional sounding point (the next one in the depth series). This entails adding a new BH_Sampling and BH_FoI in addition to the three new Observations. These additions are shown in grey to distinguish them from the objects already displayed in the simpler diagram above.

![CPT 2 Obs](https://github.com/opengeospatial/Geotech/assets/11915304/517cb8ff-755a-4430-970c-696f0f7b06fa)
