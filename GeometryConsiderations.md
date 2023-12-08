# Geometries in OGC

This page is about how geometries are currently handled by OGC standards.

# GML

As written [here](https://www.ogc.org/standard/gml/), the Geography Markup Language (GML) from OGC is 

> an XML grammar for expressing geographical features. GML serves as a modeling language for geographic systems as well as an open interchange format for geographic transactions on the Internet. GML is also an ISO standard ([ISO 19136:2007](http://www.iso.org/iso/iso_catalogue/catalogue_tc/catalogue_detail.htm?csnumber=32554)).


# GeoJson

Contrary to some belief, GeoJson is not authored by OGC but by the [IETF](https://fr.wikipedia.org/wiki/Internet_Engineering_Task_Force). One current limitation of GeoJSON is the fact that it is only handling one coordinate reference system (CRS): EPSG:4326. Yet the big interest of the internet for JSON based format makes it worth considering.


# Geo3DML

In [Geo3DML: A standard-based exchange format for 3D geological models](https://www.sciencedirect.com/science/article/abs/pii/S0098300417302716), the China Geological Survey studied the topic of 3D space geomodels. They proposed extensions of OGC standards are proposed, especially for geometries.


# Voxels


# The concept of gsml:MappedFeature in GeoSciML

The fact that models of the earth and their features can be represented in different way is something well understood and managed in GeoSciML thanks to the concept of MappedFeature that is defined [this way](https://docs.ogc.org/is/16-008/16-008.html#41):

> A MappedFeature is part of a geological interpretation. It provides a link between a notional feature (description package) and one spatial representation of it, or part of it (exposures, surface traces and intercepts, etc.).  The mapped features are the elements that compose a map, a cross-section, a borehole log, or any other representation.  The mappingFrame identifies the domain being mapped by the geometries.  For typical geological maps, the mapping frame is the surface of the earth (the 2.5D interface between the surface of the bedrock and whatever sits on it; atmosphere or overburden material for bedrock maps).  It can also be abstract frames, such as the arbitrary plane that forms a mine level or a cross-section, the 3D volume enclosing an ore body or the line that approximate the path of a borehole.