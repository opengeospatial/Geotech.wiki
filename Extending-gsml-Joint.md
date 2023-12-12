# Definition

The gsml:Joint concept is not mentionned in the [GeosciML v4.1 specifications](https://docs.ogc.org/is/16-008/16-008.html) but is clearly identified in the [UML model](https://geosciml.org/doc/geosciml/4.1/documentation/html/) as part of the Geologic Structure Details.

![image](https://github.com/opengeospatial/Geotech/assets/17067226/9d97f708-b57f-4468-9683-6679390c34fe)

A gsml:Joint is defined as a:

> Fracture across which there is no displacement at the scale of interest.

Which is itself defined as a specialization of a gsml:Fracture defined as:

> Fractures are cracks in the earth surface. If there is no displacement it is a joint. If there is displacement and you are in the brittle zone it is a fault. In the ductile zone, a fracture with displacement with fracture is called a shear.  FaultSurface as a separate class is not considered necessary for GeoSciML 2. Recording observations on FaultSurface should be in observation and measurement. The observation needs to be able to distinguish the type of measurement made (PropertyType)

# For which geotech concept do we want to use gsml:Joint?

gsml:Joint is identified to realize the geotech concept called [DiscreteDiscontinuity](https://github.com/opengeospatial/Geotech/wiki/DiscreteDiscontinuity).


# How representations / geometries should be handled for gsml:Joint?

As gsml:DiscreteDiscontinuity is proposed as a specialization of gsml:GeologicStructure which it itself a specialization of a GeologicFeature it intherits its capacity to be **associated to (multiple) gsml:MappedFeature** where each one are intended to be possible representation of the concept


# Geotechnical properties

A GeotechUnit being a GeologicUnit, it inherits of its properties.

Additionnal properties specific to the Geotech Unit includes:

