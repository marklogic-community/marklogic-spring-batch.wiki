The goal of this tutorial is to demonstrate how to build a batch processing program for MarkLogic using Spring Batch.  It is assumed that the reader is familiar with the terminology of Spring Batch and Gradle and has an Internet connection to download required dependencies.  

1. [[Install Software|Getting-started#install-software]]
2. [[Set up Spring Batch Project|Getting-started#set-up-spring-batch-project]]
3. [[Add Dependencies to Project|Getting-started#add-dependencies-to-project]]
4. [[Create Job configuration class|Getting-started#create-job-configuration-class]]
5. [[Create Job properties|Getting-started#create-job-properties]]
6. [[Test|Getting-started#test]]
7. [[Execute|Getting-started#execute]]
8. [[Install|Getting-started#install]]
9. [[Help|Getting-started#help]]


## Install Software
 
 + [Java Development Kit 1.8+](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html)
 + [Gradle 3+](https://www.gradle.org)
 + [mlJobRepo](https://github.com/marklogic-community/marklogic-spring-batch/releases)

Make sure that both Java and Gradle commands are in your path variable.  Gradle is a requirement for the purposes of this getting started exercise.  It is not a requirement when building a MarkLogic Spring Batch application (but it is highly recommended)

The mlJobRepo program installs a MarkLogicJobRepository in your MarkLogic install.  Follow the [mlJobRepo instructions](MarkLogicJobRepository) to setup. 

## Set up Spring Batch Project

Create an example project folder and name it 'sb-sample'.  Open a command prompt and change to this newly created directory.  All the following commands will be executed in this folder.  

    mkdir sb-sample
    cd sb-sample

Let's start by initializing our project via Gradle. 

    gradle init --type java-application    

The init gradle command will create a few artifacts that will serve as a starting point.  

 - build.gradle
 - settings.gradle
 - gradlew - [The Gradle Wrapper](https://docs.gradle.org/4.0/userguide/gradle_wrapper.html)
 - Source Code Folders
   - src
     - main
       - java
         - App.java
     - test
       - java 
         - AppTest.java

Go ahead and remove App.java and AppTest.java.  They will not be used in this tutorial. 

## Add Dependencies to Project

Next, add the MarkLogic Spring Batch dependencies in your gradle file.  Open build.gradle and remove any existing lines in the _dependencies_ section.  Add the following lines in the _dependencies_ section.  
 
    compile 'com.marklogic:marklogic-spring-batch-core:1.+'
    testCompile 'com.marklogic:marklogic-spring-batch-test:1.+'

When you build your batch programming program, gradle will import these jars that will help you execute your program.  These libraries include the Spring Batch jar files. 

> The jar files for MarkLogic Spring Batch are hosted in a Maven site called [JCenter](http://jcenter.bintray.com/).  

## Create Job Configuration Class

The main code file for a Spring Batch program is the _Job Config_ class.  This wires up the necessary piece parts of your job.  For this example, we are going to copy an existing JobConfig class and use that for a starting point.  The Job will generate 100 json files and write that to MarkLogic.  

Please copy the [YourJobConfig](https://raw.githubusercontent.com/marklogic-community/marklogic-spring-batch/master/samples/src/main/java/YourJobConfig.java) java file and save under the src/main/java directory as _YourJobConfig.java_. 

Before we go any further, let's highlight some dependency injection.  

```java
@EnableBatchProcessing
@Import(value = {
        com.marklogic.spring.batch.config.MarkLogicBatchConfiguration.class,
        com.marklogic.spring.batch.config.MarkLogicConfiguration.class})
@PropertySource("classpath:job.properties")
```

 * [EnableBatchProcessing](http://docs.spring.io/spring-batch/apidocs/org/springframework/batch/core/configuration/annotation/EnableBatchProcessing.html) This annotation will inject several Spring Batch objects and implicitly indicates this class a Spring configuration class.    

 * [MarkLogicBatchConfiguration](https://raw.githubusercontent.com/marklogic-community/marklogic-spring-batch/master/core/src/main/java/com/marklogic/spring/batch/config/MarkLogicBatchConfiguration.java).  This class has several purposes.  First, this file will inject the [MarkLogicBatchConfigurer](https://raw.githubusercontent.com/marklogic-community/marklogic-spring-batch/master/core/src/main/java/com/marklogic/spring/batch/config/MarkLogicBatchConfigurer.java).  This class injects several core Spring Batch base classes including the MarkLogicJobRepository.  This object enables job metadata to be persisted in MarkLogic.  This Spring configuration class will also indicate the property values needed to connect to the MarkLogic Job Repository.  
 
 * [MarkLogicConfiguration](https://raw.githubusercontent.com/marklogic-community/marklogic-spring-batch/master/core/src/main/java/com/marklogic/spring/batch/config/MarkLogicConfiguration.java).  This configuration class injects DatabaseClientProvider object needed by the job to read or write data from MarkLogic.  

 * [PropertySource](https://docs.spring.io/autorepo/docs/spring/current/javadoc-api/org/springframework/context/annotation/PropertySource.html).  This Spring annotation indicates where to find the property values needed by the job.

You have the option of using other configurations in your job.  

The goal of this project are to provide reusable ItemReaders, ItemProcessors, ItemWriters, and Tasklets to save in code writing.  Let's highlight some of those components here. 

[MarkLogicItemWriter](https://github.com/marklogic-community/marklogic-spring-batch/blob/master/infrastructure/src/main/java/com/marklogic/spring/batch/item/writer/MarkLogicItemWriter.java).  The MarkLogicItemWriter takes a variable number of [DocumentWriteOperation](https://github.com/marklogic-community/marklogic-spring-batch/tree/master/infrastructure/src/main/java/com/marklogic/spring/batch/item) objects and writes to MarkLogic.  If you are running MarkLogic 9, the MarkLogicItemWriter utilizes DMSDK to write those documents in a performant way.  You can also switch to an XCC connection if needed.  

    ItemWriter<DocumentWriteOperation> writer = new MarkLogicItemWriter(databaseClient);  

[MarkLogicItemProcessor](https://github.com/marklogic-community/marklogic-spring-batch/blob/master/infrastructure/src/main/java/com/marklogic/spring/batch/item/processor/MarkLogicItemProcessor.java)

Also check out the [AbstractMarkLogicItemProcessor](https://github.com/marklogic-community/marklogic-spring-batch/blob/master/infrastructure/src/main/java/com/marklogic/spring/batch/item/processor/AbstractMarkLogicItemProcessor.java).

## Create job properties

Copy this [job.properties](https://raw.githubusercontent.com/marklogic-community/marklogic-spring-batch/master/core/src/test/resources/job.properties) file and save under your src/main/resources folder.  Modify the property values for your environment.  It is assumed that you have a target database to write your data.

Assumption is the target and MarkLogicJobRepository are being hosted on the same application server and database.  

## Create log4j properties

Copy [log4j.properties](https://raw.githubusercontent.com/marklogic-community/marklogic-spring-batch/master/samples/src/test/resources/job.properties) file to the src/main/resources directory.  

## Execute

A simple way to execute your Spring Batch program is to add a gradle task that executes the main program.  MarkLogic Spring Batch supplies a class to execute a Spring Batch Job called [CommandLineJobRunner](CommandLineJobRunner) which expects two parameters (job_path and job_id) and a variable number of JobParameters.  

Refer to [CommandLineJobRunner](CommandLineJobRunner) for help with command line options.   

    task runYourJob(type: JavaExec) {
         main = 'com.marklogic.spring.batch.core.launch.support.CommandLineJobRunner'
         classpath = sourceSets.test.runtimeClasspath
         args = ["--job_path", "YourJobConfig",
            "--job_id", "yourJob",
            "--output_collections", "yourJob",
            "--chunk_size", "50",
            "--thread_count", "1",
            "--next"]
     }

## Install 

To create the actual program, we are leveraging the [Gradle Application plugin](https://docs.gradle.org/4.0/userguide/application_plugin.html) that exists in your build.gradle file.  But before we generate an actual executable program, we must specify the main class.  Open your build.gradle file and find the line that sets the _mainClassName_ property and set to the following. 

    mainClassName = 'com.marklogic.spring.batch.core.launch.support.CommandLineJobRunner'  

Now that the mainClass is set then the following command will install the batch processing program under the build folder.  

    gradle installDist

This command will execute the YourJob program.  It will write 100 json files to your content database.  

    build\install\sb-sample\bin\sb-sample.bat --job_path YourJobConfig --job_id yourJob --output_collections test --next

## Test

1. Copy [YourJobTest](https://raw.githubusercontent.com/marklogic-community/marklogic-spring-batch/master/samples/src/test/java/YourJobTest.java) to src/test/java
2. Copy job.properties into src/test/resources
3. gradle test

### Help  

To access the help dialog from the CommandLineJobRunner

    samples\build\install\samples\bin\samples.bat --help

