To understand this project, an understanding of [Spring Batch](https://projects.spring.io/spring-batch/) and the [Spring Framework](https://projects.spring.io/spring-framework/) is required.  MarkLogic Spring Batch is an extension of the Spring Batch project.    

Once you have an understanding of Spring Batch, start with the [Getting Started](Getting-Started) page.  This will provide a tutorial on how to build your first Spring Batch based program using MarkLogic. 

# Reusable Components

This project offers reusable ItemReaders, ItemProcessors, and ItemWriters to quickly create batch processing jobs around MarkLogic.  These reusable components are infrastructure components.  

 * [MarkLogic Components](http://sastafford.github.io/marklogic-spring-batch-core/javadoc/index.html)
 * [File Components](http://sastafford.github.io/spring-batch-file/javadoc/index.html)
 * [RDBMS Components](http://sastafford.github.io/spring-batch-rdbms/javadoc/index.html)
 * [HTTP Infrastructure Components](http://sastafford.github.io/spring-batch-http/javadoc/index.html)
 * [Spring Batch](https://docs.spring.io/spring-batch/4.0.x/reference/html/appendix.html#listOfReadersAndWriters)

# MarkLogic JobRepository

Spring Batch has the concept of a [JobRepository](http://docs.spring.io/spring-batch/trunk/reference/html/domain.html#domainJobRepository) that serves as a persistent mechanism for batch processing jobs.  This project offers an implementation of the JobRepository using MarkLogic.  

To [setup the MarkLogicJobRepository](SetupMarkLogicJobRepository), use the mlJobRepo utility to bootstrap a JobRepository using MarkLogic.  

# Launching a Job  

## CommandLineJobRunner

The [CommandLineJobRunner](CommandLineJobRunner) allows the launching of a job via the command line.






 
