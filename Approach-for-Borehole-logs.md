# What is a borehole log?
A borehole log is a record detailing the in-situ conditions and aspects of geotechnical exploration activities associated with the drilling and sampling of a borehole. It is typically a graphical representation of the data collected from various locations within the hole, along with properties associated with the borehole, its construction, and associated metadata. 

# What data are presented on geotechnical borehole logs?
The specific kinds of data presented on geotechnical borehole logs varies greatly depending on the application, but most typically include descriptions of the earth materials encountered in the borehole at locations along the borehole's trajectory (lithologic descriptions, perhaps including geological units encountered), location and identification of any material samples collected, summary results of any tests performed in the borehole or on the samples, and related information about the borehole as a whole (eg. name, location), construction/destruction information that may vary along its trajectory, installations, and other metadata.

The following example shows a portion of a representative geotechnical borehole log produced for a landslide investigation by the US State of Ohio Department of Transportation (ODOT), and illustrates the types of information that may be included in such a log:
![alt-ODOT Borehole Log](https://github.com/opengeospatial/Geotech/assets/26747679/5c246338-4a49-4c3a-a65d-01a015f4e9d6)
From the log, we can see that the borehole was advanced by a 3.25" diameter hollow stem auger with continuous Standard Penetration Test sampling to a depth of 21 feet, at which point the advancement method was switched to rotary drilling with continuous rock coring (NQ2). Material descriptions and RQD results were made by visual inspection of samples recovered from the hole while it was being advanced, and other information resulted from laboratory testing of the recovered samples. The log contains the following information:

### Properties and metadata that apply to entire borehole:
1.  Name, number and type of the project for which the borehole was drilled (eg. Project, PID, Type)
2.  Beginning and end date for the drilling (Start, End)
3.  Location data (Station/Offset, Alignment, Elevation, Lat/Long)
4.  Borehole ID (Exploration ID)
5.  Borehole length (EOB)
### Properties and metadata that apply to points or segments of the borehole and describe construction/destruction activities or information that does not directly apply to the earth materials encountered:
6.  Depth-specific remarks (notes) taken during drilling that note drilling or sampling conditions
7.  Drilling methods (Drilling Method)
8.  Drill rig operators (Drilling Firm, Operator)
9.  Drilling equipment (Drill Rig)
10.  A graphic column illustrating the depth-interval defined materials used to backfill the hole (in this case a bentonite/cement slurry)
### Observations of earth materials that occur while advancing the hole (in-situ observations):
11.  Depth-interval defined material descriptions, including lithology and physical properties
12.  Depth-specific remarks that note changes in material properties within a lithologic interval
13.  A graphic column illustrating the depth-interval defined primary lithology (eg, Sandy Silt, Shale)
14.  A graphic column illustrating depth-interval defined geologic units encountered (eg. Dunkard Group)
15.  Drive set blow counts and N<sub>60</sub> result values from SPT tests (SPT/RQD column above 21 ft depth, N<sub>60</sub> column).
### Sampling and drilling activities that occur while advancing the hole
16.  Drilling and Sampling methods (Drilling Method, Sampling Method)
17.  Samplers/Observers (Sampling Firm, Logger)
18.  Observing equipment and associated metadata (Hammer, Calibration Date, Energy Ratio)
19.  Sample identifiers with their locations down hole, and recovery percentages (Sample ID, Rec columns)
### Observations from laboratory tests on samples that occur ex-situ  
20.  Results from the following tests on the samples: a) compressive strength from hand penetrometer (HP column), b) particle size gradation (Gradation columns), c) Atterberg Limits (Atterberg column, LL=liquid limit, PL=plastic limit, PI=plasticity index), d) natural water content
21.  Soil classification of samples above 21 ft depth (ODOT Class (GI) column). This is a modified AASHTO classification assigned based on results of the particle size and Atterberg limits tests
22.  RQD result from samples (SPT/RQD column below 21 ft) 

# Application to the STA model
A borehole log is typically a collection of several Observations and Sensors, along with data that are not directly observation-related, but all associated with one Thing. To expose the data necessary to construct a borehole log, multiple queries to the FROST server related to the BhCollarThing of interest must be made to extract the information needed to populate the various components of the log. For the log components in the above example, below are recommended mappings to STA objects. With the exception of [SPT](https://github.com/opengeospatial/Geotech/wiki/Approach-for-SPT) and [Atterberg limits](https://github.com/opengeospatial/Geotech/wiki/Approach-for-Atterberg-Limits) discussed above, the other log information have not been considered in detail in this IE. It is also worth noting that the current Geotech data model and STA do not have objects specifically designed to handle activity information and installations that vary with position in the hole (eg. drill advancement data, backfill materials, installed casings, wells or instrument locations), or hole-point and hole-segment specific annotations that are not properties of earth materials. This information can be modeled within FROST as Observations or as properties of existing STA objects, but further evaluation of the data model and its STA implementation to accommodate these types of information is needed.
### Project
Although developed as a security extension to represent a unit of management that ties Users in one or more Roles to Entities, the Project object in STA can be reasonably used to represent the geotechnical concept of a project, which is a business activity that encompasses a collection of activities, material samples, and observations that occur within boreholes and other sampling features. Example for the log above (item 1):
```json
    {
    "@iot.id": 5,
    "description": "Route 676 Improvements",
    "name": "TEST",
    "properties": {
        "pid": 1116,
        "type":"LANDSLIDE"
        }
    }
```
**NOTE:** 
* Keys within the properties object should come from a controlled list of property terms for the Project. Different organizations and existing transfer standards (such as AGS and DIGGS) have their own keys for Project properties; this IE has not attempted to harmonize them and develop a standard codelist for Project:properties keys. For full interoperability, this harmonization is important. A workaround at present could be to define the context for the properties keys using [json-ld](https://json-ld.org/).
### Sensor
A Sensor instance should be created for each observation procedure in the log:
* **Material Descriptions** (items 11, 12, 13 above) Example:
```json
    {
        "@iot.id": 12,
        "description": "Ohio Department of Transportation Soil and Rock Descriptions",
        "encodingType": "application/pdf",
        "metadata":"https://www.transportation.ohio.gov/working/engineering/geotechnical/manuals/geotechnical-explorations/app/app-a",
        "name": "Visual Soil and Rock Classification",
        "sensorType": "Lithology Description",
        "Projects": [
            {"@iot.id": 5}
        ]
    }
```
* **Geologic Units** (item 14) Example:
```json
    {
        "@iot.id": 13,
        "description": "Ohio Department of Transportation Soil and Bedrock Classification",
        "encodingType": "application/html",
        "metadata": "https://mrdata.usgs.gov/geology/state/fips-unit.php?state=OH",
        "name": "Geologic units in Ohio (state in United States)",
        "sensorType": "Lithostratigraphy",
        "Projects": [
            {"@iot.id": 5}
        ]
    }
```
* **SPT Tests** (item 15 above) See [this discussion](https://github.com/opengeospatial/Geotech/wiki/Approach-for-SPT) for example.
* **Hand Penetrometer Tests** (item 20a above) Example
```json
    {
        "@iot.id": 14,
        "description": "Method is used to evaluate consistency and approximate unconfined compressive strength of soils by means of using a pocket penetrometer.",
        "encodingType": "application/html",
        "metadata": "https://www.astm.org/workitem-wk27337",
        "name": "Pocket Penetrometer",
        "sensorType": "Hand Penetrometer test",
        "Projects": [
            {"@iot.id": 5}
        ]
    }
```
* **Particle Size Tests** (item 20b above) Example:
```json
    {
        "@iot.id": 15,
        "description": "Method used to separate particles into size ranges and to determine quantitatively the mass of particles in each range. These data are combined to determine the particle-size distribution (gradation).",
        "encodingType": "application/html",
        "metadata": "https://www.astm.org/d6913-04r09e01.html",
        "name": "Particle-Size Distribution (Gradation) of Soils Using Sieve Analysis",
        "sensorType": "Particle size distribution",
        "Projects": [
            {"@iot.id": 5}
        ]
    }
```
* **Atterberg Limits Tests** (item 20c above) See [this discussion](https://github.com/opengeospatial/Geotech/wiki/Approach-for-Atterberg-Limits) for example.
* **Water Content Tests** (item 20d above) Example:
```json
    {
        "@iot.id": 16,
        "description": "Method used to determine the water (moisture) content by mass of soil, rock, and similar materials where the reduction in mass by drying is due to loss of water, method A.",
        "encodingType": "application/html",
        "metadata": "https://www.astm.org/d2216-19.html",
        "name": "Natural water content, Method A",
        "sensorType": "Water content measure",
        "Projects": [
            {"@iot.id": 5}
        ]
    }
```
* **ODOT Classification** (item 21 above) Example:
```json
    {
        "@iot.id": 17,        
        "description": "Ohio Department of Transportation Soil Classification. ODOT utilizes a modified AASHTO classification system based on gradation and plastic index (PI). Percentages are based on: dry weight not volume.",
        "encodingType": "application/pdf",
        "metadata":"https://www.transportation.ohio.gov/working/engineering/geotechnical/manuals/geotechnical-explorations/app/app-a",
        "name": "ODOT Soil Classification",
        "sensorType": "Soil Classification",
        "Projects": [
            {"@iot.id": 5}
        ]
    }
```
* **RQD Tests** (item 22 above) Example:
```json
    {
        "@iot.id": 18,
        "description": "Method used to determine the rock quality designation (RQD) as a standard parameter in drill core logging of a core sample",
        "encodingType": "application/html",
        "metadata": "https://www.astm.org/d6032_d6032m-17.html",
        "name": "Rock Quality Designation (RQD) of Rock Core",
        "sensorType": "Rock Quality Designation",
        "Projects": [
            {"@iot.id": 5}
        ]
    }
```
**NOTES:** 
* For Sensors, the required metadata key should be a pointer to a resource for the specific observing procedure used. 
* The optional sensorType key should contain a value from a controlled list of terms for [ObservingProcedure](https://github.com/opengeospatial/Geotech/wiki/ObservingProcedure).
* The "Projects" property links the Sensor to the Project by its id.
### BhCollarThing
The BhCollarThing object is used to represent the borehole in its entirety. All information associated with the borehole, with the exception of observations, sampling and samples, its trajectory and locations are contained within this object. From the above log, these properties are in items: 2 and 4. Example:
```json
    {
        "@iot.id": 10,
        "description": "Borehole B-001-0-20",
        "name": "B-001-0-20",
        "properties": {
            "drilltartDate": "2021-01-11T00:00:00",
            "drillEndDate": "2021-01-12T00:00:00"
         }
        "Projects": [
            {"@iot.id": 5}
        ]
    }
```
**NOTES:** 
* The properties keys should be values from a controlled list of terms for [Borehole properties](https://github.com/opengeospatial/Geotech/wiki/Borehole).
* Projects links to the associated Project object (see above).

### BhTrajectoryThing
BhTrajectoryThing links to BhCollarThing and exposes the borehole lengths (item 5 above) and any offsets for downhole measurements. Example:
```json
    {
        "@iot.id": 11,
        "description": "Trajectory of Borehole B-001-0-20",
        "name": "B-001-0-20 Trajectory",
        "lengthCore": 41.0,
        "lengthHole": 41.0,
        "offsetCore": 0,
        "offsetHole": 0,
        "uom":"ftUS",
        "BhCollarThing": [
            {"@iot.id": 10}
        ],
       "Projects": [
            {"@iot.id": 5}
        ]
    }
````
**NOTES:**
* Projects links to the associated Project object (see above).

### Location
The Location object provides the geographic locations of the BhCollarThing and its associated BhTrajectoryThing (item 3 above). Non-coordinate location information is provided in the Location instance associated with BhCollarThing. Examples:

**Location for BhCollarThing**
```json
    {
        "@iot.id": 10,
        "name": "B-001-0-20 Collar Location",
        "description": "Location of Borehole B-001-0-20 collar",
        "encodingType": "application/geo+json",
        "location": {
            "type": "Point",
            "coordinates": [
                -81.796858,
                39.47466,
                249.50928
            ]
        },
        "properties":{
            "station": "131+48",
            "offset": "7' RT",
            "alignment": "CL SR 676"
        },
        "BhCollarThings": [
            {"@iot.id": 10}
        ]
    }
```
**NOTES:**
* BhCollarThings links to the associated BhCollarThing object (see above).
* Keys within the properties object should come from a controlled list of property terms for the Location. Different organizations and existing transfer standards (such as AGS and DIGGS) have their own keys for Location properties; this IE has not attempted to harmonize them and develop a standard codelist for Location:properties keys. For full interoperability, this harmonization is important. A workaround at present could be to define the context for the properties keys using [json-ld](https://json-ld.org/).
* Current implementation of STA only supports geoprocessing for geometries encoded as application/geo+json which requires coordinates to be in WGS84. Many geotech organizations maintain location data in projected CRS's (eg. UTM, State Plane) and local vertical datums, and many at times use local (engineering) coordinate systems. Until STA is capable of working with additional geometry encodings, coordinate conversions may be necessary and in some cases may be impossible.

**Location for BhTrajectoryThing**
```json
    {
        "@iot.id": 11,
        "name": "B-001-0-20 Trajectory Location",
        "description": "Location of Borehole B-001-0-20 trajectory",
        "encodingType": "application/geo+json",
        "location": {
            "type": "LineString",
            "coordinates": [
                [
                    -81.796858,
                    39.47466,
                    249.50928
                ],
                [
                    -81.795909,
                    39.475026,
                    237.01248
                ]
          ]
        },
        "BhTrajectoryThings": [
            {"@iot.id": 11}
        ]      
    }
```
**NOTES:**
* BhTrajectoryThings links to the associated BhTrajectoryThing object (see above).

### BhSampler
BhSampler implements the concept of a Sampler, which is a device or entity (including humans) that is used by, or implements, a SamplingProcedure to create or transform one or more FeaturesOfInterest. In the above log example, borehole drilling and sampling of the Borehole-Hole only (eg. SPT testing) is accomplished by the Drilling Firm/Operator (item 7 above) using a drill rig (item 9 above), whereas sampling of the Borehole-Core is accomplished by the Sampling Firm/Logger (item 17). Examples:
```json
    {
        "@iot.id": 15,
        "description": "Drilling Personnel",
        "name": "ODOT/CAREY",
        "samplerType":"Drilling Firm/Operator"
        "properties":{
            "equipment": [
                {
                    "name": "CME 55 TRUCK",
                    "class": "Drill Rig"
                }
            ]
        }     
 
    }
```
and
```json
    {
        "@iot.id": 16,
        "description": "Sampling Personnel",
        "name": "ODOT/WILLIAMS",
        "samplerType":"Sampling Firm/Logger"
   }
```
**NOTES:**
* STA allows only one Sampler per Sampling (sampling activity) and at present does not allow Samplers to relate to each other, which necessitates combining the drilling/sampling personnel and related equipment into single entities. 
* The samplerType values and property keys should come from controlled lists of terms. Different organizations and existing transfer standards (such as AGS and DIGGS) have their own keys and allowable values for samplerType and Sampler properties; this IE has not attempted to harmonize them and develop standard codelists. 
                                              
### BhSamplingProcedure
BhSamplingProcedure is the process used perform a sampling activity. The example log defines four such proecdures  (item 15 above). Examples:
* Hollow stem augering in the uppermost 21 ft of the hole. While cuttings samples may be collected from the auger flights, the intent of this procedure is to advance the hole.
```json
    {
        "@iot.id": 13,
        "description": "Drilling with 3.25\" hollow stem auger",
        "name": "3.25\" HSA",
        "properties":{
            "type": "Hole Method"
        }
    }
```   
* Rotary drilling using a NQ2 diamond core system below 21 ft.
```json
    {
        "@iot.id": 14,
        "description": "Drilling with NQ2 diamond core system",
        "name": "NQ2",
        "properties":{
            "type": "Hole Method"
        }
    }
```   
* Soil sampling with an SPT test in the uppermost 21 ft of the hole. This procedure produces disturbed core samples
```json
    {
        "@iot.id": 15,
        "description": "Sampling resulting from SPT testing",
        "name": "SPT",
        "properties":{
            "type": "Core Method"
        }
    }
```   
* Rock core sampling using a double tube NQ core barrel below 21 ft. This procedure produces solid rock core
```json
    {
        "@iot.id": 16,
        "description": "Core sampling using a double tube NQ core barrel",
        "name": "NQ2",
        "properties":{
            "type": "Core Method"
        }
    }
```   
**NOTES:**
* properties:type is defined to distinguish sampling procedures that obtain material samples (Core Method) from those that do not (Hole Method)

### BhFeatureType
From our previous discussion on [Borehole Sampling](https://github.com/opengeospatial/Geotech/wiki/Borehole-IE-and-Sampling-Boreholes), six dedicated feature types (exposed in BhFeatureType) are defined: Hole, Core, Hole Segment, Hole Point, Core Segment, and Core Point. Hole points and segments serve as feature types for BhFeaturesOfInterest that are simply locations where observations are made in the hole.  Core holes and segments, on the other hand, are feature types for BhFeaturesOfInterest that are material samples observed from the borehole core. In the example log above, there are also material samples that are transformed by sub-sampling and other processing steps specifically for laboratory testing. To distinguish these samples (BhFeaturesOfInterest upon which observations are made) from the originally collected samples, a feature type of Specimen is also defined. STA instances of the feature types needed for this log example are:

**Core Point**
```json
    {
        "@iot.id": 3,
        "definition": "https://ogc.org/CorePoint",
        "description": "A Sample obtained at a Point",
        "name": "Core Point",
    }
```
**Core Segment**
```json
    {
        "@iot.id": 4,
        "definition": "https://ogc.org/CoreSegment",
        "description": "A Sample obtained at a Segment",
        "name": "Core Segment",
    }
```
**Specimen**
```json
    {
        "@iot.id": 6,
        "definition": "https://ogc.org/Specimen",
        "description": "A Sample prepared from an existing Sample for testing purposes",
        "name": "Specimen",
    }
```
**Hole Segment**
```json
    {
        "@iot.id": 7,
        "definition": "https://ogc.org/HoleSegment",
        "description": "A segment of a hole where an Observation is made",
        "name": "Hole Segment",
    }
```
**Hole Point**
```json
    {
        "@iot.id": 8,
        "definition": "https://ogc.org/HolePoint",
        "description": "A point in a hole where an Observation is made",
        "name": "Hole Point",
    }
```
### BhSampling and BhFeatureOfInterest

### ObservedProperty and DataStream



### Observation and result
