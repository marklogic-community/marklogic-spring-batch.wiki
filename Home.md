# Vision

Enterprise organizations spend enormous efforts to process, share, and retain their data.  One of the largest costs of managing data are the development and maintenance of batch processing programs.  Batch processing is the execution of one or more programs that takes a set of data files as input, processes the data, and produces a set of output data files without little to no human intervention.  Batch processing examples include extract, transform, load (ETL) processes, transforming data, enhancing data, or exporting data to another customer.  The challenges of batch processing can be deceptive even though the it may seem simple initially.  Unfortunately, many developers write code to perform only the functions required of the batch process and do not consider how it should work.  Consider the following requirements when judging how a batch process should work.    

* What happens when you have 8 hours to execute a batch process that takes 16 hours?    
* Do you have the capability to restart a batch process from a certain failure point? 
* How quickly can the batch processing program adapt to change?
* What is the level of difficulty for someone new to maintain a batch processing program?
* How much time does it take your team to create a new batch process?  

One leading enterprise database for the 21st century, MarkLogic, has decreased the time it takes to develop batch process programs due to its flexible data model and proven batch process programs like [CORB](http://developer.marklogic.com/code/corb) and [MarkLogic Content Pump](http://docs.marklogic.com/guide/mlcp).  But there are areas of improvement for custom built batch process programs like moving data from a RDBMS to MarkLogic, enrichment pipelines, and ad-hoc or multi-step batch processes.    

The vision of the MarkLogic Spring Batch (MSB) project is to be the best batch processing solution for the MarkLogic platform.  The MSB provides a starter kit that provides integration tests, code examples, and reusable steps that will provide inspiration for most batch job types.  The MSB project is the marriage of the Java based batch processing framework, [Spring Batch](http://projects.spring.io/spring-batch/), and the [MarkLogic Java Client API](http://docs.marklogic.com/guide/java).  

# Setup

## Prerequisites
* [MarkLogic Server](http://developer.marklogic.com/products)
* Java Development Kit 1.8
* Git

## Execute Tests
1. Review the connection properties listed in [application.properties](https://github.com/sastafford/marklogic-spring-batch/blob/master/src/main/resources/config/application.properties).  

1. Set up your MarkLogic environment.  MarkLogic deployment uses [Gradle](http://gradle.org/) and the [MarkLogic Gradle Plugin](http://developer.marklogic.com/code/ml-gradle). 
````
./gradlew mlDeploy
````

1. Run integration and unit tests
````
./gradlew test
````

1. If all tests passed, then you are setup and ready to go!  The test report can be reviewed at build/reports/tests/index.html for full test report.  If you get failures please contact @sastafford.  
