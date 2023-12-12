# Definition

The concept of gsml:Joint is part of the extended data model of GeoSciML.

![image](https://github.com/opengeospatial/Geotech/assets/17067226/9d97f708-b57f-4468-9683-6679390c34fe)

A Joint is defined as a specialization of a Fracture which is itself a specialization of a Geologic Structure.

The gsml:Joint concept is not described in the [GeosciML v4.1 specifications](https://docs.ogc.org/is/16-008/16-008.html) but is clearly identified in the [UML model](https://geosciml.org/doc/geosciml/4.1/documentation/html/).

A gsml:Joint is then defined as: 

> Fracture across which there is no displacement at the scale of interest.


# For which geotech concept do we want to use gsml:DiscreteDiscontinuity?

gsml:Joint is identified to realize the geotech concept called [DiscreteDiscontinuity](https://github.com/opengeospatial/Geotech/wiki/DiscreteDiscontinuity).


# How representations / geometries should be handled for gsml:Joint?

As gsml:DiscreteDiscontinuity is proposed as a specialization of gsml:GeologicStructure which it itself a specialization of a GeologicFeature it intherits its capacity to be **associated to (multiple) gsml:MappedFeature** where each one are intended to be possible representation of the concept


# Geotechnical properties

A GeotechUnit being a GeologicUnit, it inherits of its properties.

Additionnal properties specific to the Geotech Unit includes:

