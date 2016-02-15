# Vision

Enterprise organizations spend enormous efforts to process, share, and retain their data.  One of the largest costs of managing data are the development and maintenance of batch processing programs.  Batch processing is the execution of one or more programs that takes a set of data files as input, processes the data, and produces a set of output data files without little to no human intervention.  Batch processing examples include extract, transform, load (ETL) processes, sending data sets to a data warehouse or BI reporting tool, or exporting data to another customer.  The challenges of batch processing can be deceptive even though the it may seem simple initially.  Unfortunately, many developers write code to perform only the functions required of the batch process and do not consider how it should work.  Consider the following requirements when judging how a batch process should work.    

* What happens when you have 8 hours to execute a batch process that takes 16 hours?    
* Do you have the capability to restart a batch process from a certain failure point? 
* How quickly can the batch processing program adapt to change?
* What is the level of difficulty for someone new to maintain a batch processing program?
* How much time does it take your team to create a new batch process?  

One leading enterprise database for the 21st century, MarkLogic, has decreased the time it takes to develop batch process programs due to its flexible data model and proven batch process programs like [CORB](http://developer.marklogic.com/code/corb) and [MarkLogic Content Pump](http://docs.marklogic.com/guide/mlcp).  But there are areas of improvement for other batch process programs like moving data from a RDBMS to MarkLogic, enrichment pipelines, and ad-hoc or multi-step batch processes that do not have any established best practices.    

The vision of the MarkLogic Spring Batch (MSB) project is to be the best batch processing solution for the MarkLogic platform.  The MSB provides a starter kit that provides integration tests, code examples, and reusable steps that will provide inspiration for most batch job types.  The MSB project is the marriage of the Java based batch processing framework, [Spring Batch](http://projects.spring.io/spring-batch/), and the [MarkLogic Java Client API](http://docs.marklogic.com/guide/java).  

# Setup

## Prerequisites
* You have admin access to a MarkLogic server
* You have access to JDK 1.8

## Procedure
1. Review [application.properties](https://github.com/sastafford/marklogic-spring-batch/blob/master/src/main/resources/config/application.properties) for connection information to MarkLogic.  
1. Set up your MarkLogic environment: **gradle mlDeploy**
1. Run integration and unit tests: **gradle test**
 1. See build/reports/test/index.html for full test report
