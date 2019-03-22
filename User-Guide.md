This page will detail for users how ForestSim works.

# FAQ
Q. What does "An error occurred while preparing the marketplace: edu.mtu.simulation.ForestSimException: initializeMarketplace() called even though market place model was indicated." mean?

A. When useAggregateHarvester() returns false, ForestSim defers to your model for intilization of the agents in the marketplace by calling initializeMarketplace(). However, if you fail to override the method in your model the default version is called which generate an error. To correct the problem simply override the method in your model,


```java
@Override
protected void initializeMarketplace() throws ForestSimException {
	// TODO Marketplace implementation details
}
```

Q. Why am I seeing "WARNING: discarded [NUMBER] parcels due to invalid geometry." in my output? 

A. There are two main causes of this that you should be aware of. First, depending upon the size of the parcel and the size of the pixels in your raster, there may not be enough of the pixel in the parcel's polygon for it to register. In this cases you should double check the geometry in a GIS program like [GRASS GIS](https://grass.osgeo.org/). Second, all files being used in the model (e.g., NLCD raster, parcel polygon's, etc.) need to have the same projection. ForestSim is not capable of automatically adjusting the projection(s) for the model.

Q. Why are my pixels sizes/areas so unusual? In ArcMap it shows that they are set to 30 meters.

A. ForestSim uses the cellsize that is reported in the ESRI ASCII file, so double check that they match watch you expect. It's not uncommon for the cellsize to contain a value such as 0.00034716135928183 which would imply that the pixel dimensions are in arc seconds.