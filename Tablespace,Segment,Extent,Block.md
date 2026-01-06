# Tablespace

A tablespace is a logical storage unit in an Oracle database that is used to logically organize and store database objects.
Physically, the data is stored in datafiles, but logically it is managed through tablespaces.

* Tablespace = Logical storage
* Datafile = Physical storage
A tablespace is a logical storage unit in Oracle used to organize and manage database objects.
It provides efficient storage management, performance optimization, user control, and backup and recovery flexibility.

## Functions of Tablespace

The main functions of a tablespace are:

1. Logical Organization of Data
* Tablespace helps in organizing database objects such as tables, indexes, and materialized views into logical groups.

2. Storage Management
* DBAs can easily manage storage by adding, resizing, or removing datafiles at the tablespace level.

3. User Space Management
Users can be assigned default and temporary tablespaces, and quotas can be enforced to control space usage.

4. Performance Optimization
Frequently accessed objects can be placed in separate tablespaces on different disks to improve I/O performance.

5. Backup and Recovery Support
Tablespaces allow partial backup and recovery instead of the entire database.

## Importance of Tablespace

Tablespace is important because:
* It makes database management easier and scalable
* It provides better control over disk usage
* It helps in improving performance
* It allows isolated recovery of specific database objects
* It prevents a single object from consuming the entire database storage

Without tablespaces, managing large databases would be extremely difficult.

## Information Stored in a Tablespace

A tablespace stores the actual data of database objects, including:
* Table data (rows)
* Index data
* Undo data (for rollback and read consistency)
* Temporary data (sorting, joins)
* Segments, extents, and blocks

## Tablespace names,status,size management & datafile location of all tablespaces

* Tablespaces name 
<pte>SELECT tablespace_name FROM dba_tablespaces;</pre>
<img width="557" height="345" alt="image" src="https://github.com/user-attachments/assets/86686b2b-c056-4444-9975-1e6890d81200" />

* Tablespaces names with datafiles
<pre>select tablespace_name, file_name from dba_data_files;</pre>
<img width="450" height="213" alt="image" src="https://github.com/user-attachments/assets/1cfb47f6-0e64-430a-bdea-4670ea353fc0" />

* Tablespace Status
<pre>select tablespace_name, status from dba_tablespaces;</pre>
<img width="533" height="201" alt="image" src="https://github.com/user-attachments/assets/786022e9-5d67-4650-8f7a-732215363adc" />

* Tablespace TOTAL size,USED size and FREE size
<pre>
SELECT df.tablespace_name,
       ROUND(SUM(df.bytes)/1024/1024) AS total_mb,
       ROUND((SUM(df.bytes) - NVL(fs.free_bytes,0))/1024/1024) AS used_mb,
       ROUND(NVL(fs.free_bytes,0)/1024/1024) AS free_mb
FROM dba_data_files df
LEFT JOIN (
    SELECT tablespace_name,
           SUM(bytes) AS free_bytes
    FROM dba_free_space
    GROUP BY tablespace_name
) fs
ON df.tablespace_name = fs.tablespace_name
GROUP BY df.tablespace_name, fs.free_bytes
ORDER BY df.tablespace_name;
</pre>
<img width="861" height="391" alt="image" src="https://github.com/user-attachments/assets/749e68a3-4009-43ca-addc-3349242a8854" />

* Datafiles Size + Autoextend + Max Size 
<pre>
SELECT file_id,
       file_name,
       ROUND(bytes/1024/1024)     AS current_mb,
       ROUND(maxbytes/1024/1024)  AS max_mb,
       autoextensible
FROM dba_data_files
ORDER BY file_id;
</pre>
<img width="605" height="443" alt="image" src="https://github.com/user-attachments/assets/fbb8f7b2-bafd-4cc6-bf5d-d97cbe9dd821" />

## How to create new tablespace with datafile
<pre>create tablespace cross datafile '/u01/app/oracle/oradata/PROD/cross01.dbf' size 50M;</pre>
<img width="862" height="463" alt="image" src="https://github.com/user-attachments/assets/362b29e5-f098-4745-ae48-da4dbdf2047d" />

## Create New Tablespace with Datafile (AUTOEXTEND ON)
<pre>create tablespace paras datafile '/u01/app/oracle/oradata/PROD/paras01.dbf' size 100M AUTOEXTEND ON MAXSIZE 500M;</pre>
<img width="1078" height="519" alt="image" src="https://github.com/user-attachments/assets/6b7d0bda-773e-4fab-b04c-5ccd12a3d059" />

## How to Add datafile Datafile (AUTOEXTEND ON)
<pre>ALTER TABLESPACE paras ADD DATAFILE '/u01/app/oracle/oradata/PROD/paras03.dbf' SIZE 200M AUTOEXTEND ON MAXSIZE 1G;</pre>
<img width="1082" height="568" alt="image" src="https://github.com/user-attachments/assets/2885509b-48ce-4094-8d2e-9e1f50e0c0e4" />

## Drop Tablespace with Datafiles
* If Tablespace is Empty
<pre>DROP TABLESPACE ts_name;</pre>

* If Tablespace Contains Objects (Mandatory)
<pre>DROP TABLESPACE ts_name INCLUDING CONTENTS AND DATAFILES;</pre>
<img width="866" height="462" alt="image" src="https://github.com/user-attachments/assets/87b31f78-a866-43df-94b3-b1cc4aaa595d" />


#  Types of Tablespaces

1. SYSTEM Tablespace
2. SYSAUX Tablespace
3. UNDO Tablespace
4. TEMP (Temporary) Tablespace
5. USERS Tablespace

# SYSTEM Tablespace

* SYSTEM tablespace is the most critical and mandatory tablespace in an Oracle database.
It is created automatically when the database is created and it stores the Oracle data dictionary, which contains metadata about the database.
Without SYSTEM tablespace, the database cannot function.

## Functions of SYSTEM Tablespace

1. Store Data Dictionary
* Metadata about database objects
* Information about users, tables, indexes, roles, and privileges

2. Support Core Database Operations
* SQL parsing and execution
* Object validation
* User authentication and authorization

3. Maintain Database Internal Structures
* Oracle kernel related internal tables
* System-level objects

## Importance of SYSTEM Tablespace

The SYSTEM tablespace is extremely important because:
* The database cannot start or open if SYSTEM is unavailable
* Oracle cannot locate objects without the data dictionary
* User login, query execution, and privilege checking depend on it
* It acts as the brain of the database

Failure of SYSTEM tablespace means the database will be down.

## What Information is Stored in SYSTEM Tablespace?

SYSTEM tablespace stores metadata, not application data.
It contains:
* Data dictionary base tables
* Internal Oracle objects
* User and role definitions
* Object definitions (tables, indexes, views)
* Privilege and security information
* Base objects for dynamic performance views (V$ views)
It does not store:
* Application user data
* Undo data
* Temporary data

## Internal Structure
<pre>
SYSTEM TABLESPACE
   ↓
Data Dictionary
   ↓
Base Tables
   ↓
Metadata of:
   - Users
   - Objects
   - Privileges
   - Constraints
</pre>

## SYSTEM Tablespace Online/offline
* The SYSTEM tablespace cannot be taken offline.
The SYSTEM tablespace is the most critical tablespace in an Oracle database.
It contains:
* The data dictionary
* Core system metadata
* Internal objects required for the database to function
Because of this, Oracle must keep the SYSTEM tablespace online at all times.
<img width="737" height="151" alt="image" src="https://github.com/user-attachments/assets/9d3659e2-6305-4bfc-b52f-2ef38d20b398" />

## Case 1: SYSTEM datafile removed while DB is RUNNING

If someone deletes SYSTEM datafile at OS level:
* Database may appear running for a short time
* Soon errors start appearing:
<pre>
ORA-01157: cannot identify/lock data file
ORA-01110: data file X
ORA-00600: internal error code
</pre>
* Any SQL accessing dictionary views will fail
* Database will hang or crash
* Instance may abort
* Database becomes unusable

## Case 2: SYSTEM tablespace missing during STARTUP

* Database will NOT mount/open
Error:
<pre>
ORA-01157: cannot identify/lock data file
ORA-01110: data file for SYSTEM tablespace
</pre>
* Startup fails immediately
* Database cannot start

## How to recover if SYSTEM is removed

Only valid solution: Restore from backup
You must restore SYSTEM datafiles:
<pre>
STARTUP MOUNT;
RESTORE DATAFILE <system_file#>;
RECOVER DATAFILE <system_file#>;
ALTER DATABASE OPEN;
</pre>
* If no backup exists:
* Database is lost
* Only option: Recreate database


# SYSAUX Tablespace 

* SYSAUX tablespace is an auxiliary tablespace that supports the SYSTEM tablespace.
It is automatically created during database creation and stores metadata for many Oracle components, helping to reduce the load on SYSTEM tablespace.

* When the database is running, its CPU usage, SQL execution time, waits, memory usage, session information, etc., are automatically recorded every 1 hour. This record is called a snapshot, and these snapshots are stored in the SYSAUX tablespace.

## Functions of SYSAUX Tablespace

1. Reduces Load on SYSTEM Tablespace
* Stores auxiliary metadata that would otherwise reside in SYSTEM.

2. Stores Metadata for Oracle Components
* AWR (Automatic Workload Repository)
* OEM (Oracle Enterprise Manager) repository data
* Streams, XDB, and other internal components

3. Supports Internal Database Operations
* Helps system-level operations run efficiently without overloading SYSTEM

4. Enables Backup and Recovery of Specific Components
* Allows partial backup of components stored in SYSAUX instead of SYSTEM

## Importance of SYSAUX Tablespace

* Reduces performance load on SYSTEM tablespace
* Helps in component-wise backup and recovery
* Keeps SYSTEM tablespace clean and small, improving database maintainability
* Stores non-core metadata, freeing SYSTEM for critical data dictionary operations

> SYSAUX is critical for database health and Oracle internal component management.

## Information is Stored in SYSAUX Tablespace

SYSAUX stores metadata for auxiliary Oracle components, not core user data.

Includes:
* Automatic Workload Repository (AWR)
* Oracle Enterprise Manager (OEM) repository
* Streams metadata
* XDB repository data
* Other internal component metadata

Does Not Store:

* User tables and indexes
* Undo or temporary data
* Core data dictionary (stored in SYSTEM)

## Internal Structure

<pre>
SYSAUX TABLESPACE
   ↓
Stores metadata for Oracle components:
   - AWR
   - OEM
   - Streams
   - XDB
   - Other internal components
</pre>

## SYSAUX Tablespace Online/offline
<img width="667" height="424" alt="image" src="https://github.com/user-attachments/assets/803e07a7-5969-4d57-b775-c3bf9832e31a" />


## What happens if SYSAUX is down

Database itself does not crash immediately, because SYSTEM tablespace still exists

But many internal features fail:
* AWR snapshots stop, so performance monitoring stops
* Enterprise Manager views may become inaccessible
* Some internal components or options dependent on SYSAUX may fail or throw errors

You may see errors like:
<pre>
ORA-01652: unable to extend temp segment by ... in tablespace SYSAUX
ORA-01536: space quota exceeded for tablespace 'SYSAUX'
</pre>

## How to recover SYSAUX

1. Add a datafile if SYSAUX is full:
<pre>
ALTER DATABASE SYSAUX ADD DATAFILE '/u01/app/oracle/oradata/PROD/sysaux02.dbf' SIZE 500M AUTOEXTEND ON;
</pre>

2. Resize existing datafile if space issue:
<pre>
ALTER DATABASE DATAFILE '/u01/app/oracle/oradata/PROD/sysaux01.dbf' RESIZE 1G;
</pre>

3. Backup & restore if datafile is lost or corrupted (requires RMAN restore).


# UNDO Tablespace 

* UNDO tablespace is a mandatory tablespace used to store undo data, which represents the before-image of modified data.
It supports transaction management, read consistency, and recovery in an Oracle database.

* In simple words, UNDO stores old data required to roll back or maintain consistency.

## Functions of UNDO Tablespace

1. Transaction Rollback
* If a transaction is rolled back or fails, Oracle uses undo data to restore the original values.

2. Read Consistency
* Ensures that queries see a consistent snapshot of data, even when other transactions are modifying it.

3. Transaction Recovery

* In case of instance failure, Oracle uses undo data to recover uncommitted transactions.

4. Flashback Operations
* Supports Flashback Query, Flashback Table, and other flashback features.

## Importance of UNDO Tablespace

UNDO tablespace is critical because:
* Without UNDO, rollback is not possible
* Read consistency cannot be guaranteed
* Database recovery after crash becomes impossible
* Long-running queries may fail with ORA-01555 (snapshot too old)
* It is essential for transaction integrity

> UNDO ensures data correctness and consistency in multi-user environments.


## What Information is Stored in UNDO Tablespace

UNDO tablespace stores undo records, not permanent user data.

Stores:
* Before-image of changed rows
* Undo segments
* Transaction information
* Data needed for rollback and flashback

Does NOT store:
* Permanent table data
* Index data
* Temporary sorting data

## UNDO Tablespace Online/offline
<img width="557" height="157" alt="image" src="https://github.com/user-attachments/assets/cba299e7-2532-4cf4-a153-0e96c18d87f0" />


## Case 1: UNDO datafile removed while DB is RUNNING

If someone deletes the UNDO datafile at OS level:
* Database will not crash immediately
* But very soon you will see errors like:
<pre>
ORA-30036: unable to extend segment by ... in undo tablespace
ORA-01578: ORACLE data block corrupted
ORA-01157: cannot identify/lock data file
</pre>
* New transactions cannot start
* Active transactions cannot rollback
* Read consistency fails
* Eventually the database may hang or abort

## Case 2: UNDO tablespace missing when DB is RESTARTED

On startup, Oracle checks for UNDO:
* Database will NOT open
You will get:
<pre>
ORA-30012: undo tablespace 'UNDOTBS1' does not exist or is of wrong type
</pre>
* Instance startup fails

## How to recover if UNDO is removed accidentally

* Option 1: Restore from backup 
<pre>
RESTORE DATAFILE <undo_file#>;
RECOVER DATAFILE <undo_file#>;
</pre>

* Option 2: Create new UNDO (Emergency recovery)
If backup is not available:
<pre>
STARTUP MOUNT;
CREATE UNDO TABLESPACE undotbs_new DATAFILE 'undotbs_new.dbf' SIZE 2G;
ALTER SYSTEM SET undo_tablespace=undotbs_new;
ALTER DATABASE OPEN;
</pre>
* Old uncommitted transactions are lost

# TEMP Tablespace 

* TEMP tablespace is a temporary tablespace used by Oracle to store temporary data generated during SQL execution.
It is mainly used for operations that cannot be completed in memory (PGA) and require disk space.

* TEMP tablespace stores temporary work data, not permanent user data.

## Functions of TEMP Tablespace

The main functions of TEMP tablespace are:

1. Sorting Operations
* Used during ORDER BY, GROUP BY, and DISTINCT

2. Join Operations
* Used for hash joins and merge joins when memory is insufficient

3. Index Creation
* Used during index build and rebuild operations

4. Temporary Segments for Sessions
* Allocates space for each session’s temporary work

## Importance of TEMP Tablespace

TEMP tablespace is important because:
* Prevents heavy operations from consuming memory
* Ensures large queries complete successfully
* Improves performance by offloading work to disk
* Prevents errors like ORA-01652 (unable to extend temp segment)
* Essential for smooth multi-user workload handling

## Information is Stored in TEMP Tablespace

TEMP tablespace stores temporary data only.

Stores:
* Sort segments
* Hash join work areas
* Temporary result sets
* Intermediate query data

Does NOT store:
* Permanent tables or indexes
* Undo data
* Redo information

> Data in TEMP tablespace is automatically released after the operation or session ends.


## Internal Structure
<pre>
TEMP TABLESPACE
   ↓
Tempfiles
   ↓
Temporary Segments
   ↓
Sort / Join / Work Data
</pre>

## TEMP Tablespace Online/offline
<img width="596" height="158" alt="image" src="https://github.com/user-attachments/assets/c998b354-d16e-4dcb-84cf-0bd3867aa816" />

## Case 1: TEMP tablespace removed while DB is RUNNING

If the tempfile is deleted at OS level:
* Database continues running
* Sessions that need TEMP will fail with errors like:
<pre>
ORA-01157: cannot identify/lock data file
ORA-25153: Temporary Tablespace is Empty
ORA-1652: unable to extend temp segment
</pre>
* Queries involving sort or join operations fail
* Simple SELECT statements may still work
* Performance & functionality impacted, not DB crash

## Case 2: TEMP tablespace missing during STARTUP

* Database starts normally
* TEMP is not mandatory for startup
* But queries needing TEMP will fail

## How to recover if TEMP is removed

* Create a new TEMP tablespace
<pre>
CREATE TEMPORARY TABLESPACE temp TEMPFILE '/u01/app/oracle/oradata/PROD/temp01.dbf' SIZE 1G AUTOEXTEND ON;
</pre>
* we can't take backup of temp tablespace 


# USER Tablespace 

* USER tablespace (commonly called USERS tablespace) is a permanent tablespace used to store database objects created by users.
It is generally assigned as the default tablespace for normal database users.

* In simple terms, user data lives in the USER/USERS tablespace.

## Functions of USER Tablespace

The main functions of the USER tablespace are:

1. Stores User-Created Objects
* Tables
* Indexes
* Views
* Sequences
* Materialized views

2. Default Storage Location for Users
* When a user creates an object without specifying a tablespace, it is stored in the USERS tablespace.

3. Supports Application Data
* Application-related schemas usually store their data in user or application tablespaces.

4. Space Management
* DBAs can manage user storage by controlling quotas and datafile growth.

## Importance of USER Tablespace

USER tablespace is important because:
* Keeps application data separate from system data
* Improves database organization and manageability
* Allows quota control on users
* Makes backup and recovery easier for user data
* Prevents user objects from consuming SYSTEM or SYSAUX space

> Never store user objects in SYSTEM tablespace.

## Information Stored in USER Tablespace

USER tablespace stores actual user data, not metadata.

Stores:
* Table rows (application data)
* Index data
* Segments, extents, and data blocks
* Application-related objects

Does NOT Store:
* Data dictionary information
* Undo data
* Temporary data

## USERS Tablespace Online/offline

<img width="678" height="446" alt="image" src="https://github.com/user-attachments/assets/12424c2c-c528-4a7a-b14a-2dfd1f9905bc" />

* Can multiple users use the same USER tablespace?
Yes.
* Can USER tablespace be taken offline?
Yes

# Segment

* Segment is a logical Storage structure allocated for an object
* Segment is a collection of extents.
* Whenever a database object (like a table or index) is created, Oracle automatically creates a segment for that object inside a tablespace.

## Functions of a Segment

The main functions of a segment are:

1. Stores Object Data
* Holds the actual data of tables, indexes, and other objects.

2. Manages Space for Objects
* Grows or shrinks as data is inserted or deleted.

3. Connects Objects to Tablespaces
* A segment links a database object to the physical storage via tablespace and datafiles.

4. Supports Database Operations
* Used during DML operations like INSERT, UPDATE, DELETE.

## Importance of Segment

Segments are important because:
* Without a segment, an object cannot store data
* They allow dynamic space allocation
* Help Oracle manage large objects efficiently
* Enable performance tuning (segment-level monitoring)
* Essential for storage tracking and capacity planning

## Information Stored in a Segment

A segment stores the actual data blocks related to an object.

Stores:
* Table rows (table segment)
* Index entries (index segment)
* Undo records (undo segment)
* Temporary data (temporary segment)
* Metadata about extents belonging to the segment

Does NOT Store:
* Data dictionary metadata (stored in SYSTEM tablespace)

# Extent

* An extent is a logical unit of storage in Oracle that consists of a group of contiguous data blocks.
When a segment needs more space, Oracle allocates space to it in the form of an extent.
* Extent is a group of blocks.


## Functions of an Extent

The main functions of an extent are:

1. Allocates Space to Segments
* Extents are the units through which segments obtain space.

2. Supports Segment Growth
* When existing extents are full, a new extent is allocated to the segment.

3. Improves Space Management
* Allocating space in chunks (extents) is more efficient than allocating block-by-block.


## Importance of Extent

Extents are important because:
* They allow dynamic and efficient space allocation
* Prevent frequent small allocations
* Improve performance by storing blocks contiguously
* Help Oracle manage large objects efficiently
* Enable smooth growth of database objects

## Information Stored in an Extent

An extent stores actual data blocks belonging to a segment.

Stores:
* Data blocks containing:
* Table rows
* Index entries
* Undo records
* Temporary data (for TEMP segments)

Does NOT Store:
* Data dictionary metadata
* Information about other extents

## Internal Structure
<pre>
SEGMENT
   ↓
EXTENT 1  → Block 1, Block 2, Block 3 ...
EXTENT 2  → Block 1, Block 2, Block 3 ...
EXTENT 3  → Block 1, Block 2, Block 3 ...
</pre>

# Data Block

* A data block is the smallest unit of storage in an Oracle database.
It is the basic unit in which Oracle reads from and writes data to the database.

## Functions of a Data Block

The main functions of a data block are:

1. Stores Actual Data
* Table rows
* Index entries
* Undo records

2. Performs Read and Write Operations
* Oracle always reads and writes data in terms of blocks, not rows.

3. Supports DML Operations
* INSERT, UPDATE, DELETE operations happen at block level.

4. Manages Space Inside Itself
* Tracks free space and used space within the block.

## Importance of Data Block

Data blocks are important because:
* They are the foundation of Oracle storage architecture
* All database I/O happens at block level
* Block size directly impacts performance
* Efficient block usage improves storage and query speed
* Block structure enables concurrency and consistency

## Information Stored in a Data Block

A data block stores both data and control information.

Stores:
* Table rows or index entries
* Block header (metadata)
* Row directory
* Free space information
* Transaction (ITL) information

Does NOT Store:
* Entire tables or indexes (they are spread across many blocks)
* Data dictionary metadata


## Data Block Internal Structure

<pre>
|-------------------- Oracle Data Block --------------------|
| Block Header                                              |
| - Block number                                            |
| - Table/Segment info                                      |
| - SCN (System Change Number)                              |
| - Row directory pointer                                   |
|-----------------------------------------------------------|
| Table Directory / Row Directory                           |
| - Pointers to each row in block                           |
|-----------------------------------------------------------|
| Row Data Area                                             |
| - Actual rows stored here                                 |
| - Space used up to (100 - PCTFREE)%                       |
|-----------------------------------------------------------|
| Reserved Free Space for Updates (PCTFREE)                 |
| - Reserved % of block for future updates                  |
|---------------------------------------------------------- |
| Free Space / Available for New Inserts (PCTUSED logic)    |
| - After delete, block eligible for insert if used<PCTUSED |
|---------------------------------------------------------- |
| Block Trailer (Optional in some versions)                 |
| - Checksum / integrity info                               |
|-----------------------------------------------------------|
</pre>

## Row Chaining

Row Chaining happens when a single row is too big to fit into a single data block, so Oracle stores parts of the row in multiple blocks.
* Happens mostly when row size > block size (big VARCHAR2, CLOB, LONG, etc.)
* Can also happen if PCTFREE or free space fragmentation prevents row from fitting in one block
* When space in a PCTUSED block gets full, the next row is inserted into the next block.
* Row chaining occurs when a single row is too large to fit into one block, so Oracle splits it across multiple blocks.

> Example
* Block size = 8 KB
* Row size = 12 KB (too big for single block)
<pre.
Block 1: Row header + 8 KB of row
Block 2: Remaining 4 KB of row
</pre>
## How to Check Row Chaining
<pre>
SELECT table_name, chain_cnt FROM user_tables WHERE chain_cnt > 0;</pre>

## Row migration 

* Row migration occurs when a row is updated and becomes too large for its original block, so Oracle moves it to another block, leaving a pointer behind.
* When space reserved by PCTFREE in a block gets filled, the next row is stored in the next block
* migration happens after update.

## How to Check Row Migration

<pre>SELECT table_name, chain_cnt FROM user_tables WHERE chain_cnt > 0;</pre>








