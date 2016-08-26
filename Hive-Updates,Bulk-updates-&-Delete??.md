Welcome to the Hadoop-Interview-Question wiki!

**1)Hive Updates?**

a) hive update are supported from Hive 0.14 version onwards.
     
update tablename set colname = new value where expression;
     
update employee  set salary=50000 where name=prabhu;

Partition and bucket columns cannot be updated.
Query vectorization is automatically disabled for UPDATE statements. However, updated tables can still be queried using vectorization.
Subqueries are not allowed on the right side of the SET statement.

**2)Hive Delete?**

a) From hive .14 vesrion we have delete option available

delete from tablename where expression

delete from employee where name=prabhu;


**3)Hive direct values insert? (INSERT ... VALUES Statement)**

a) these option is also available from hive .14 version onwards
INSERT INTO TABLE students VALUES ('fred flintstone', 35, 1.28), ('barney rubble', 32, 2.32); 

--->Additionally, every insert/update/delete statement in Hive creates its own delta file. As these delta files start to pile up the query performance against the Hive table degrades. Hive does include a process that compacts these delta files periodically. 

--->Running compactions more frequently can alleviate the delta file problem, but compactions also take cluster resources and have a negative impact on Hadoop performance.

Updates can only be performed on tables that support ACID(Atomicity Consistency Isolation Durability)

Atomicity - This property states that a transaction must be treated as an atomic unit, that is, either all of its operations are executed or none.There must be no state in a database where a transaction is left partially completed. 

Consistency - The database must remain in a consistent state after any transaction. No transaction should have any adverse effect on the data residing in the database.

Durability - The database should be durable enough to hold all its latest updates even if the system fails or restarts.

Isolation - In a database system where more than one transaction are being executed simultaneously and in parallel, the property of isolation states that all the transactions will be carried out and executed as if it is the only transaction in the system. No transaction will affect the existence of any other transaction.


For executing hive update we need to set below commands in hive-site.xml
 hive.support.concurrency – true
 hive.enforce.bucketing – true
 hive.exec.dynamic.partition.mode – nonstrict
 hive.txn.manager –org.apache.hadoop.hive.ql.lockmgr.DbTxnManager
 hive.compactor.initiator.on – true
 hive.compactor.worker.threads – 1


--->How do transactions work internally in Hive 0.14?

Hive stores data in base files that cannot be updated by HDFS. Instead, Hive creates a set of delta files for each transaction that alters a table or partition and stores them in a separate delta directory. Occasionally, Hive compacts, or merges, the base and delta files. Hive performs all compactions in the background without affecting concurrent reads and writes of Hive clients. There are two types of compactions:

Minor : Rewrites a set of delta files to a single delta file for a bucket.

Major : Rewrites one or more delta files and the base file as a new base file for a bucket.

By default, Hive automatically compacts delta and base files at regular intervals. However, Hadoop administrators can configure automatic compactions, as well as perform manual compactions of base and delta files using the following configuration parameters in hive-site.xml.


**----->4)Bulk updates in hive?**

Customer has a number of tables they are exporting from their production DB into Hive staging (external) tables using Sqoop. The exports will only contain newly inserted or updated records which we control through the Sqoop commands. We will then move this data from the staging tables into the Hive managed (ORC format) tables.
Customer table base table...
Because the update command doesn't support subqueries, we are instead using the delete command which does support subqueries to identify records from the staging set that are updates and delete these from the main table. We then apply an "insert into" to bring in the new records and also "apply" the updates.

    delete from basetable where customer in (select customer from stagingtable);     
    insert into table customer select * from stagingtable;     
    alter table basetable compact 'MAJOR';

-----------------------------------------------------------------------------------------------------------------------------------------------------

Serde - "Serializer and Deserializer."
1)One principle of Hive is that Hive does not own the HDFS file format.

Hive uses SerDe (and FileFormat) to read and write table rows.
HDFS files --> InputFileFormat --> <key, value> --> Deserializer --> Row object
Row object --> Serializer --> <key, value> --> OutputFileFormat --> HDFS files




