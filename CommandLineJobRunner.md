# How do I use the CommandLineJobRunner?

The CommandLineJobRunner provides the capability to launch a Job via the command line.  It contains the main method to execute the Java application.  

## Standard Parameters

 - job_path (required): the full package and class containing the JavaConfig application context specifying the Job
 - job_id (required): the name of the job bean
 - next: (optional) to start the next in a sequence according to the JobParametersIncrementer in the JobConfig
 - restart: (optional) to restart the last failed execution
 - stop: (optional) to stop a running execution
 - abandon: (optional) to abandon a stopped execution
 - help: (optional) provide docs on parameters

The job_id parameter corresponds to the name of the Job bean in the JobConfig file.  In this example, job_id would be set to jobName.

    @Bean(name = "jobName")
    public Job job()
 
Each JobExecution requires a unique set of JobParameters.  If a job is executed with the same set of jobParameters, an error would be thrown.  The next parameter allows an extra parameter to be passed to make the set of parameters unique.  This can be avoided altogether by adding an incrementer to the construction of the Job bean.  

    public Job job(JobBuilderFactory jobBuilderFactory,
                   Step importDelimitedFileStep) {
        return jobBuilderFactory.get("importDelimitedFile")
                .start(importDelimitedFileStep)
                .incrementer(new RunIdIncrementer())
                .build();
    }

## Job Parameters

The CommandLineJobRunner can take 0 to many parameters that will be used to launch a job specified in the form of '--key value' pairs.  This is useful to pass custom job parameters like output_collections into the Job.  The definition of the job parameters are indicated in the JobConfig.  

## Executing via Gradle

To create a gradle task to execute a job, the only requirement is to add a  JavaExec task.

    task executeJob(type: JavaExec) {
        main = 'com.marklogic.spring.batch.core.launch.support.CommandLineJobRunner'
        classpath = sourceSets.test.runtimeClasspath
        args = ["--job_path", "com.marklogic.batch.JobConfig",
                "--job_id", "importDelimitedFile",
                "--next",
                "--customParam", "value"]
    }

Another method is to utilize the [application plugin](https://docs.gradle.org/current/userguide/application_plugin.html).  The Application plugin facilitates creating an executable JVM application. It makes it easy to start the application locally during development, and to package the application as a TAR and/or ZIP including operating system specific start scripts.

    mainClassName = "com.marklogic.spring.batch.core.launch.support.CommandLineJobRunner"
