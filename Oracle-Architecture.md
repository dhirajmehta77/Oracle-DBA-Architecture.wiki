
<img width="1076" height="755" alt="image" src="https://github.com/user-attachments/assets/aa0c4f24-cf00-4df7-bd88-4ea2e9d52a0c" />

# Defination

* Oracle Architecture is the framework of an Oracle Database that describes how memory structures, background processes, and physical files work together to process user requests, store data, and ensure data integrity and recovery.

# What is oracle database

* Oracle Database is an RDBMS (Relational Database Management System) developed by Oracle Corporation that stores data in relational format (tables with rows and columns) and manages it using SQL, while ensuring data integrity, consistency, security, and recovery.

# Oracle Architecture components

> it is divided into 2 parts 

1. Oracle Instance

* Oracle Instance is a set/combination of memory structures ( SGA ) + background processes that manage the database.

2. Oracle Database (storage structure/physical area )

# Memory structure / logical area 

* SGA is a memory area (RAM) where the Oracle database stores temporary data and information so that SQL queries can run faster and improve database performance by reducing disk access.

> That means:

* When a user runs a SQL query (SELECT, INSERT, UPDATE, DELETE),
* data is first brought into SGA (memory).
* Oracle processes the data in memory instead of reading from disk again and again.
* This makes the database fast and efficient.

# Main component of system global area ( SGA )

## 1. **Shared pool**

* The Shared Pool is an important component of the SGA in Oracle Database. it is a memory area that stores SQL statements, execution plans, and metadata, so that Oracle can reuse them instead of processing the same SQL again and again.

> The main purpose of the Shared Pool is:
* To improve database performance by reducing repeated parsing of SQL statements.
That means:
* When a SQL query is executed for the first time, Oracle parses and analyzes it.
* Parsing takes time and CPU resources.
* Oracle stores the parsed SQL and related information in the Shared Pool.
* When the same SQL is executed again, Oracle reuses it from memory instead of parsing it again.
* This makes query execution faster and more efficient.

> Shared pool divided into 3 part

### 1. Library cache 

* The Library Cache is a memory area where Oracle stores the parsed (compiled) form of SQL and their execution plans so that Oracle does not need to parse the same SQL again.

That means:

* When a SQL query runs for the first time, Oracle parses it.
* Parsing includes syntax checking, privilege checking, and execution plan generation.
* Oracle stores this parsed information in the Library Cache.
* When the same SQL is executed again, Oracle reuses it from the Library Cache instead of doing a hard parse again.
* This makes query execution faster and reduces CPU usage.

> it store

* SQL Statements ------ Parsed SELECT, INSERT, UPDATE, DELETE statements
* Execution Plans ----- Step-by-step plans used to execute SQL

> Why is Library Cache important

* Improves Performance ----- Avoids repeated parsing of SQL
* Reduces CPU Usage -------- Parsing is CPU-intensive
* Encourages SQL Reuse ----- Multiple users can share the same parsed SQL
* Improves Scalability ----- Database can handle more users efficiently

> Soft Parse vs Hard Parse

* Soft Parse ------ SQL found in Library Cache and reused ( Fast )
* Hard Parse ------ SQL not found, full parsing required ( Slow )

### 2. Data Dictonary
* Data Dictionary is a place where Oracle stores information about the structure of the database, not the actual data.

> It contains details about:

* Table name
* Column name
* Column datatype
* Who created the table
* What privileges a user has

> internally it store in datafile under the system tablespace

### 3. Optimizer

* The Optimizer is the brain of the Oracle Database.Its job is to create multiple execution plan and choose the best execution plan so that the query runs fast with minimum resource usage.

> When a SQL statement is executed, Oracle does not directly fetch data First, the Optimizer analyzes the query and decides:

* Which table to access first
* Whether to use an index or not
* Whether to do a full table scan or index scan
* How to join multiple tables
* All these decisions are made by the Optimizer.

> How Optimizer works (basic flow)

When a user runs a SQL query:

* The SQL statement is parsed
* The Optimizer generates multiple possible execution plans
* Each plan is evaluated
* The plan with the lowest cost is selected
This selected plan is called the best execution plan.

> there are 2 types of optimizer in oracle database 

* Rule-Based Optimizer (RBO) --- Uses fixed rules (old and obsolete)
* Cost-Based Optimizer (CBO) --- Uses statistics to choose best plan



## 2. **Database Buffer cache**

* Database Buffer Cache is a part of Oracle memory (SGA) that temporarily stores data blocks from disk. It helps the database work faster by reading and writing data from memory instead of disk.”

> Inside the Buffer Cache, data blocks are stored, such as:

* Table blocks ---- Rows (records) of a table
* Index blocks ---- Data related to index structure
* Undo blocks ----- Rollback data
* Data dictionary blocks -- Metadata related to system tables

Each block contains actual data that is stored in the datafile, but the difference is that it is now in memory, so access is much faster

* Cache Hit ---------- data is read from memory – fast access
* Cache Miss --------- data is read from the datafile on disk and then loaded into the Buffer Cache

> Different states of blocks in db buffer cache

* Free blocks --------- Available for reuse
* Pinned blocks ------- Currently in use
* Dirty blocks -------- Modified, not written to disk
* Clean blocks -------- Same as disk
* Current blocks ------ Latest version
* Consistent Read blocks ----------- Old version for read consistency

## 3. **Large pool**

* The Large Pool is an optional memory area within the SGA (System Global Area).It is used for special memory operations, like large memory allocations where using the Shared Pool would be inefficient.

> The Large Pool is mainly used for:

* Shared Server Session Memory

In Shared Server Mode (MTS), each user session requires private memory.
This memory is allocated from the Large Pool instead of the Shared Pool to reduce contention.

* Parallel Execution Message Buffers

During Parallel Queries / Parallel DML, data is transferred between parallel processes.
These buffers are stored in the Large Pool.

* RMAN Backup and Restore Buffers

During RMAN backup or restore, the memory buffers used are allocated from the Large Pool, improving performance.


## 4. **Java pool**

* The Java Pool is a memory area in the SGA used by Java-based components when running Oracle JVM (Java Virtual Machine) inside the database.
This is used when you execute Java stored procedures, functions, or triggers in Oracle.

## 5. **Streem pool**

* The Stream Pool is also an optional memory area within the SGA.It provides memory for Oracle Streams, Advanced Queuing, and GoldenGate Integrated Capture processes.
* whenever data is replicated or transferred from one database to another, memory for these operations comes from the Stream Pool.

## 6. **Redo log buffer cache**

* The role of Redo Log Buffer is to temporarily store all DML and DDL changes until they are safely written to the redo log files on disk.

> This provides two major benefits:

* Better performance
Writing directly to disk every time is slow.
Writing first to memory is much faster.

* Crash recovery support
If the system crashes, Oracle can use redo log files
to bring the database back to a consistent state.

> Redo entries contains:-

* SCN (System Change Number)
Uniquely identifies the transaction
Maintains transaction order

* Transaction ID
Identifies which transaction made the change 

* Object ID
Specifies which database object was modified(table, index, segment, etc.)

* Datafile Number
Indicates in which datafile the change occurred

* Block Number
Identifies the exact data block that was changed

*Change Vector
Core part of redo entry
Describes what change was made to the block

* Old and New Value Information
Records how data was modified
Used during recovery to reapply changes

* User / Session Information
Identifies which user/session performed the change

* Operation Type
INSERT / UPDATE / DELETE / DDL

# Process global area ( PGA )

* PGA (Program Global Area) is a memory area that is private to a server process.
* It is not shared with other users or processes.
* Each user session (server process) gets its own separate PGA.

* Whenever a clients is connected with sever it initiate a server process that server process need space to do work that is known as work area. collection of work area is PGA.

> Work area consist of several info:-

* Session info
User login information
Session variables
Cursor state (open cursors)

* Bind variables
Execution state of SQL
Runtime information of a query

* Hash Area
Used for hash joins and hash aggregations

* Sort Area
Used for operations like:
ORDER BY
GROUP BY
DISTINCT
JOIN

> What is the role of PGA?

* The main role of PGA is to support query execution.
* Helps in sorting and joining data
* Stores session-level information
* Improves performance by doing operations in memory instead of disk
* If PGA is insufficient, Oracle uses TEMP tablespace.

# User global area ( UGA )

* UGA (User Global Area) is a memory area that stores session-related information for a user.
* It contains all the information needed to maintain a user session in Oracle.
* UGA is created when a user logs in and remains active for the entire duration of the session.
It is released only when the user logs out or the session is terminated.

> Where is UGA located

1. Dedicated Server Mode

UGA is located inside PGA
One user ↔ one server process ↔ one PGA

2. Shared Server Mode
UGA is located inside SGA
Specifically in:
Shared Pool
or Large Pool (if configured)

* This is done so that multiple users can share a limited number of server processes.

# Difference between PGA & UGA 
<pre>PGA (Program Global Area)    | UGA (User Global Area)
----------------------------------|----------------------------------
Process-specific memory           | Session-specific memory
Allocated per server process      | Allocated per user session
Used for SQL execution work       | Used to maintain session state
Stores sort & hash work areas     | Stores session info & cursor state
Always private to a process       | Sharing depends on server mode
Always located in PGA             | Located in PGA (Dedicated Server)
                                  | Located in SGA (Shared Server)
Used during query execution       | Active from login to session end</pre>














