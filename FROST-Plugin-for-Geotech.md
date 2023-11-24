# A short intro to the OGC SensorThingsAPI data model

For those who are not (yet) familiar with the data model from the OGC SensorThingsAPI, please visit: [Introduction to SensorThingsAPI data model](Introduction-to-SensorThingsAPI-data-model).


# Extending STA for Geotech

Thanks to the DataStream concept, that is part of the core STA data model, STA is very suited for use cases where repeated observations and measurements are made. The support for time series is native and is the essence of STA. When it comes to address measurements along a trajectory, one can see it as very close to a time series, except the variable is space and not time.

In practice, measurements along a trajectory are a time series because the results are obtained one after the other. The difference here is that the time parameter is are not recorded or taken into account and the location parameter is preferred to identify each measurement.


## Extended data model

To improve the support for boreholes, the core sensorthings data model has been extended. The conceptual background of this extension is explained in the page [STA Borehole Model](https://github.com/opengeospatial/Geotech/wiki/STA-Borehole-Model). This data model extension has been implemented as a FROST-Server plugin, together with a security extension that allows fine-grained access control to borehole data:
![image](https://raw.githubusercontent.com/hylkevds/FROST-Server.Plugin.GeoTech/main/Datamodel-SensorThingsApi-GeoTech.drawio.png)
The image above shows the core STA data model in blue, with the GeoTech data model extension in green and the security extension in yellow.


## How should I map my geotech data to the STA data model?

**Test (geotechnical in-situ)**

Act (Sensor) carried out as part of a (Project)

Associated with a borehole (BhCollarThing) that follows a trajectory (BhTrajectoryThing)

**Observation / observation group**

Obtained during a test (Sensor)

One or more parameter value(s) (ObservedProperty) measured at a given location (FeatureOfInterest)

These given locations are defined by sampling (BhSampling) along the trajectory (BhTrajectoryThing)


## Which geotech data were considered?

This implementation is for delivering observations & measurements (aka Book A data. See: https://github.com/opengeospatial/Geotech/wiki/Book-A-organization-and-components for more details).

The study mainly focused on in-situ tests, including:
- Cone Penetration Test (CPT),
- Standard Penetration Test (SPT),
- Menard Pressuremeter Test.

It also addresses laborartory tests, including discussions about:
- Aterberg limit test.

## Can I test / download it?

The FROST GeoTech plugin can be found at the [FROST GeoTech Plugin](https://github.com/hylkevds/FROST-Server.Plugin.GeoTech/) GitHub page. The plugin can be used as a docker image. An [example DockerCompse file](https://github.com/hylkevds/FROST-Server.Plugin.GeoTech/blob/main/scripts/docker-compose.yaml) is provided with the plugin.

## Entity creation order

Since some entities in the data model require other entities, like the Datastream requiring a Thing, there is a certain order in which these entities should be created. The general order is:
1. FeatureType (re-used often)
1. ObservedProperty (re-used often)
1. BhCollarThing + Location
1. BhTrajectoryThing + Location
1. BhSampler + BhSamplingProcedure (if present)
1. BhSampling
1. BhFeatureOfInterest
1. BhPreparationProcedure (if present)
1. BhPreparationStep (if present)
1. Sensor
1. Datastream
1. Observation

There are some things to take into account when populating the data model:
- The FeatureTypes and ObservedProperties are re-used often, and should only be created once per server.
- Things and FeaturesOfInterest are not directly created in the GeoTech data model extension. These entities are automatically populated from the BhCollarThing, BhTrajectoryThing and BhFeatureOfInterest.
- A Datastream is linked to either a BhCollarThing or a BhTrajectoryThing, but not to both.
- When creating an Observation, the id of the BhFeatureOfInterest should be given as FeatureOfInterest, otherwise FROST will try to generate a FeatureOfInterest, and fail. For example:
  ```
  {
    "phenomenonTime": "2017-12-31T23:00:00.000Z/2018-01-01T00:00:00.000Z",
    "result": 12.6,
    "Datastream": {
        "@iot.id": 42
    },
    "FeatureOfInterest": {
        "@iot.id": 99
    }
  }
  ```
