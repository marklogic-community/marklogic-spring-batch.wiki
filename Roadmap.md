# MarkLogic Spring Batch Admin Application
The MarkLogic Batch Admin Application (Batch Admin) is a standalone application that is used to monitor and report on the batch job executions across many jobs.  

1. [Persist the JobRepository in MarkLogic](https://github.com/sastafford/marklogic-spring-batch/milestones/Persist%20a%20Job%20Repository%20in%20MarkLogic)
1. Create MarkLogic Job Explorer
1. Create/Reuse Spring Batch Admin User Interface
  1. View Jobs
  1. Monitor Job Instances and Job Executions
  1. Configure Job Alerts
  1. Start/Stop Jobs
  1. Create Job
  1. Configure Steps

# Batch Processing Use Cases

Each batch processing use case will have at least one integration test to demonstrate capability and should be used as a code example.  The ItemReader, ItemProcessor, and ItemWriter should also have Javadocs included.  

## [Ingest from a relational database](https://github.com/sastafford/marklogic-spring-batch/milestones/Ingest%20from%20a%20Relational%20Database)
1. One to many relationship
1. Many to Many relationship

## [Import from File System](https://github.com/sastafford/marklogic-spring-batch/milestones/Ingest%20XML/JSON%20from%20filesystem)
1. Load data from CSV (Geonames)
1. Load data from individual XML documents
1. Load data from individual JSON documents
1. Load data from zip file
1. Load binaries (PDF) with metadata extraction (Apache Tika)
1. Load binaries (JPG) with metadata extraction (Apache Tika)
1. Load text files with NLP (Apache NLP)
1. Split large XML documents into multiple documents
1. Load data from line-delimited JSON files
1. Load triple (turtle) data (use Apache Jena/Seasme)

## Enrich documents against a taxonomy

## Transform 
1. CORB Use Case

## [Export](https://github.com/sastafford/marklogic-spring-batch/milestones/Export%20data%20from%20MarkLogic%20database)
1. Export documents to file system
1. Export documents to an archive file
1. Transform content during export

# [Execute MarkLogic Spring Batch Application](https://github.com/sastafford/marklogic-spring-batch/milestones/Execute%20MarkLogic%20Spring%20Batch%20Job)
1. Sample Application
1. Gradle ML Spring Batch Plugin
1. Scheduler