# AGS & DIGGS mapping to STA

This chapter provides a road map for how to map AGS and DIGGS data to the OGC SensorThingsAPI data model

## Overview of the AGS format / data organization

The AGS format is a data transfer format for ground data that is routinely used in the United Kingdom. It has also been adopted and adpated for use in some other countries including Hong Kong and Australia.

It was created and is maintained by the [Association of Geotechnical and Geoenvironmental Specialists](https://www.ags.org.uk/), a UK based industry organisation. Documentation can be found [here](https://www.ags.org.uk/data-format/ags4-data-format/).

The scope of the AGS data transfer format is limited to factual ground investigation data (typically 'Book A' data, adopting the terminology used in this Wiki). However, interpretative/design data and ground models are covered by [AGSi](https://ags-data-format-wg.gitlab.io/AGSi_Documentation/), a separate relatively new transfer format created by AGS.

The AGS data transfer format adopts a CSV-like format for output. The data structure does not adopt an object model approach as such, but is broadly comparable comprising Groups (--> objects / database tables) and Headings ( --> attributes / table fields) and utilising parent-child relationships between groups. The AGS 'data dictionary' is very comprehensive, covering almost all field and laboratory test data that may be published in a factual ground investigation report. There are about 150 Groups and over 2000 Headings.

AGSi (for ground models and interpretative/design data) is object model based and the output is JSON. AGSi adopted a concise but very flexible data model. It does not include schema for complex geometry, instead allowing users to adopt existing standards for model geometry.

## Overview of the DIGGS format / data organization
DIGGS is an XML-based schema and associated dictionaries for the storage and transfer of the properties of real-world objects and activities, amd their associations, that occur within the geotechnical and geoenvironmental domains. DIGGS is designed as a GML application schema insofar as all objects within the DIGGS namespace derive from GML abstract types and encoding follows GML’s object-property convention.  Additionally, it incorporates GML 3.3 objects to support linear referencing for linear sampling features like boreholes, and vector linear referencing for 2D and 3D objects. DIGGS also relies on another XML vocabulary, WITSML, developed for the oil industry, for measure types and units symbology which allows for schema validation of unit symbols for measure type properties.

DIGGS has been adopted as the "Provisional Standard Practice for Digital Interchange of Geotechnical Data" by AASHTO. It builds off of the AGS data dictionary for its test procedure objects, but is capable of handling more complex sampling feature geometries, testing and sampling protocols, and construction activities. 

![DiggsDataModel](https://github.com/opengeospatial/Geotech/assets/26747679/91d6d1de-e483-4e42-a57b-74ef3f488439)
_Generalized DIGGS data model showing the major object classes. These classes are of abstract type and they serve as the head of substitution groups that allow for specialized concrete features._

The DIGGS data model consists of a set of object classes that share some similarity, conceptually, with OMS objects. Most relevant to interfacing with OGC's Geotech efforts are:

**SamplingFeature** - A physical object or location through which we observe or measure properties of an investigation target, or perform some type of activity. It serves to define the dimensionality, extent, and local spatial reference system for zones where observations or activities take place. DIGGS has developed a number of concrete sampling feature types, including Borehole, Sounding, TrenchWall.

**SamplingActivity** - The action taken to obtain or produce a material sample, even if the activity does not produce a sample (eg. a core run that produces no recovery). This activity typically occurs at a location on a sampling feature, or could occur elsewhere (eg. a laboratory) in the case of test or blank samples, or can produce aggregate samples where the location of the samples produced have no meaning. All material samples must refer to a SamplingActivity.

**Sample** - A material sample, solid, fluid, or gas that is obtained as a result of a sampling activity, for the purpose of observation and/or testing.

**Measurement** - An observation where the result derives principally from the use of testing equipment and/or sensors. 
Results are typically objective with high precision results as long as procedures are followed and equipment is operating appropriately. Results are usually numeric values, although category assignments can be calculated from numeric results.

**Observation** - An observation where the result derives from direct human interaction, judgment or analysis. These results are typically subjective; and often category based. Typical observation results are descriptive, interpretive, or involve generalization or modeling.

DIGGS' distinction between observations and measurements has resulted in these two object classes to be structurally quite different. DIGGS measurements are structured such that measurement components (results, observed properties, features of interest) map in a fairly straightforward way to the OGC SensorThings API data model extension for Geotechnics. Mapping DIGGS observation results to the OGC SensorThings API data model poses more of a challenge although quite feasible.

## Mapping information
Mapping from the various AGS and DIGGS formats to the harmonized GeoTech Model are available from Annex XXX
Include information on the color coding of the mapping sheets here

### Mapping from AGS data

AGS data can be mapped to the OGC SensorThingsAPI data model by adopting the following general rules:

For field observations/in situ tests:

- Nature of observation/test, e.g. SPT = Sensor: name = AGS Group, e.g. ISPT
- LOCA_ID = BHCollarThing: name
- Depth (e.g. to test) = 
  - BHSampling: from/to, and
  - BHFeatureOf Interest
- Other data = Observation:
  - result from the DataStream that has as ObservedProperty: name = AGS Heading, e.g. ISPT_NVAL

Note that BHSampling is used for both insitu and lab test, despite in situ tests not using sampling as such.

There is an alternative approach where some of the data that provides information or metadata about the test or observation is mapped to Sensor:properties, to form a JSON object that uses the AGS Headings as keys. However, whilst this is technically more in keeping with the intent of SensorThings, in practice it will be difficult to achieve as a judgement will have to be made about what data goes where. For some data the destination may be obvious, but there is data where this is ambiguous and different users or applications may adopt different approaches. Furthermore, this spilt cannot be determined at present without considering a mapping for each and every AGS group. It may also cause difficulties when interrogating the data if data is not found in the expected place.

*Show how lab test is different (reconcile sample and specimen

*Also to consider test with 2 levels of data, e.g. compaction test - how can we best describe this?*

*may also need to mention GEOL?

### Mapping from DIGGS data

Sample XML instances with proposed mapping of elements to the SensorThings API objects are provided [here](https://docs.google.com/spreadsheets/d/1x1lnBp-8UFnumxD-j6IvqgZ_4gD1Nu-DJcVN0vFxz4M/edit#gid=1851137299) for DIGGS Test objects (a type of DIGGS measurement) for CPT, SPT and Atterberg limits test. Although some effort has gone in to mapping a limited portion of DIGGS' ObservationSystems for category-based data to STA (specifically for Lithology observations), considerably more effort is needed. These observations ,as well as mapping to additonal test types such as compaction tests, and triaxial tests will continue to be developed.

As can be seen from the mapping examples, the DIGGS Test object, which handles all in-situ and laboratory based measurements that are not time-domain measurements (those are handled in a similarly structured Monitor object) consist of three main components
1. Measurement metadata with time of test and roles
2. Outcome, which further is subdivided into: Location and ResultSet objects. The Location object carries the feature of interest's location  information while the result set holds the observed properties and observation results.
3. A procedure property that can hold any number of Procedure objects that describe how the test was performed but also contain interim observations that are procedure=-specific.

In general, for the Test object:
*  Test metadata properties will map to Sensor, unless that information is provided in the procedure object.
* Location information will map to BhSampling and BhFeatureOfInterest.
* ResultSet properties map to Observed Property and Datastream (for units of measure)
* ResultSet datavalues property maps to Observation
* Procedure object maps to Sensor, except for included interim observations, where those elements will map to ObservedProperty and Observations

As for other DIGGS objects
* DiGGS linear sampling features such as boreholes and soundings map to properties in BhCollarThing, BhTrajectoryThing and the associated Location object
* DIGGS SamplingActivity maps to BhSampling and BhSamplingProcedure
* DIGGS Sample maps to BhFeatureOfInterest
* DIGGS Specimen objects map to BhFeatureOfInterest


**ISSUES**

* OGC'S SensorThings API data model Geotech extension does not (yet) readily handle construction activity information (eg. grouting), or 2 or 3D things and releative referencing for those objects (necessary for some geophysical data)

* In general, DIGGS tends to maintain hierarchichal XML objects that aggregate the OMS and STA data concepts an minimizes associative links except between major object classe. For example, DIGGS Test object holds inforamtion that mapss to almost every STA object. The effort to disaggregate DIGGS data into STA at times can be complex, especially where links must be built to ensure that interim observations maintain the appropriate context with respect to the primary test results.

* DIGGS Test object can transmit Observation results without any procedural information (to support legacy data) and there may not be any real data to instantiate the required Sensor object in STA. This will requre generating a "fake" sensor to be able to transmit some DIGGS data into STA.