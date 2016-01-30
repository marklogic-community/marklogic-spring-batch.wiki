# MarkLogic Spring Batch Project

The MarkLogic Spring Batch project is the integration between the Java based batch processing framework, [Spring Batch](http://projects.spring.io/spring-batch/), and the [MarkLogic Java Client API](http://docs.marklogic.com/guide/java).  Although there are existing Java batch processing utilities such as [CORB](http://developer.marklogic.com/code/corb) and [MLCP](http://docs.marklogic.com/guide/mlcp), there does not exist a robust and reusable solution for a custom batch processing.  Spring Batch provides the foundation of reliability and performance and allows developers to focus in on the sequential set of business transactions.     

# Components

## MarkLogic Spring Batch Admin
[MarkLogic Spring Batch Admin](http://docs.spring.io/spring-batch-admin/) 

## Reusable Steps

### Corb

### Ingest Geonames

# Setup
1. gradle mlDeploy

## Configuration
See [application.properties](https://github.com/sastafford/marklogic-spring-batch/blob/master/src/main/resources/config/application.properties) for connection to MarkLogic.  

## Jobs
 * loadGeonamesJob - [Geonames](http://www.geonames.org) - Geonames is an example of a CSV file with a few lookup values
 * corbJob - Runs a basic corb job.  Executes uris module (/uris.xqy) and process module (/process.xqy).  Uris module should only return uris, no count needed.  See \marklogic-spring-batch\src\test\java\com\marklogic\client\spring\batch\corb\CorbTest.java
 

# Geonames Ingest
Spring Batch - 1 thread
22:49:50.295 [main] INFO  c.marklogic.spring.batch.Application - Started Application in 288.748 seconds (JVM running for 289.753)

Spring Batch - 8 threads
22:53:41.501 [main] INFO  c.marklogic.spring.batch.Application - Started Application in 109.103 seconds (JVM running for 109.8)
