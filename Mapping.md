# AGS & DIGGS mapping to STA

This chapter provides a road map for how to map AGS and DIGGS data to the OGC SensorThingsAPI data model

## Overview of the AGS format / data organization

The AGS format is a data transfer format for ground data that is routinely used in the United Kingdom. It has also been adopted and adpated for use in some other countries including Hong Kong and Australia.

It was created and is maintained by the [Association of Geotechnical and Geoenvironmental Specialists](https://www.ags.org.uk/), a UK based industry organisation. Documentation can be found [here](https://www.ags.org.uk/data-format/ags4-data-format/).

The scope of the AGS data transfer format is limited to factual ground investigation data (typically 'Book A' data, adopting the terminology used in this Wiki). However, interpretative/design data and ground models are covered by [AGSi](https://ags-data-format-wg.gitlab.io/AGSi_Documentation/), a separate relatively new transfer format created by AGS.

The AGS data transfer format adopts a CSV-like format for output. The data structure does not adopt an object model approach as such, but is broadly comparable comprising Groups (--> objects / database tables) and Headings ( --> attributes / table fields) and utilising parent-child relationships between groups. The AGS 'data dictionary' is very comprehensive, covering almost all field and laboratory test data that may be published in a factual ground investigation report. There are about 150 Groups and over 2000 Headings.

AGSi (for ground models and interpretative/design data) is object model based and the output is JSON. AGSi adopted a concise but very flexible data model. It does not include schema for complex geometry, instead allowing users to adopt existing standards for model geometry.

## Overview of the DIGGS format / data organization

![DiggsDataModel](https://github.com/opengeospatial/Geotech/assets/26747679/91d6d1de-e483-4e42-a57b-74ef3f488439)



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





