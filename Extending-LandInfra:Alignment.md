# Definition

The Alignment concept was developed in common between OGC and bSI in the LandInfra Domain Working Group.

It is part of the [OGC InfraGML 1.0: Part 0 – LandInfra Core – Encoding Standard](https://portal.ogc.org/files/?artifact_id=75117)

Also a Logical model called InfraGML was developped on top of this Conceptual Model. This work is known as [OGC InfraGML 1.0: Part 3 - Alignments - Encoding Standard](https://docs.ogc.org/is/16-103r2/16-103r2.html).

![image](https://github.com/opengeospatial/Geotech/assets/17067226/9d97f708-b57f-4468-9683-6679390c34fe)

A gsml:Joint is defined as a:

> Fracture across which there is no displacement at the scale of interest.

gsml:Joint is as a specialization of a gsml:Fracture defined which is defined as:

> Fractures are cracks in the earth surface. If there is no displacement it is a joint. If there is displacement and you are in the brittle zone it is a fault. In the ductile zone, a fracture with displacement with fracture is called a shear.

# For which geotech concept do we want to use gsml:Joint?

gsml:Joint is identified to realize the geotech concept called [DiscreteDiscontinuity](https://github.com/opengeospatial/Geotech/wiki/DiscreteDiscontinuity).


# How representations / geometries should be handled for gsml:Joint?

As gsml:DiscreteDiscontinuity is proposed as a specialization of gsml:GeologicStructure which it itself a specialization of a GeologicFeature it intherits its capacity to be **associated to (multiple) gsml:MappedFeature** where each one are intended to be possible representation of the concept


# Geotechnical properties

A GeotechUnit being a GeologicUnit, it inherits of its properties.

Additionnal properties specific to the Geotech Unit includes: