# The Basics
As outlined in the [Introduction](../../README.md), we do support applications that write logs using the [slf4j API](http://www.slf4j.org/) in combination with one of the API implementations [logback](http://logback.qos.ch/) or [log4j2](http://logging.apache.org/log4j/2.x/).

So you need to decide 

* which logging implementation you use, 
* set your Maven dependencies, and
* adjust your logging configurations accordingly

We'll give details in the following sub sections
  
## Using logback
### Maven Dependencies
As we're talking about application logs in this section, we're only using the [core feature](../../cf-java-logging-support-core)