# General mapping

This table propose an overview of how the geotech concepts are proposed to be realized with existing ISO and OGC standards.

Details about the mapping are then provided concept per concept.


# Realization schema

| AFTES Book | ObjectName                      | OGC + EPOS + INSPIRE                                               | With OGC SensorThingsAPI                                           |
| ---------- | ------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| A          | Borehole                        | gsml:Borehole                                                      |                                                                    |
| A          | BoreholeCollar                  | gwml2:BoreCollar                                                   | BhCollarThing                                                      |
| A          | BoreholeTrajectory              |                                                                    | BhTrajectoryThing                                                  |
| A          | The whole borehole              |                                                                    | BhFeatureOfInterest (with BhFeatureType = Hole & Entirety)         |
| A          | A part of the borehole          |                                                                    | BhFeatureOfInterest (with BhFeatureType = Hole & Segment)          |
| A          | A location in the borehole      |                                                                    | BhFeatureOfInterest (with BhFeatureType = Hole & Point)            |
| A          | MaterialSample                  | [oms:MaterialSample](oms://MaterialSample/)                        | BhFeatureOfInterest                                                |
| A          | Specimen                        |                                                                    | BhFeatureOfInterest (with BhFeatureType = Specimen)                |
| A          | BoreholeCore                    |                                                                    | BhFeatureOfInterest (with BhFeatureType = Core & Entirety)         |
| A          | A part of the borehole core     |                                                                    | BhFeatureOfInterest (with BhFeatureType = Core & Segment or Point) |
| A          | A location of the borehole core |                                                                    | BhFeatureOfInterest (with BhFeatureType = Core & Point)            |
| A          | EnvironmentalMonitoringFacility | ef:environmentalMonitoringFacility                                 | Sensor                                                             |
| A          | Observation                     | oms:observation                                                    |                                                                    |
| A          | Geotech test                    |                                                                    | Sensor                                                             |
| A          | Serie of observations           |                                                                    | DataStream                                                         |
| A          | Individual observation          |                                                                    | Observation                                                        |
| A          | Sampling                        | [oms:Sampling](oms://Sampling/)                                    | BhSampling                                                         |
| A          | TrialPit                        |                                                                    |                                                                    |
| B          | Geomodel                        | epos:ModelView                                                     |                                                                    |
| B          | Geologic Unit                   | gsml:GeologicUnit (with GeologicUnitType = LithoStratigraphicUnit) | BhFeatureOfInterest                                                |
| B          | Contact                         | gsml:Contact                                                       | BhFeatureOfInterest                                                |
| B          | Fold                            | gsml:Fold                                                          | BhFeatureOfInterest                                                |
| B          | HydrogeoUnit                    | gwml2:HydroGeoUnit                                                 | BhFeatureOfInterest                                                |
| B          | FluidBody                       | gwml2:FluidBody                                                    | BhFeatureOfInterest                                                |
| B          | FluidBodySurface                | gwml2:FluidBodySurface                                             | BhFeatureOfInterest                                                |
| B          | Fault                           | gsml:ShearDisplacementStructure                                    | BhFeatureOfInterest                                                |
| B          | GeotechnicalUnit                | gsml:GeologicUnit (with GeologicUnitType = GeotechUnit)            | BhFeatureOfInterest                                                |
| B          | DiscreteDiscontinuity           | gsml:Joint                                                         | BhFeatureOfInterest                                                |
| B          | Void                            | gwml2:HydroGeoVoid                                                 | BhFeatureOfInterest                                                |
| B          | HazardArea                      | nz:HazardArea                                                      | BhFeatureOfInterest                                                |
| C          | Alignment                       | landinfra:Alignment                                                | BhFeatureOfInterest                                                |
| C          | GeotechSynthesisModel           | gtml2:GeotechSynthesisModel                                        | BhFeatureOfInterest                                                |
| C          | TypicalDesignArea               | gtml2:GeotechTypicalSection                                        | BhFeatureOfInterest                                                |
| C          | RiskZone                        | nz:RiskZone                                                        | BhFeatureOfInterest                                                |