The JobRepository is the persistence mechanism for all of JobExecution metadata.  It provides CRUD operations for a JobLauncher, Job, and Step implementations. When a Job is first launched, a JobExecution is obtained from the repository, and during the course of execution StepExecution and JobExecution implementations are persisted by passing them to the repository.  Spring Batch normally persists this information to a relational database but this project has enabled persisting this data to a MarkLogic database instead.  

The [MarkLogicJobRepository](https://github.com/sastafford/marklogic-spring-batch/blob/master/src/main/java/com/marklogic/spring/batch/core/repository/MarkLogicJobRepository.java) is responsible for persisting Job metadata information to MarkLogic.  

Addding the following annotation class level annotation will load the MarkLogicJobRepository.

    @ActiveProfiles(profiles = "marklogic", inheritProfiles = false)