# Definition

The proposal is to have gsml:DiscreteDiscontinuity defined as

> a specialization of gsml:GeologicStructure.

In [GeoSciML](https://docs.ogc.org/is/16-008/16-008.html#82), the concept of Geologic Structure is defined as:

> Geologic Structure is a package of classes to describe GeologicStructures which are a configuration of matter in the Earth based on describable inhomogeneity, pattern, or fracture in an EarthMaterial.  The scale of geological structures ranges from microscopic (micron-scale) to megascopic (km-scale). Examples of such inhomogeneities include fractures, mineral grain boundaries, and boundaries between parts of the rock with different particle geometry (texture) or composition.

> GeologicStructure is grounded in relationships between parts of a rock or rock body. As used here, it includes sedimentary structures. The identity of a GeologicStructure is independent of the material that is the substrate for the structure although there are almost always strong dependencies between the nature of the earth material substrate and the kinds of geological structure that may be present.

> A disaggregated heap of particles does not have structure, and can only be described in terms of the mineralogy and geometrical character of the constituent particles.  Geologic structures are more likely to be found in, and are more persistent in, consolidated materials than in unconsolidated materials. Properties like “clast-supported”, “matrix-supported”, and “graded bed” that do not involve orientation are considered kinds of GeologicStructure because they depend on the configuration of parts of a rock body.

The proposed definition for gsml:DiscreteDiscontunuity is

> Any interuption of the continuity in the rock material with its attendant mechanical, hydraulic and thermal properties.



# For which geotech concept do we want to use gsml:DiscreteDiscontinuity?

gsml:DiscreteDiscontinuity is identified to realize the geotech concept called [DiscreteDiscontinuity](https://github.com/opengeospatial/Geotech/wiki/DiscreteDiscontinuity).


# How representations / geometries should be handled for gsml:DiscreteDiscontinuity?

As gsml:DiscreteDiscontinuity is proposed as a specialization of gsml:GeologicStructure which it itself a specialization of a GeologicFeature it intherits its capacity to be **associated to (multiple) gsml:MappedFeature** which are intended to each one to be possible representation of the concept


# Geotechnical properties

A GeotechUnit being a GeologicUnit, it inherits of its properties.

Additionnal properties specific to the Geotech Unit includes:

