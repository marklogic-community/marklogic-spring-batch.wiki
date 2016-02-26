# Vision Statement

Enterprise organizations spend enormous efforts to manage their data.  One of the largest costs of managing data is the development and maintenance of batch processing programs.  Batch processing is the execution of one or more programs that takes a set of data files as input, processes the data, and produces output data files with minimized human intervention.  Batch processing examples include extract, transform, load (ETL) processes, processing monthly statements at banks, enriching existing data with a third party tool, or exporting data into a format needed for another customer.  The challenges of batch processing can be deceptive even though the it may seem simple initially.  Sometimes developers write code to perform only the business functions required of the batch process and do not consider how it _should_ work.  Consider the following non-functional requirements when judging how a batch process should work.    

* What happens when you have 8 hours to execute a batch process that takes 16 hours?    
* Do you have the capability to restart a batch process from a certain failure point? 
* How quickly can the batch processing program adapt to change?
* What is the level of difficulty for someone new to maintain a batch processing program?
* How much time does it take your team to create a new batch process?  
* Did the batch processing function finish or fail?  

To address this common plumbing needed for every batch processing job, the [Spring Batch](http://docs.spring.io/spring-batch/trunk/reference/html/) project was started.   The goals of Spring Batch include concurrent batch processing, the ability to restart after failure, partial processing (skipping data), and reuse of common batch processing components.  These are common issues when running a batch processing job when managing your data with MarkLogic.  Once it was realized that this Java based batch processing framework, [Spring Batch](http://projects.spring.io/spring-batch/) could be paired up with the [MarkLogic Java Client API](http://docs.marklogic.com/guide/java) the MarkLogic Spring Batch (MSB) project was born.  

**The vision of the MarkLogic Spring Batch (MSB) project is to be the BEST batch processing solution for the MarkLogic platform.** 

# Goals 
* To develop a batch processing solution that is reliable, robust, and high performing.   
* To reduce the amount of time it takes to build batch processing jobs in MarkLogic

# Objectives
* Reduce the time it takes to run an Extract, Transform, Load batch job from a relational database
* Reduce the time it takes to ETL data from the filesystem
* Reduce the time it takes to export data from MarkLogic
* Educate developers on the best practices to execute batch processing jobs with MarkLogic
* Persist the Job execution metadata to a MarkLogic database
* Provide reusable software components that can be assembled to quickly shorten the time it takes to build a custom batch processing job

# Strategies
* To educate developers of using MarkLogic Spring Batch through the use of integration and unit tests
* To promote the Java surface area of MarkLogic to help encourage development on the MarkLogic platform. 



The goals for this project is to provide a starter kit that provides code examples, integration and unit tests, and reusable code that will provide inspiration and guidance for most batch job types.  


