Spring Batch has the concept of a [JobRepository](http://docs.spring.io/spring-batch/trunk/reference/html/domain.html#domainJobRepository) that serves as a persistent mechanism for batch processing jobs.  MarkLogic Spring Batch offers a JobRepository implementation using MarkLogic.  

A program is provided to users to deploy or undeploy a MarkLogicJobRepository.  
## Install

Download and unzip to local drive

[mlJobRepo.zip](https://github.com/marklogic-community/marklogic-spring-batch/releases)

## Help

    mlJobRepo --help

## Deploy Example

    mlJobRepo.bat --host localhost --port 8201 --name ml-job-repository --username admin --password admin

## Undeploy Example

    mlJobRepo.bat --undeploy --host localhost --port 8201 --name ml-job-repository --username admin --password admin

