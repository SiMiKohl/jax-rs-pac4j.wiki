You need to add a dependency on:
 
- jax-rs-pac4j
  1. for Jersey (>=2.29) : the `jersey2-pac4j` library (<em>groupId</em>: **org.pac4j**, *version*: **5.0.0**)
  1. for Jersey (>=2.26 and <2.29) : the `jersey228-pac4j` library (<em>groupId</em>: **org.pac4j**, *version*: **5.0.0**)
  1. for Jersey (<2.26) : the `jersey225-pac4j` library (<em>groupId</em>: **org.pac4j**, *version*: **5.0.0**)
  1. for Resteasy (3) : the `resteasy3-pac4j` library (<em>groupId</em>: **org.pac4j**, *version*: **5.0.0**) and `resteasy-cdi` for CDI support
  1. for Resteasy (4 and 5) : the `resteasy5-pac4j` library (<em>groupId</em>: **org.pac4j**, *version*: **5.0.0**) and `resteasy-cdi` for CDI support
- the appropriate `pac4j` [submodules](http://www.pac4j.org/docs/clients.html) (<em>groupId</em>: **org.pac4j**, *version*: **5.4.0**): `pac4j-oauth` for OAuth support (Facebook, Twitter...), `pac4j-cas` for CAS support, `pac4j-ldap` for LDAP authentication, etc.

All released artifacts are available in the [Maven central repository](http://search.maven.org/#search%7Cga%7C1%7Cpac4j).
