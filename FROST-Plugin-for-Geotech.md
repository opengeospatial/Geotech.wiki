# A short intro to the OGC SensorThingsAPI data model

For those who are not (yet) familiar with the data model from the OGC SensorThingsAPI, please visit: https://github.com/opengeospatial/Geotech/wiki/Introduction_to_SensorThingsAPI_data_model for a brief introduction.


# Extending STA for Geotech

As you can see on the data model, thanks to the DataStream concept, STA suits pretty well use cases where repeated observations and measurements are made.

The support of timeseries is native and is the essence of STA. When it comes to address measurements along a trajectory, one can see it as very close to a timeserie, except the variable is space and not time.

In practice, measurements along a trajectory are a timeserie because the results are obtained one after the other. The difference here is that the time parameter is are not recorded or taken into account and the location parameter is prefered to identify each measurement.


## Extended data model

![image](https://github.com/opengeospatial/Geotech/assets/17067226/138676d1-8d9a-4694-92eb-c6e006092f79)



## How should I map my geotech data to the STA data model?

**Test (geotechnical in-situ)**

Act (Sensor) carried out as part of a (Project)

Associated with a borehole (BhCollarThing) that follows a trajectory (BhTrajectoryThing)

**Observation / observation group**

Obtained during a test (Sensor)

One or more parameter value(s) (ObservedProperty) measured at a given location (FeatureOfInterest)

These given locations are defined by sampling (BhSampling) along the trajectory (BhTrajectoryThing)


# FROST for Geotech: an implementation of STA for Geotech

## Which geotech data were considered?

This implementation is for delivering observations & measurements (aka Book A data. See: https://github.com/opengeospatial/Geotech/wiki/Book-A-organization-and-components for more details).

The study mainly focused on in-situ tests, including:
- Cone Penetration Test (CPT),
- Standard Penetration Test (SPT),
- Menard Pressuremeter Test.

It also addresses laborartory tests, including discussions about:
- Aterberg limit test.

## Can I test / download it?

Yes: https://github.com/hylkevds/FROST-Server.Plugin.GeoTech/

## Where can I find a data model diagram about this implementation?

https://github.com/hylkevds/FROST-Server.Plugin.GeoTech/blob/main/Datamodel-SensorThingsApi-GeoTech.drawio.png






