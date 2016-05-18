[MarkLogicBatchConfiguration](https://github.com/sastafford/marklogic-spring-batch/blob/master/src/main/java/com/marklogic/spring/batch/configuration/MarkLogicBatchConfiguration.java) is the base configuration class providing common structure for enabling and using Spring Batch with MarkLogic. Included in this configuration is a [MarkLogicSimpleJobRepository](https://github.com/sastafford/marklogic-spring-batch/blob/master/src/main/java/com/marklogic/spring/batch/core/repository/MarkLogicSimpleJobRepository.java) that functions as the persistence mechanism for all of JobExecution metadata into MarkLogic. Spring Batch normally persists this information to a relational database but this project has enabled persisting this data to a MarkLogic database.

To utilize this MarkLogicBatch configuration you will want to include the following Import annotation alongside the EnableBatchProcessing annotation.

`@EnableBatchProcessing`
`@Import(com.marklogic.spring.batch.configuration.MarkLogicBatchConfiguration.class)  `
