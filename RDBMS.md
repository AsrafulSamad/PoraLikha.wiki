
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

 
***

### User, Schema, View

### ACID

### Three Tire Architecture

### Two Tire Architecture

### Transaction, Cursor, Trigger, Procedure, Lock/Dead Lock, Checkpoint

### Delete/Truncate/Drop

### Normalization

### De-Normalization

### RAID

### OLAP/OLTP

### Problems In Production

### Query Optimization

### Indexing

### Partitioning

### Sharding

***
