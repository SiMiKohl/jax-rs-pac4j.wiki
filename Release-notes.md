See the [pac4j release notes](http://www.pac4j.org/docs/release-notes.html) as well.

### Version 1.0.0:
* This is the first version of the library, based on pac4j 1.9.4.
* For JAX-RS:
 * Annotations support to protect resource methods
 * Global security filter to protected a whole application
 * No session (i.e., no indirect clients) support by default
* For Servlet-based and Grizzly containers:
 * Session support
* For Jersey:
 * Pac4j profile injection in methods parameters