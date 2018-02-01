# What is MarkLogic Spring Batch?

MarkLogic Spring Batch (MSB) is an extension of the [Spring Batch](https://projects.spring.io/spring-batch/) project.  An understanding of [Spring Batch](https://projects.spring.io/spring-batch/) and the [Spring Framework](https://projects.spring.io/spring-framework/) is necessary to utilize this project.   

Spring Batch is a comprehensive batch framework designed to enable the development of robust batch applications.  The framework alone is not an Java executable application but provides plenty of standard and configurable components so you are not starting from scratch.

![GitHub version](https://badge.fury.io/gh/marklogic-community%2Fmarklogic-spring-batch.svg)

| Branch | Status |
| ------------- | ------------- |
| master | ![master](https://circleci.com/gh/sastafford/marklogic-spring-batch/tree/master.png?circle-token=e1b8b3198d3416fcb535509f2e7d600444ef153e)  |
| dev  | ![dev](https://circleci.com/gh/sastafford/marklogic-spring-batch/tree/dev.png?circle-token=e1b8b3198d3416fcb535509f2e7d600444ef153e)  |

# Why use Spring Batch and MarkLogic Spring Batch? 
 
1) Write less code to create custom batch processing jobs using MarkLogic
2) Built in fault tolerance and performance optimization
3) Code that will be easier to maintain

# How do I get started?

 * [Getting Started](Getting-Started) - a tutorial to build a sample program which builds random JSON and loads into MarkLogic. 
 * Read the [Spring Batch Cookbook](https://github.com/sastafford/spring-batch-cookbook) to view some existing programs utilizing SB and MSB. 

# Benefits

## Reusable Components

This project offers reusable ItemReaders, ItemProcessors, ItemWriters, Tasklets, Listeners, and other support classes to quickly create batch processing jobs around MarkLogic.  

 * [MarkLogic Components](http://sastafford.github.io/marklogic-spring-batch-core/javadoc/index.html)
 *  [File Components](http://sastafford.github.io/spring-batch-file/javadoc/index.html)
 * [RDBMS Components](http://sastafford.github.io/spring-batch-rdbms/javadoc/index.html)
 * [HTTP Infrastructure Components](http://sastafford.github.io/spring-batch-http/javadoc/index.html)
 * [Spring Batch](https://docs.spring.io/spring-batch/4.0.x/reference/html/appendix.html#listOfReadersAndWriters)

# MarkLogic JobRepository

Spring Batch has the concept of a [JobRepository](https://docs.spring.io/spring-batch/4.0.x/reference/html/domain.html#jobrepository) that serves as a persistent mechanism for the metadata generated from running batch processing jobs.  This project offers an implementation of the JobRepository using MarkLogic.  

To [setup the MarkLogicJobRepository](SetupMarkLogicJobRepository), use the mlJobRepo utility to bootstrap a JobRepository using MarkLogic.  

Once setup, then your JobConfig must access the required [Job Properties](JobProperties) to use the MarkLogic JobRepo.  

# Launching a Job  

## CommandLineJobRunner

The [CommandLineJobRunner](CommandLineJobRunner) allows the launching of a job through a command line Java executable instance.

If you wish to launch a job through an alternative method like a HTTP endpoint or some other trigger, then that is the responsibility of the developer.  

# Other Projects

 * [ml-migration-starter](https://github.com/rjrudin/ml-migration-starter) - Starter kit for migrating data from any database into MarkLogic using Spring Batch