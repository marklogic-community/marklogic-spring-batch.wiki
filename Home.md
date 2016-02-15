# Vision

# Vision

Enterprise organizations spend enormous efforts to process, share, and retain their data.  One of the largest costs of managing data are the development, monitoring, and maintenance of batch processing programs.  Batch processing is the execution of one or more programs that takes a set of data files as input, processes the data, and produces a set of output data files without little to no human intervention.  Batch processing examples include extract, transform, load (ETL) processes, sending data sets to a data warehouse or BI reporting tool, or exporting data to another customer.  The challenges of batch processing can be deceptive even though the it may seem simple initially.  Unfortunately, many developers write code to perform only the functions required of the batch process and do not consider how it should work.  Consider the following requirements.    

* What happens when you have 8 hours to execute a batch process that takes 16 hours?    
* Do you have the capability to restart a batch process from a certain failure point? 
* How quickly can the batch processing program adapt to change?
* What is the level of difficulty for someone new to maintain a batch processing program?
* How much time does it take your team to create a new batch process?  

A developer typically discovers these requirements once their code has been deployed, resulting in additional costs.  The next time they write their next batch process, they are on the market for a tool that will help perform this type of work.  This typically can be a difficult effort as well since there is many batch processing tools only handle certain types of batch processing. 

# About

The MarkLogic Spring Batch project is the integration between the Java based batch processing framework, [Spring Batch](http://projects.spring.io/spring-batch/), and the [MarkLogic Java Client API](http://docs.marklogic.com/guide/java).  Although there are existing Java batch processing utilities such as [CORB](http://developer.marklogic.com/code/corb) and [MLCP](http://docs.marklogic.com/guide/mlcp), there does not exist a robust and reusable solution for a custom batch processing.  Spring Batch provides the foundation of reliability and performance and allows developers to focus in on the sequential set of business transactions.     

# Components

## MarkLogic Spring Batch Admin
[MarkLogic Spring Batch Admin](http://docs.spring.io/spring-batch-admin/) 


# Setup
1. gradle mlDeploy

## Configuration
See [application.properties](https://github.com/sastafford/marklogic-spring-batch/blob/master/src/main/resources/config/application.properties) for connection to MarkLogic.  