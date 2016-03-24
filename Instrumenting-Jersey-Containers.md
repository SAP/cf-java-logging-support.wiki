# Introduction
Jersey Container instrumentation is implemented as a combination of a [container request filter](https://jersey.java.net/apidocs-javax.jax-rs/2.0.1/javax/ws/rs/container/ContainerRequestFilter.html) and a [container response filter](https://jersey.java.net/apidocs-javax.jax-rs/2.0.1/javax/ws/rs/container/ContainerResponseFilter.html) as defined in the [Java API for RESTful Services (JAX-RS), Version 2.0](https://jcp.org/en/jsr/detail?id=339)

# Enabling the Feature
In order to make this feature available in your application, you need to add the corresponding library to your Maven dependencies in your application's pom.xml like this, assuming that you've also defined a property cf-logging-version that refers to the latest version of this feature:
```xml
  <!-- We're using the Servlet Filter instrumentation -->
  <dependency>
    <groupId>com.sap.hcp.cf.logging</groupId>
    <artifactId>cf-java-logging-support-jersey</artifactId>
    <version>${cf-logging-version}</version>
  </dependency>
```

# Enabling the Request/Response Filters
One way to enable the filters is to programmatically as done in the [sample application](https://github.com/SAP/cf-java-logging-support/blob/master/sample/src/main/java/com/sap/hcp/cf/sample/jersey/SampleApp.java):

```java
public class SampleApp extends Application {
  @Override
  public Set<Class<?>> getClasses() {
    Set<Class<?>> result = new HashSet<Class<?>>();
    result.add(Sample.class);
    result.add(RequestMetricsDynamicBinding.class);
    return result;
  }
}
```

Here, we add our [RequestMetricsDynamicBinding](https://github.com/SAP/cf-java-logging-support/blob/master/cf-java-logging-support-jersey/src/main/java/com/sap/hcp/cf/logging/jersey/filter/RequestMetricsDynamicBinding.java) as a [provider](https://jersey.java.net/apidocs-javax.jax-rs/2.0.1/javax/ws/rs/ext/Provider.html) which, in turn, will register the two filter implementations.    