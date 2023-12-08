# What is a FluidBodySurface according to GroundWaterML2?

From [GroundwaterML2](https://docs.ogc.org/is/19-013/19-013.html#toc40):

> A surface on a fluid body within a local or regional area, e.g., piezometric, potentiometric, water table, salt wedge, etc.


# For which geotech concept do we want to use gwml2:FluidBodySurface?

gwml2:FluidBodySurface is identified to realize the geotech concept called [FluidBodySurface](https://github.com/opengeospatial/Geotech/wiki/FluidBodySurface).


# Proposed adjustements for geotech

### Existing attributes:
| Attribute         | Type and Multiplicity | Definition                                                                                   |
|-------------------|-----------------------|----------------------------------------------------------------------------------------------|
| gwSurfaceShape    | Surface               | Geometry / position of the surface.                                                          |
| gwSurfaceType     | SurfaceType           | Type of fluid body surface, e.g., piezometric, potentiometric, water table, salt wedge, etc. |
| gwSurfaceMetadata | ObservationMetadata   | Date, time, method, etc., of the observation or calculation of the surface.                  |

### Existing relations:



We recommend the addition of those optional properties: