
###  DBMS/RDBMS:
   RDBMS refers to Relational Database Management System.

***

###  DBMS Architecture:
1. Single Tier Architecture: 
   > Local database system. Doesn’t require a network connection to perform.
1. Two Tier Architecture: 
   > Client(User & DB App) -> Network Connection -> Server(Database System)
1. Three Tier Architecture: 
   > Client(User & DB App) -> Network Connection -> Server(Server App --> Database System)

_DBMS - Three Level Architecture:_
1. External or View level 
   > Records can be described as blocks of storage (bytes, gigabytes, terabytes etc.) in memory.
1. Conceptual or Logical level  
   > Records can be described as fields and attributes along with their data types, their relationship among each other can be logically implemented.
1. Internal or Physical level 
   > User just interact with system with the help of GUI.

***

###  RDBMS Concepts:
 * Table
 * Record or Tuple
 * Field or Column name or Attribute or Tuple or vertical entity
 * Domain 
    > Set of permitted values for an attribute.
 * Instance 
    > The data stored in database at a particular moment of time is called instance of database.
 * Schema 
    > Schema (Physical, logical and view schema) is a structural view(design) of a database that shows the relationship between tables.
 * Keys
    1. Primary Key 
       > A primary is a column or set of columns in a table that uniquely identifies tuples (rows) in that table.
    1. Super Key 
       > A super key is a set of one of more columns (attributes) to uniquely identify rows in a table.
    1. Candidate Key 
       > A super key with no redundant attribute is known as candidate key
    1. Alternate Key 
       > Out of all candidate keys, only one gets selected as primary key, remaining keys are known as alternate or secondary keys.
    1. Composite Key 
       > A key that consists of more than one attribute to uniquely identify rows (also known as records & tuples) in a table is called composite key.
    1. Foreign Key 
       > Foreign keys are the columns of a table that points to the primary key of another table. They act as a cross-reference between tables.
     >       **Note:**
     >         Super Key (Super Set)  -> Candidate Key (Sub Set) -> Primary Key (One is Chosen from Candidate Key) 
     >         Super Key Set - Candidate Key Set => Alternate Key
  * SQL
     > Structured Query Language (DDL, DML, DCL, TCL)
  * DDL
     > Data Definition Language (CREATE, ALTER, DROP, TRUNCATE, RENAME, DROP, Comment)
  * DML
     > Data Manipulation Language (SELECT, INSERT, UPDATE, DELETE)
  * DCL
     > Data Control language (GRANT, REVOKE)
  * TCL
     > Transaction Control Language (COMMIT, ROLLBACK)

  * ER Diagram:
     1. Entity 
     1. Attribute
        1. Key attribute
        1. Composite attribute
        1. Multivalued attribute
        1. Derived attribute
     1. Relationship
        1. One to One
        1. One to Many
        1. Many to One
        1. Many to Many

   * Constraints:
      1.  NOT NULL
      1.  UNIQUE
      1.  DEFAULT
      1.  CHECK
      1.  Key Constraints – PRIMARY KEY, FOREIGN KEY
      1.  Domain constraints
      1.  Mapping constraints
   
   * Cardinality:
      1. In Context of Data Models 
         >  Relationship(One to One, One to Many, Many to One, Many to Many)
      1. In Context of Query Optimization
         > In terms of query, the cardinality refers to the uniqueness of a column in a table. The column with all unique values would be having the high cardinality and the column with all duplicate values would be having the low cardinality. These cardinality scores helps in query optimization.
   
   * Normalization: To eliminate Update, Insert and Delete anomaly Normalization has come into play.  
      1. First normal form (1NF): 
         > As per the rule of first normal form, an attribute (column) of a table cannot hold multiple values. It should hold only atomic values.
      1. Second normal form (2NF):
         >  1. Table is in 1NF (First normal form)
         >  1. No non-prime attribute is dependent on the proper subset of any candidate key of table. An attribute that is not part of any candidate key is known as non-prime attribute. To make the table complies with 2NF we can break it in two tables.
      1. Third Normal form (3NF):
         >  1. Table must be in 2NF
         >  1. Transitive functional dependency of non-prime attribute on any super key should be removed.  A -> B && B -> C
      1. Boyce Codd normal form (BCNF): 
         > A table complies with BCNF if it is in 3NF and for every functional dependency X->Y, X should be the super key of the table.

   * ACID:
      1. Atomicity
         > Transaction must be complete not partial.  
      1. Consistency 
         > While modifying one row by one transaction another transaction can not modify it.
      1. Isolation   
         > For every pair of transactions, one transaction should start execution only when the other finished execution.
      1. Durability  
         > Once a transaction completes successfully, the changes it has made into the database should be permanent even if there is a system failure.

***

### Indexing
When index is created on a column of a table, it actually creates a lookup table with column and a pointer to the memory address where a row with this column is actually stored.

> Ref: https://www.geeksforgeeks.org/indexing-in-databases-set-1/

1. B-Tree Index:
    1. Balanced Tree
    1. Nodes store value and RowId
    1. Logarithmic Scalability

1. Execution Plan:
     > Steps database need to perform to execute a query.
     > Sample: EXPLAIN 
     >           SELECT *
     >     	FROM users where id = 1;
1. Notes:
    1. Using function in where clause does not use index.
    1. Remove function.
    1. Force index  Can be used but not good.
    1. Column order matters.
    1. Inequality Operators.

1. Access Types:
    1. CONST/EQ_REF -> Super fast 
    1. REF/RANGE -> index range scan
    1. INDEX -> Full Index Scan
    1. ALL -> Full table Scan

1. Other Terms:
    1. Access Time: It refers to the time needed to find particular data element or set of elements.
    1. Insertion Time: It refers to the time taken to find the appropriate space and insert a new data.
    1. Deletion Time: Time taken to find an item and delete it as well as update the index structure.
    1. Space Overhead: It refers to the additional space required by the index.

1. Index & Hard Disk:
   >  `Track & Sector => Block (512 Bytes In General)`

   >  `Employee Table:`

   > `5 Columns`
   > `100 Rows`
   > `128 Bytes per row.`
   > `Number of blocks = 512/128 = 4 rows per block`
   > `For 100 records = 100/4 = 25 Blocks`

   > `Number of blocks for index = 4 (512/10 = 32, 100/32 =3.2) -> Dense Index`
   > `Multilevel Index -> Sparse Index`

1. Organization mechanisms of Indexing
   1. Sequential File Organization or Ordered Index File
      1. Dense Index
      1. Sparse Index
   1. Hash File organization

1. Methods of indexing
   1. Clustered Indexing
   1. Non-Clustered or Secondary Indexing
   1. Multilevel Indexing

1. Tips
   1. Use index to improve performance of slow query
   1. Use B-Treee index when there is less or no duplicate values  in column (high cardinality).
   1. Use bitmap index when there are lots of duplicate value in column (low cardinality)
   1. Must index foreign key if there can be concurrent DML operation (if not indexed can cause deadlock!!!)
   1. Never use bitmap index in a table where concurrent DML is possible (if index exist can cause deadlock!!!)
   1. Bitmap index main used in data warehouse/reporting DB
   1. Good practices to add index in own tablespace rather global tablespace

### User, Schema, View

### Transaction, Cursor, Trigger, Procedure, Lock/Dead Lock, Checkpoint

### Delete/Truncate/Drop

### De-Normalization

### RAID

### OLAP/OLTP

### Problems In Production

### Query Optimization

### Partitioning

### Sharding

***
