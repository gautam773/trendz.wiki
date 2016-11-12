H2 database over others
The main advantage of a h2 database over other is that it is possible for multiple users to share the same database at the same time. In many cases H2 is faster than other (open source and not open source) database engines.  was used for the test. For most operations, the performance of H2 is about the same as for HSQLDB. One situation where H2 is slow is large result sets, because they are buffered to disk if more than a certain number of records are returned. The advantage of buffering is: there is no limit on the result set size.
Pros:
1. For most operations, the performance of H2 is about the same or better than HSQLDB, Derby
2. Apart from B+/B- tree indexes, H2 supports Hash, Full Text index
3. It can be embedded in Java applications or run in the client-server mode
4. The disk footprint (size of the jar file) is about 1 MB
5. The main programming APIs are SQL and JDBC, however the database also supports using the PostgreSQL ODBC driver by acting like a PostgreSQL server
6. It is possible to create both in-memory tables, as well as disk-based tables
7. Table level locking and multiversion concurrency control are implemented
8. SSL / TLS connections are supported in the client-server mode, as well as when using the console application.
9. Two full text search implementations are included, a native implementation and one using Lucene
10. A simple form of high availability is implemented: when used in the client-server mode
11. The database supports protection against SQL injection by enforcing the use of parameterized statements. In H2, this feature is called 'disabling literals‘
12. An embedded web server with a browser based console application are included, as well as command line tools to start and stop a server, backup and restore databases, and a command line shell tool.

Cons:
1.Situation where H2 is slower than HSQLDB is large result sets, because they are buffered to disk if more than a certain number of records are returned. The advantage of buffering is: there is no limit on the result set size
2. H2 doesn't support Merge Joins as supported by HSQL and Derby
3. Doesn't support "Cursor" type as supported by Derby
4. No implicit support for JPA, so we may need to use Hibernate on top of H



why Spring
The Spring Framework is a Java platform that provides comprehensive infrastructure support for developing Java applications.
 
Advantages:
1.	Reusing the componenets
2.	Modifying one layer will not affect the other.(loosely coupled)


