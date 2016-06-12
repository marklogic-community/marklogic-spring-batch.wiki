The jobs utility is the command line interface to execute a Spring Batch job.  

For a list of options and descriptions execute the following command

```
./jobs --help
```

The jobs utility can accept an arbitrary list of parameters to support any custom batch processing job.  It is then the responsibility of your Job Configuration to pass these parameters to the appropriate ItemReader/Writer/Processor.  

The jobs utility also includes a library of common jobs that can be executed against a MarkLogic database.  These jobs are predefined along with their accepted parameters and are listed below.  

Each job will have the standard set of parameters and any additional parameters that support the job.  
```  
./jobs --config <JOB_CONFIG> --host <TARGET_HOST> --port <REST_PORT> --username <USERNAME> --password <PASSWORD>
```

## DeleteDocuments 

JOBCONFIG = com.marklogic.spring.batch.job.DeleteDocumentsConfig.class

|OPTION| DESCRIPTION|
|---|---|
|collections|a comma separated list of collections to delete from the database|

## CORB

JOBCONFIG = com.marklogic.spring.batch.job.CorbConfig.class

|OPTION| DESCRIPTION|
|---|---|
|urisModule||
|transformModule||

## LoadXmlDocumentsFromDirectory
JOBCONFIG = com.marklogic.spring.batch.job.LoadXmlDocumentsFromDirectoryConfig.class

|OPTION| DESCRIPTION|
|---|---|
|input_file_path||

## LoadJsonDocumentsFromDirectory
JOBCONFIG = com.marklogic.spring.batch.job.LoadJsonDocumentsFromDirectoryConfig.class

|OPTION| DESCRIPTION|
|---|---|
|input_file_path||

