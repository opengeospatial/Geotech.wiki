# AGS & DIGGS mapping to STA

This chapter propose to expose how to map AGS and DIGGS data to the OGC SensorThingsAPI data model

## Overview of the AGS format / data organization

The AGS format is a data transfer format for ground data that is routinely used in the United Kingdom. It has also been adopted and adpated for use in some other countries including Hong Kong and Australia.

It was created and is maintained by the [Association of Geotechnical and Geoenvironmental Specialists](https://www.ags.org.uk/), a UK based industry organisation. Documentation can be found [here](https://www.ags.org.uk/data-format/ags4-data-format/).

The scope of the AGS data transfer format is limited to factual ground investigation data (typically 'Book 1' data, adopting the terminology used in this Wiki). However, interpretative/design data and ground models are covered by [AGSi](https://ags-data-format-wg.gitlab.io/AGSi_Documentation/), a separate relatively new transfer format created by AGS.

The AGS data transfer format adopts a CSV-like format for output. The data structure does not adopt an object model approach as such, but is broadly comparable comprising Groups (--> objects / database tables) and Headings ( --> attributes / table fields) and utilsing parent-child relationships between groups.

AGSi (for ground models and interpretative/design data) is object model based and the output is JSON.

## Overview of the DIGGS format / data organization

## Mapping information
Mapping from the various AGS and DIGGS formats to the harmonized GeoTech Model are available from Annex XXX
Include information on the color coding of the mapping sheets here
