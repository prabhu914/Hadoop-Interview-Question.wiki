http:  blog.cloudera.com blog 2014 02 migrating from hive cli to beeline a primer

http://toodey.com/2015/07/25/what-is-beeline-in-latest-hiveserver2-difference-between-hiveserver1-and-hiveserver2/

**Hive CLI.**

Limitation – Support for single user at a time

No Authentication support provided

Hive Cl is simple to use and widely used interface, still in production use

**HiveServer1**

Hive server is a server client model service

Allow users to connect using Hive CLI interface and using thrift client.

Support for remote client connection but **only one client can connect at a time.**

No session management support.

Because of thrift no concurrecy control due to thrift API.


**HiveServer2**

Hive server 2 is also a client and server model.

It allows to connect many different clients like thrift

HiveServer2 gives **multi client support** where many clients can connect at the same time

**Authentication is much better using kerberose.**

Suppport for JDBC and ODBC driver connection.

Beeline cli is used for connecting to HiveServer2

**Beeline CLI**

Beeline is a command line interface for HiveServer2

This is based on SQLLine CLI.

It gives better support for JDBC/ODBC.

This is not compatible with old HiveServer1

To configure beeline over HiveServer2 you need some extra configuration.


**Indexing**

 whenever we perform a query on a table that has an index, there is no need for the query to scan all the rows in the table. Further, it checks the index first and then goes to the particular column and performs the operation.

So if we maintain indexes, it will be easier for Hive query to look into the indexes first and then perform the needed operations within less amount of time.

Indexes are maintained in a separate table in Hive so that it won’t affect the data inside the table, which contains the data. Another major advantage for indexing in Hive is that indexes can also be partitioned depending on the size of the data we have.

When to use Indexing?

Indexing can be use under the following circumstances:

If the dataset is very large.
If the query execution is more amount of time than you expected.
If a speedy query execution is required.
When building a data model.


