There are two use cases that I think we could use better support for:

1. Pre-sales/POC efforts where we need to quickly get data from a SQL database into MarkLogic.
1. Data migrations on consulting efforts, where we must copy large amounts of data from a SQL database into MarkLogic before a new system can go live.

Characteristics of these use cases:

**POCs**

1. The main goal is to show what we can do with the customer's data in MarkLogic.
1. We also want to show how easily we can ETL data from a SQL database into MarkLogic.
1. The target is to be able to get something done in hours - i.e. in less than one day after getting access to a customer's relational database, we should be able to copy large amounts of that data into MarkLogic in a sensible XML format that can be used to power a demo. Ideally, this can even be done in minutes (less than an hour).
1. We don't want to rely on a particular commercial graphical ETL tool that the customer may have no interest in.
1. We also don't want to require writing a lot of code - e.g. we don't want to be defining Java objects to bind rows to, as that requires a full development environment with an IDE and a lot of effort in crafting those Java objects.
1. We're not as concerned about fitting the XML into a particular shape - we'll most likely be using something like the slush tool to generate a webapp on top of this data so we can create a demo.
1. While business logic matters a lot for data migrations, we rarely care about it here - the goal is to quickly get data from the SQL database to MarkLogic.
1. While we may not have to copy a lot of data from the SQL database, we at least want the ability to scale easily to copy millions of rows in a reasonable amount of time (no worse than hours).

**Data migrations**

1. The main goal is to move/copy potentially a very large amount of data into MarkLogic for the purpose of taking a new system live.
1. The target schedule is more likely on the order of weeks to months, depending on the size of the customer's database and the amount of analysis and design needed to capture all the requirements for migrating data. 
1. Testing is extremely important - we want a good story for how to write automated tests against the migration software, as data migrations often have hundreds of business rules to design and test for. And experience has shown that regression failures can be particularly frustrating here, as testing and re-testing migrations manually is very tedious and not good for morale.
1. Writing Java objects to bind rows to is certainly in play here, as the schedule affords plenty of time for crafting Java objects, which can also simplify addressing the business logic required for migrating the data.
1. It's expected that the generated documents will be added to a variety of collections and have a variety of permissions based on the content of each document - thus, running mlcp once to load all the data from disk is probably not feasible.
1. It's also expected that a migration can feature millions of documents, and writing these to disk so that mlcp can be used is not always going to be desirable. Ideally, the fastload feature of mlcp can still be used, but without having to write anything to disk and thus without using mlcp. 

### Where Spring Batch comes in

Spring Batch has the following core concepts:

1. Running Spring Batch involves executing a Job.
1. A Job consists of one or more Steps.
1. A Step consists of an ItemReader, an ItemWriter, and an optional ItemProcessor.
1. An Item can be anything - a row from a database, a message from a queue, one or more rows from a flat file. Batch provides lots of nice support for databases and flat files in particular.
1. A Step can also invoke a "tasklet", which is a way to perform a single operation - such as invoking mlcp

Existing MarkLogic tools can easily be used within this framework. The Java client and XCC can easily be used in a Writer, and Batch's support for "chunking" items together - i.e. where a reader/processor handle N records, and then the writer gets that chunk of N records - maps nicely to the client API's support for a DocumentWriteSet. An as mentioned above, a job could have 2 steps, where the 1st step reads from a database and writes to disk, and the 2nd step could then use mlcp to load everything in. 

### Supporting the POC use case

Ideally, Spring Batch can support a program that allows a developer to do the following:

1. Specify a SQL connection string
1. Specify a MarkLogic connection string
1. Specify a SQL query to select data to load into MarkLogic (which can include joins)
1. Run the program, and all the tables will be loaded into ML, with certain join resulting in table rows being combined into a single document

A simple concrete scenario:

1. A MySQL database has tables of users and addresses
1. A SQL query would be "select * from users left join addresses on users.id=addresses.userId order by users.id"
1. Running the program would create N documents in ML - one for each user - with all the columns from the addresses table tossed into one or more <address> elements on each user document

### Supporting the migration use case

Spring Batch provides a very good framework for a long-running batch job with lots of business logic in it. I think we can simplify these efforts by using some of the components that we can add for supporting the POC use case - such as an ItemWriter that uses the Java client - but the support for quickly getting SQL data out will most likely not be of use. I'm more interested in a message to consultants of, "If you need to do a big data migration, you can avoid writing a lot of plumbing by using a combo of Spring Batch and the Java Client API and mlcp". 


### POC implementation challenges

1. Not all JDBC drivers (Oracle, namely) support the getTableName method on a JDBC ResultSet. This makes it difficult for generic code to determine what table each column is from, which assists with determining how to group columns together into a nested element. 
1. Labels can be used in a SQL query, as I think all JDBC drivers support getColumnName and getColumnLabel, but calling out every column with a label is tedious in a SQL query (though I can imagine times when that's exactly what a developer wants to do, as she doesn't want to grab all the columns, and thus must call them all out). 
1. While the above note about labels stands, I think they may be our best approach, as they can give the user a lot of control over the XML. A label can be captured as e.g. "user/address/city", which translates nicely to an XML structure. 
1. A normal usage of Spring Batch - and Spring JDBC in general - is to bind columns to a POJO. But in this scenario, we won't have any POJO's. Spring JDBC's ColumnMapRowMapper is a good choice as it shoves everything into a generic Map<String, Object> instead, but we'll most likely need a richer data structure so that we can at least capture the table name and/or column label.
1. XML marshallers like Jackson and XStream normally work against POJOs as well, but we won't have those here. So we'll need some XML marshaller that can generate sensible XML from what will probably be a Map of Maps of Maps (etc). Tools like Jackson do allow for custom serializers, so we'll probably need one.
1. Or if XML marshallers aren't up to the job, we can use a tool like Velocity or Freemarker to generate the XML we want. They require a little more work, but they allow for any XML to be generated.
1. No matter what XML is generated by the program, a developer needs a way of overriding it, either by transforming the generated XML, or by preventing the default generation from happening and providing a completely custom way of generating XML from our Map of Maps data structure. 