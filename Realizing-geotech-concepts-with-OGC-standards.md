# General mapping

These figures propose an overview of how the geotech concepts are proposed to be realized with existing ISO and OGC standards (with a blue border) but also IFC (with a red border).

Details about the mapping are then provided concept per concept.


### Model Typology

![Models](https://github.com/opengeospatial/Geotech/assets/17067226/c1ab282b-f13a-44ab-a1f3-56b8a13ab3b1)


### For Geological Modeling realization

![Geological Model realization](https://github.com/opengeospatial/Geotech/assets/17067226/4ad2ae5d-42ae-4a06-830a-633cb96dbd4c)

### For Hydrogeological Modeling

![Hydrogeological Model](https://github.com/opengeospatial/Geotech/assets/17067226/a43d6187-a962-4db1-971b-a4eef446e9f5)

### For Geotechnical Modeling

![Geotechnical Model](https://github.com/opengeospatial/Geotech/assets/17067226/779a978d-1f5d-4736-8b48-19623e4f5825)

### For Hazard and Surrounding Construction Modeling

![Hazard and Surrounding Construction Model](https://github.com/opengeospatial/Geotech/assets/17067226/d05ac31e-0edf-431e-837d-78cb00a0bdea)


### For Book C

![Book C](https://github.com/opengeospatial/Geotech/assets/17067226/b71fd152-8279-489c-8adb-6afea2ea478e)


# Mapping table summary

| AFTES Book | Geotech concept                     | OGC + EPOS + INSPIRE                                               | With OGC SensorThingsAPI                                           |
| ---------- | ------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| A          | [Borehole](Borehole)                        | gsml:Borehole                                                      |     Either     BhCollarThing or BhTrajectoryThing                                           |
| A          | BoreholeCollar                  | gwml2:BoreCollar                                                   | BhCollarThing                                                      |
| A          | BoreholeTrajectory              |                                                                    | BhTrajectoryThing                                                  |
| A          | The whole borehole              |                                                                    | BhFeatureOfInterest (with BhFeatureType = Hole & Entirety)         |
| A          | A part of the borehole          |                                                                    | BhFeatureOfInterest (with BhFeatureType = Hole & Segment)          |
| A          | A location in the borehole      |                                                                    | BhFeatureOfInterest (with BhFeatureType = Hole & Point)            |
| A          | [MaterialSample](MaterialSample)                  | [oms:MaterialSample](oms://MaterialSample/)                        | BhFeatureOfInterest                                                |[oms:MaterialSample](oms://MaterialSample/) 
| A          | Specimen                        |     [oms:MaterialSample](oms://MaterialSample/)                                                                | BhFeatureOfInterest (with BhFeatureType = Specimen)                |
| A          | BoreholeCore                    |    [oms:MaterialSample](oms://MaterialSample/)                                                                 | BhFeatureOfInterest (with BhFeatureType = Core & Entirety)         |
| A          | A part of the borehole core     |    [oms:MaterialSample](oms://MaterialSample/)                                                                 | BhFeatureOfInterest (with BhFeatureType = Core & Segment or Point) |
| A          | A location of the borehole core |   [oms:MaterialSample](oms://MaterialSample/)                                                                  | BhFeatureOfInterest (with BhFeatureType = Core & Point)            |
| A          | EnvironmentalMonitoringFacility | ef:environmentalMonitoringFacility                                 | Sensor                                                             |
| A          | [Observation](Observation)                     | oms:observation                                                    |                                                                    |
| A          | Geotech test                    |  oms:observationCollection                                                                   | Sensor                                                             |
| A          | Serie of observations           |  oms:observationCollection                                                                   | DataStream                                                         |
| A          | Individual observation          |  oms:observation                                                                   | Observation                                                        |
| A          | [Sampling](Sampling)                        | [oms:Sampling](oms://Sampling/)                                    | BhSampling                                                         |
| B          | [Geomodel](Geomodel)                        | [epos:ModelView](Extending-eposl-ModelView)|                                                                    |
| B          | [Geologic Unit](GeologicUnit)                   | [gsml:GeologicUnit (with GeologicUnitType = LithoStratigraphicUnit)](Extending-gsml-GeologicUnit) | BhFeatureOfInterest                                                |
| B          | [Contact](Contact)                         | [gsml:Contact](Extending-gsml-Contact)              | BhFeatureOfInterest                                                |
| B          | [Fold](Fold)                            | [gsml:Fold](Extending-gsml-Fold)     | BhFeatureOfInterest                                                |
| B          | [HydrogeoUnit](HydroGeoUnit)                    | [gwml2:HydroGeoUnit](Extending-gwml2-HydogeoUnit)                                                 | BhFeatureOfInterest                                                |
| B          | [FluidBody](FluidBody)                       | [gwml2:FluidBody](Extending-gwml2-FluidBody)                                                    | BhFeatureOfInterest                                                |
| B          | [FluidBodySurface](FluidBodySurface)                | [gwml2:FluidBodySurface](Extending-gwml2-FluidBodySurface)                               | BhFeatureOfInterest                                                |
| B          | [Fault](Fault)                           | [gsml:ShearDisplacementStructure](Extending-gsml-ShearDisplacementStructure)                                    | BhFeatureOfInterest                                                |
| B          | [GeotechnicalUnit](GeotechUnit)                | [gsml:GeologicUnit (with GeologicUnitType = GeotechUnit)](Adding-gsml-GeotechUnit)           | BhFeatureOfInterest                                                |
| B          | [DiscreteDiscontinuity](DiscreteDiscontinuity)         | [gsml:Joint](Extending-gsml-Joint)     | BhFeatureOfInterest                                                |
| B          | [Void](Void)                            | [gwml2:HydroGeoVoid](Extending-gwml2-HydroGeoVoid)     | BhFeatureOfInterest                                                |
| B          | [HazardArea](HazardArea)                      | [nz:HazardArea](Extending-NZ-HazardArea)                                                      | BhFeatureOfInterest                                                |
| C          | [Alignment](Alignment)                       | [landinfra:Alignment](Reusing-LandInfra-Alignment)           | BhFeatureOfInterest                                                |
| C          | [GeotechSynthesisModel](GeotechSynthesisModel)           | [epos:ModelView](Extending-eposl-ModelView)                                        | BhFeatureOfInterest                                                |
| C          | [GeotechTypicalSection](GeotechTypicalSection)               | [landinfra:FacilityPart](Reusing-Facility-and-FacilityPart)                                        | BhFeatureOfInterest                                                |
| C          | [RiskZone](RiskZone)                        | [nz:RiskZone](Extending-NZ-RiskZone)                                                        | BhFeatureOfInterest                                                |

