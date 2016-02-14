There are two use cases that I think we could use better support for:

1. Pre-sales/POC efforts where we need to quickly get data from a SQL database into MarkLogic.
1. Data migrations on consulting efforts, where we must copy large amounts of data from a SQL database into MarkLogic before a new system can go live.

Characteristics of these use cases:

**POCs**

1. The main goal is to show what we can do with the customer's data in MarkLogic.
1. We also want to show how easily we can ETL data from a SQL database into MarkLogic.
1. The target is to be able to get something done in hours - i.e. in less than one day after getting access to a customer's relational database, we should be able to copy large amounts of that data into MarkLogic in a sensible XML format that can be used to power a demo. Ideally, this can even be done in minutes (less than an hour).
1. We don't want to rely on a particular commercial graphical ETL tool that the customer may have no interest in.
1. We also don't want to require writing a lot of code - e.g. we don't want to be defining Java objects to bind rows to, as that requires a full development environment with an IDE and a lot of effort in crafting those Java objects. Even writing JDBC code should be outside the bounds of this use case. 
1. We're not as concerned about fitting the XML into a particular shape - we'll most likely be using something like the slush tool to generate a webapp on top of this data so we can create a demo. But we do want to be able to at least join rows from tables together into a single document. 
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

### POC Example

Here's an example that I have working in Java code, but I'm going to write it up the way I'd like to see it work via a Gradle plugin, which achieves the "no coding" goal (writing a Gradle file is just configuration, right?). 

This is based on the Sakila dataset from MySQL - https://dev.mysql.com/doc/sakila/en/sakila-structure.html . 

Here's what it's using under the hood:

1. Spring Batch for managing the job.
1. Spring Batch + Spring JDBC for reading rows from a database and mapping them to a generic data structure (Map<String, Object>, which means no POJO is required).
1. The MarkLogic Java Client API for stuffing documents into MarkLogic (the DocumentWriteSet feature meshes very nicely with Spring Batch's concept of "chunking").
1. Some custom Java code that knows how to nest maps when a "/" is detected in a column label; that knows how to merge Map<String,Object> structures together when multiple rows exist for the same object ID; and that has a sensible way of serializing a Map<String,Object> structure to XML (using the Java STaX library). Very little of this code depends on Spring Batch - it's all dependent on the Map<String,Object> generic data structure though. 

Gradle file (note that the SQL/ML connection details could be packaged up into fewer properties if so desired):

    plugins { id "com.marklogic:data-migrator" version "0.1" }
    
    task migrateFilms(type: com.marklogic.datamigration.MigrateTask) {
      sqlConnection = "jdbc:mysql://localhost:3306/sakila"
      sqlDriver = "com.mysql.jdbc.Driver"
      sqlUsername = "root"
      sqlPassword = "admin"
      mlHost = "localhost"
      mlPort = 8000
      mlUsername = "admin"
      mlPassword = "admin"
      // The interesting stuff is next - note how a forward slash in a column label is used to create nested XML
      sqlQuery = 'SELECT film.*, film_text.description as filmText, category.name as category, 
        actor.actor_id as "actor/id", actor.first_name as "actor/firstName", actor.last_name as "actor/lastName" 
        FROM film 
        LEFT JOIN film_category on film.film_id = film_category.film_id 
        LEFT JOIN category on film_category.category_id = category.category_id 
        LEFT JOIN film_actor on film.film_id = film_actor.film_id 
        LEFT JOIN actor on film_actor.actor_id = actor.actor_id 
        LEFT JOIN film_text on film.film_id = film_text.film_id
      '
      rootElementName = "film"
      mlCollections = ["film", "some-other-workspace"]
      mlPermissions = "my-reader,read,my-updater,update"
    }

Then the user would run "gradle migrateFilms", which will create 1000 film documents (there are 1000 films in the Sakila dataset) in about 7.2 seconds (based on my laptop testing), where each document looks like this:

    <film>
      <film_id>591</film_id>
      <title>MONSOON CAUSE</title>
      <description>A Astounding Tale of a Crocodile And a Car who must Outrace a Squirrel in A U-Boat</description>
      <release_year>2006-01-01</release_year>
      <language_id>1</language_id>
      <rental_duration>6</rental_duration>
      <rental_rate>4.99</rental_rate>
      <length>182</length>
      <replacement_cost>20.99</replacement_cost>
      <rating>PG</rating>
      <special_features>Commentaries,Behind the Scenes</special_features>
      <last_update>2006-02-15 05:03:42.0</last_update>
      <filmText>A Astounding Tale of a Crocodile And a Car who must Outrace a Squirrel in A U-Boat</filmText>
      <category>Games</category>
      <actor>
        <id>44</id>
        <firstName>NICK</firstName>
        <lastName>STALLONE</lastName>
      </actor>
      <actor>
        <id>50</id>
        <firstName>NATALIE</firstName>
        <lastName>HOPKINS</lastName>
      </actor>
      <actor>
        <id>85</id>
        <firstName>MINNIE</firstName>
        <lastName>ZELLWEGER</lastName>
      </actor>
      <actor>
        <id>146</id>
        <firstName>ALBERT</firstName>
        <lastName>JOHANSSON</lastName>
      </actor>
      <actor>
        <id>175</id>
        <firstName>WILLIAM</firstName>
        <lastName>HACKMAN</lastName>
      </actor>
    </film>

