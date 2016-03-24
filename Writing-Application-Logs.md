# The Basics
As outlined in the [Introduction](https://github.com/SAP/cf-java-logging-support/blob/master/README.md), we do support applications that write logs using the [slf4j API](http://www.slf4j.org/) in combination with one of the API implementations [logback](http://logback.qos.ch/) or [log4j2](http://logging.apache.org/log4j/2.x/).

So you need to decide 

* which logging implementation you use, 
* set your Maven dependencies, and
* adjust your logging configurations accordingly

We'll give details in the following sub sections
  
## Using logback
### Maven Dependencies
As we're talking about application logs in this section, we're only using the [core feature](https://github.com/SAP/cf-java-logging-support/tree/master/cf-java-logging-support-core) and link it with the [logback implementation](https://github.com/SAP/cf-java-logging-support/tree/master/cf-java-logging-support-logback). Since the core feature is pulled as a dependency in the logback implementation, we'll end up with a dependency list like this:

```xml
  <!-- pulls cf-java-logging-support-core feature -->
  <dependency>
    <groupId>com.sap.hcp.cf.logging</groupId>
    <artifactId>cf-java-logging-support-logback</artifactId>
    <version>${cf-logging-version}</version>
  </dependency>
  <!-- logback -->
  <dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.1.3</version>
  </dependency>
```
### Logging Configuration
Our logback implementation provides a dedicated _logback encoder_ which you want to configure as your default in your `logback.xml` like this:

```xml
<configuration debug="false" scan="false">
    <appender name="STDOUT-JSON" class="ch.qos.logback.core.ConsoleAppender">
       <encoder class="com.sap.hcp.cf.logback.encoder.JsonEncoder"/>
    </appender>
    <root level="${LOG_ROOT_LEVEL:-WARN}">
       <appender-ref ref="STDOUT-JSON" />
    </root>
</configuration>
```

## Using log4j2
### Maven Dependencies
As we're talking about application logs in this section, we're only using the [core feature](https://github.com/SAP/cf-java-logging-support/tree/master/cf-java-logging-support-core) and link it with the [logback implementation](https://github.com/SAP/cf-java-logging-support/tree/master/cf-java-logging-support-logback). Since the core feature is pulled as a dependency in the logback implementation, we'll end up with a dependency list like this:

```xml
  <!-- pulls cf-java-logging-support-core feature -->
  <dependency>
    <groupId>com.sap.hcp.cf.logging</groupId>
    <artifactId>java-logging-support-log4j2</artifactId>
    <version>${cf-logging-version}</version>
  </dependency>
  <!-- log4j2 -->
  <dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-slf4j-impl</artifactId>
    <version>2.4.1</version>
  </dependency>
  <dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-core</artifactId>
    <version>2.4.1</version>
  </dependency>
```
### Logging Configuration
Our logback implementation provides a dedicated _logback encoder_ which you want to configure as your default in your `logback.xml` like this:

```xml
<configuration debug="false" scan="false">
    <appender name="STDOUT-JSON" class="ch.qos.logback.core.ConsoleAppender">
       <encoder class="com.sap.hcp.cf.logback.encoder.JsonEncoder"/>
    </appender>
    <root level="${LOG_ROOT_LEVEL:-WARN}">
       <appender-ref ref="STDOUT-JSON" />
    </root>
</configuration>
```