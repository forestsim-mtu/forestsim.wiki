Since ForestSim was developed to study NIPFO behaviors it defaults to the assumption that NIPFOs will be either economic optimizes, or multi-objective owners (MOOs) who generally focus on ecosystem services. The protected ``createAgent`` method of the ``ForestSim`` class calls the abstract ``createEconomicAgent`` or ``createEcosystemsAgent`` based upon the percentage of each requested. However, advanced models using ForestSim may call for additional agent types. For those scenarios, overriding the default behavior of ``createAgent`` is needed.

In this example we are overriding ``createAgent`` to check the attributes for the parcel provided. If an ``INDUSTRIAL`` flag is present, then an industrial agent is created, otherwise, default behavior is used.

```java
@Override
protected ParcelAgent createAgent(LandUseGeomWrapper lu, double probablity) {
  // Check the parcel to see if it is industrial
  AttributeValue industrialForest = lu.getAttributes().get("INDUSTRIAL");
  if (industrialForest.getInteger() == 1) {
    return createIndustrialAgent(random, lu);
  }
  // Defer to default behavior
  return super.createAgent(lu, probablity);
}
```