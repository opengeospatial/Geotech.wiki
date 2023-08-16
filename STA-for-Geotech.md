GeotechIE identified the OGC SensorThingsAPI as relevant to deliver some geotechnical data.

A study was made on how to map geotech data to the OGC SensorThingsAPI.

Several adjustements to OGC SensorThingsAPI were also proposed then an implementation was made.

# A short intro to OGC SensorThingsAPI

Here is a diagram showing the different classes from OGC SensorThings API Part 1: Sensing Version 1.1

![image](https://github.com/opengeospatial/Geotech/assets/17067226/8a4741ba-1a9f-4a8b-8385-c85f9edc3877)

For those who are familiar with ISO 19156 (aka OGC OMS), you will find those data models have a lot in common.

The main class to consider is the Observation that enables to declare the result that was obtained at a specific date, location, following a particular procedure. The ObservedProperty, Sensor, Thing and FeatureOfInterest enable to characterize those parameters.

The main difference with OMS rely in the fact that STA introduce the DataStream concept as a way to group observations that "come together".

This is very common with repeated measures like timeseries, or measurements made along a trajectory. The datastream enable to group those observations and avoid repeating parameters that remain unchanged like the Sensor or Observed Property.

Going further with a video: https://www.youtube.com/watch?v=bYDSgs2fKLk

Going further with the OGC Specs: https://docs.ogc.org/is/18-088/18-088.html 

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

## What is FROST?

The FRaunhofer Opensource SensorThings-Server (FROST) is an implementation of the [OGC SensorThings API](https://github.com/opengeospatial/sensorthings).

More details here: https://github.com/FraunhoferIOSB/FROST-Server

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






