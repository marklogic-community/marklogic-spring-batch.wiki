The best way to apply Spring Batch is to find inspiration from other jobs.  To help developers learn Spring Batch, this project has provided several [samples](https://github.com/marklogic-community/marklogic-spring-batch/tree/master/samples/src/main/java/com/marklogic/spring/batch/samples).  

# [YourJob](https://github.com/marklogic-community/marklogic-spring-batch/blob/master/samples/src/main/java/com/marklogic/spring/batch/samples/YourJobConfig.java)

This is a good starter template for any job that writes data to MarkLogic.  The ItemReader and ItemProcessor are the classes that should be customized. 

# [CorbJob](https://github.com/marklogic-community/marklogic-spring-batch/blob/master/samples/src/main/java/com/marklogic/spring/batch/samples/CorbJobConfig.java)

Simulates a CorbJob

# [ImportDocumentsAndExtractTextJob](https://github.com/marklogic-community/marklogic-spring-batch/blob/master/samples/src/main/java/com/marklogic/spring/batch/samples/ImportDocumentsAndExtractTextJobConfig.java)

Uses Apache Tika to filter text out from binary files and store into MarkLogic.

# [SqlDbToDataHubJob](https://github.com/marklogic-community/marklogic-data-hub/blob/2.0-develop/examples/spring-batch/src/main/java/com/marklogic/hub/job/SqlDbToHubJobConfig.java)

Example of migrating data from a relational database to the MarkLogic Data Hub

# [EntityEnrichmentJob](https://github.com/sastafford/idaho/blob/master/src/main/java/com/marklogic/idaho/EntityEnrichmentJobConfig.java)

Use Apache Natural Language Processing to enrich documents

