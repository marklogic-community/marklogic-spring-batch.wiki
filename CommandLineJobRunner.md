# Command Line Options

## Universal Parameters

 - job_path (required): the xml application context containing a Job
 - job_id (required): the name of the job or the id of a job execution (for -stop, -abandon or -restart).
 - restart: (optional) to restart the last failed execution
 - stop: (optional) to stop a running execution
 - abandon: (optional) to abandon a stopped execution
 - next: (optional) to start the next in a sequence according to the JobParametersIncrementer in the Job
 
## Job Parameters

The CommandLineJobRunner can take 0 to many parameters that will be used to launch a job specified in the form of '--key value' pairs.  The definition of the job parameters are indicated in the JobConfig.  

JobParametersIncrementer - TBD

## Code

[CommandLineJobRunner](https://raw.githubusercontent.com/marklogic-community/marklogic-spring-batch/master/core/src/main/java/com/marklogic/spring/batch/core/launch/support/CommandLineJobRunner.java)
