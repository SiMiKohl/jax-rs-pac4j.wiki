### Version 4 to 5

- Java 11 is not required
- Pac4j v5 is now required
- SessionStoreProviders (`JaxRsSessionStoreProvider`, `GrizzlySessionStoreProvider` or `ServletSessionStoreProvider`) must be now be registered separately. Alternatively, use the easier way of registering with the new Features (`Pac4JFeature`, `Pac4JServletFeature` or `Pac4JGrizzlyFeature`). For more details see [Security-configuration](Security-configuration).

### To version 4

- Version 4.x of pac4j is now required.
