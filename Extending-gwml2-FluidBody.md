# What is a FluidBody according to GroundWaterML2?

From [GroundwaterML2](https://docs.ogc.org/is/19-013/19-013.html#toc31):

> A distinct body of some fluid (liquid, gas) that fills the voids of a container such as an aquifer, system of aquifers, water well, etc. In hydrogeology this body is usually constituted by groundwater, but the model allows for other types of fillers e.g., petroleum.


# For which geotech concept do we want to use gwml2:FluidBody?

gwml2:FluidBody is identified to realize the geotech concept called [FluidBody](https://github.com/opengeospatial/Geotech/wiki/FluidBody).


# Existing attributes

| Attribute          | Type and Multiplicity | Definition                                                                                                                         |
|--------------------|-----------------------|------------------------------------------------------------------------------------------------------------------------------------|
| gwVoidDescription  | char                  | General description of the void                                                                                                    |
| gwVoidHostMaterial | EarthMaterial [0..*]  | The material that hosts the void, if specified. Note voids can be hosted by a unit (an aquifer) or its material (e.g., sandstone). |
| gwVoidMetadata     | GW_Metadata           | Metadata for the void.                                                                                                             |
| gwVoidShape        | Geometry              | Shape and position of the void.                                                                                                    |
| gwVoidType         | PorosityType          | Type of void e.g., fractured, intergranular, etc.                                                                                  |
| gwVoidVolume       | Measurement           | Volume of the void.                                                                                                                |

# Proposed adjustements for geotech

We recommend the addition of those optional properties: