# About implementation

Implementation is the state where concepts and ideas take a more concrete shape.

In data modeling, this means tools and technical solutions are provided in order to realize the conceptual model.

# STA for Geotech

GeotechIE identified the OGC SensorThingsAPI as relevant to deliver some geotechnical data.

As a reknown solution to expose observations & measurements on the web, it was decided to study this standard for the geotech observations.

## Which geotech data were considered?

This implementation is for delivering observations & measurements (aka Book A data. See: https://github.com/opengeospatial/Geotech/wiki/Book-A-organization-and-components for more details).

The study mainly focused on in-situ tests, including:
- Cone Penetration Test (CPT),
- Standard Penetration Test (SPT),
- Menard Pressuremeter Test.

It also addresses laborartory tests, including discussions about:
- Aterberg limit test.

## How should I map my geotech data to the STA data model?

### SensorThingsAPI data model versus O&M data model



### Finally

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

## Can I test / download it?

Yes: https://github.com/hylkevds/FROST-Server.Plugin.GeoTech/

## Where can I find a data model diagram about this implementation?

https://github.com/hylkevds/FROST-Server.Plugin.GeoTech/blob/main/Datamodel-SensorThingsApi-GeoTech.drawio.png






