# Introduction
This page will go more in-depth on the technical details of ForestSim.

# Tutorials
* [Expanding Agent Types](https://github.com/forestsim-mtu/forestsim/wiki/Expanding-Agent-Types)

# FAQ
Q. What does "An error occurred while preparing the marketplace: edu.mtu.simulation.ForestSimException: initializeMarketplace() called even though market place model was indicated." mean?

A. When useAggregateHarvester() returns false, ForestSim defers to your model for intilization of the agents in the marketplace by calling initializeMarketplace(). However, if you fail to override the method in your model the default version is called which generate an error. To correct the problem simply override the method in your model,


```java
@Override
protected void initializeMarketplace() throws ForestSimException {
	// TODO Marketplace implementation details
}
```
