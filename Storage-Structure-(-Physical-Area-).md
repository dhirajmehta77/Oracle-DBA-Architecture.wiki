# Defination 

* The physical area is extremely important because all real database data is stored on disk in this area.
If the physical area does not exist, then no data can exist, and the database will not be able to run at all.

# Why Is the Physical Area Required

1. For Permanent Data Storage
Memory (RAM) is temporary; when the system shuts down, all data in memory is lost.
That is why Oracle uses data files, where data is stored permanently on disk.

* If data files do not exist → user data cannot be stored → the database becomes useless.

2. For Crash and Failure Recovery
Redo Log Files store a record of all database changes.
If the system crashes, Oracle uses redo logs to recover committed transactions.

* If redo log files do not exist → crash recovery is not possible → data loss will occur.

3. To Track Database Structure and SCN

The control file acts as the database map. It stores:
* Locations of data files
* Redo log file information
* Latest SCN (System Change Number)

Without the control file → the database cannot identify its own files → database startup will fail.

# It is divided into 3 parts 

* Redo log file 
* Control file 
* Data file

# Redo log file 

* A Redo Log File is a disk file in Oracle Database
that stores a record of every change made to the database.

Changes include:
INSERT, UPDATE, DELETE, CREATE, DROP, and all other data or structural changes.

* It does not store actual table data
* It stores change records (redo entries) only
* A redo log file records every change made to the database so that those changes can be recovered in case of a failure.


## Where do these changes come from

When a user runs a statement like:

<pre>UPDATE emp SET sal = 20000 WHERE empno = 101;</pre>

Oracle internally does the following:

* The data block is modified in Database Buffer Cache (memory)
* A change record is generated
* This change record is placed in the Redo Log Buffer (memory)

## Who writes into the Redo Log File 

* LGWR (Log Writer background process)

LGWR:

* Reads redo entries from the Redo Log Buffer
* Writes them to the Redo Log File on disk
This write happens before COMMIT completes,
which guarantees that committed data can be recovered.


## Structure of Redo Log Files

* Group 1
* Group 2
* Group 3

At any time, only one group is CURRENT. LGWR writes redo data only to the current group.

* inside the redo log file there will be 128 groups per instance but in production database there are only 2 - 8 log groups.

## Redo Log Group Status 

You can see group status using:
<pre>SELECT group#, status, sequence# FROM v$log;</pre>

1. CURRENT

* LGWR is currently writing redo entries to this group
* Only one group can be CURRENT per thread
* Cannot be dropped
* On log switch, this group changes
* CURRENT redo log is actively used by LGWR for redo generation.

2. ACTIVE

* Log switch has occurred
* Redo data is still needed for instance recovery
* DBWR has not yet flushed all dirty buffers
* Cannot be reused yet
* Will become INACTIVE after checkpoint completes
* ACTIVE redo log contains redo required for crash recovery.

3. INACTIVE

* Redo is no longer required for recovery
* Checkpoint is complete
* Group can be reused
* Safe status
* Can be dropped (if not needed)
* INACTIVE redo log is fully checkpointed and reusable.

4. UNUSED

* Redo log group never used since database creation or addition
* Seen after adding new redo log groups
* First log switch will make it CURRENT
* UNUSED redo log has not yet participated in redo generation.

## What is inside a group

there are members inside the groups if there is 2 members in the groups it means 
* Both members contain identical redo data
* LGWR writes the same redo entries to all members simultaneously
* This is called redo log multiplexing and is used for data safety.
there will be max 5 members per group

## What happens when a redo log group becomes full?

When the current redo log group is full:

* Oracle performs a log switch
* The next group becomes CURRENT
* LGWR starts writing redo data to the new group

## why we do multiplexing 

* multiple members ensure physicall redundancy

## Why redo log files are important

Redo log files ensure:

* Crash recovery
If the database crashes, Oracle reads redo logs and reapplies committed changes.

* Transaction durability (ACID – D)
Once a transaction is committed, it will not be lost.

* Database consistency
Incomplete or uncommitted changes can be identified and rolled back.

* Media recovery (with archived redo logs)
Restored datafiles can be recovered using redo logs.


## There are 2 types of redo log files 

**Online redo log file**
* Online redo log files are the redo logs that are actively used by the database while it is running.

**Archived redo log file**
* Archived redo log files are copies of filled online redo logs created when the database is running in ARCHIVELOG mode.

## Redo log file location 

Check location command in SQL*Plus:
<pre>SELECT GROUP#, STATUS, MEMBER FROM V$LOGFILE;</pre>

path
<pre>/u01/app/oracle/oradata/orcl/redo01.log
/u01/app/oracle/oradata/orcl/redo02.log
/u01/app/oracle/oradata/orcl/redo03.log</pre>


## How to add a new redo log group with members

<pre>ALTER DATABASE ADD LOGFILE GROUP 4
(
  '/u01/app/oracle/oradata/ORCL/redo04a.log',
  '/u02/app/oracle/oradata/ORCL/redo04b.log'
)
SIZE 200M;</pre>

## Add a member to an existing group

<pre>ALTER DATABASE ADD LOGFILE MEMBER
'/u03/app/oracle/oradata/ORCL/redo04c.log'
TO GROUP 4;</pre>


## Force log switch 

<pre>ALTER SYSTEM SWITCH LOGFILE;</pre>

Verify log switch
<pre>SELECT group#, status, sequence# FROM v$log ORDER BY group#;</pre>

## What is an Archive Redo Log File

* An Archive Redo Log File is a copy of an Online Redo Log File.
When an Online Redo Log becomes full and a log switch occurs, the ARCH (Archiver) process copies that redo log file to a specified archive log destination.
This happens only when the database is in ARCHIVELOG mode.

* An archive redo log file is a copy of an online redo log file created after a log switch and stored for database recovery purposes.
* An archive log file is the history of database changes.

## Why Is the Archive Redo Log File Important

1. Database Recovery

If the database crashes:

* Datafiles + Control file + Archive redo logs
The database can be recovered to the last committed transaction.

2. Point-in-Time Recovery

If data is accidentally:
* Deleted
* Modified
* A table is dropped

Archive redo logs allow the database to be recovered to a specific point in time.

3. Mandatory for Online Backups

In ARCHIVELOG mode:

* Backups can be taken while the database is running
* Without archive logs, a complete and consistent backup is not possible

4. Data Loss Prevention

* Archive logs help achieve zero or minimal data loss
* In NOARCHIVELOG mode, recent transactions are lost after a crash

## How to Check Archived Redo Log Location

1. Check Whether the Database Is in ARCHIVELOG Mode

<pre>ARCHIVE LOG LIST;</pre>

This command shows:
* Whether archive logging is enabled
* The default archive log destination

2. Check Archive Log Location Using Parameters
<pre>SHOW PARAMETER LOG_ARCHIVE_DEST;</pre>


3. Check Active Archive Destinations Using V$ARCHIVE_DEST

<pre>SELECT dest_id,
       status,
       destination
FROM   v$archive_dest
WHERE  status = 'VALID';</pre>

4. Check Actual Archived Redo Log Files

<pre>SELECT name FROM   v$archived_log ORDER  BY sequence#;</pre>

## Enable ARCHIVELOG Mode in Oracle Database

* This requires downtime
* Database must be mounted, not open

<pre>
ARCHIVE LOG LIST;
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
ARCHIVE LOG LIST;</pre>


#  Control file 

* A Control File is a small but extremely critical binary file of an Oracle database.
It contains the physical structure, identity, and current status of the database.
Oracle cannot start, mount, or open the database without a control file.
* Control file is the brain + identity card of the database.

## Functions of Control File

The main functions of the control file are:

1. Stores the database name and creation time
2. Maintains the list and locations of datafiles
3. Stores redo log group and member information
4. Records checkpoint information
5. Maintains backup and recovery metadata
6. Helps Oracle during startup, recovery, and consistency checks

## What Information is Stored in the Control File

The control file contains:

1. Database name and DBID
2. Database creation timestamp
3. Names and paths of all datafiles
4. Names and paths of redo log files
5. Redo log group numbers and status
6. Checkpoint SCN information
7. Tablespace information
8. Archived log history
9. RMAN backup metadata

## Importance of Control File

Without a control file:

* Oracle does not know where datafiles are
* Oracle does not know redo log structure
* Database cannot be opened

## Why Control File Multiplexing is Required

Multiplexing means:

* Keeping multiple copies of control file
* Each copy on a separate physical disk

Oracle writes the same information simultaneously to all copies.

## Control File Locations

<pre>SHOW PARAMETER control_files;</pre>


## Control file contents - text diagram
<pre>
+--------------------------------------------------+
|                  CONTROL FILE                    |
+--------------------------------------------------+
|                                                  |
|  Database Name & Database ID (DB_NAME, DBID)     |
|  ------------------------------------------------|
|  Creation Timestamp (DB create date & time)      |
|                                                  |
|  ------------------------------------------------|
|  Datafile Information                            |
|    - Datafile name & location                    |
|    - Datafile number                             |
|    - Datafile status (ONLINE / OFFLINE)          |
|    - Checkpoint SCN of datafiles                 |
|                                                  |
|  ------------------------------------------------|
|  Redo Log Information                            |
|    - Redo log group number                       |
|    - Redo log member names & paths               |
|    - Redo log status (CURRENT / ACTIVE / etc.)   |
|    - Log sequence numbers                        |
|                                                  |
|  ------------------------------------------------|
|  Checkpoint Information                          |
|    - Database checkpoint SCN                     |
|    - Datafile checkpoint SCN                     |
|    - Last checkpoint time                        |
|                                                  |
|  ------------------------------------------------|
|  Archive Log Information (ARCHIVELOG mode)       |
|    - Archived log sequence numbers               |
|    - Archive log history                         |
|    - Last archived log info                      |
|                                                  |
|  ------------------------------------------------|
|  Tablespace Information                          |
|    - Tablespace names                            |
|    - Tablespace IDs                              |
|                                                  |
|  ------------------------------------------------|
|  Backup Information                              |
|    - RMAN backup records                         |
|    - Backup piece information                    |
|                                                  |
|  ------------------------------------------------|
|  Recovery Information                            |
|    - Required redo for recovery                  |
|    - Recovery start/end SCN                      |
|                                                  |
+--------------------------------------------------+
</pre>

# Data files 

* A datafile is a physical file on disk that stores the actual data of the Oracle database.
All database objects such as:

* tables
* indexes
* undo & temporary data
* User inserted records
* Metadata related structures (segment, extents, blocks)
are physically stored inside datafiles.

> Without datafiles, a database cannot store any data.

## Functions of a Datafile

1. Store Actual Database Data

Datafiles store:
* Table data
* Index data
* Undo data
* Data dictionary information

Every tablespace consists of one or more datafiles.

2. Provide Persistent Storage

* Datafiles keep data permanently on disk.
* Even if the database is shut down, data remains safe in datafiles.

3. Support Read & Write Operations

* Server processes read data blocks from datafiles into the Database Buffer Cache.
* DBWR writes dirty blocks from buffer cache back to datafiles.

4. Maintain Data Consistency

* Changes are first recorded in redo logs.
* After commit and DBWR activity, final consistent data is stored in datafiles.

5. Enable Recovery

During instance or media recovery, Oracle uses:
* Datafiles
* Redo logs
* Undo data
Datafiles are restored from backup and then recovered using redo.

6. Store Tablespace Information

* Each datafile belongs to only one tablespace.
Datafile header stores:
* Tablespace ID
* Checkpoint SCN
* File status

7. Support Database Growth

Datafiles can:
* Be resized
* Use AUTOEXTEND
* New datafiles can be added to tablespaces


## Information Stored in Datafiles

1. User Data

* Table rows (actual records)
* Column values
* LOB data (CLOB, BLOB, etc.)

2. Index Data

* Index blocks used for fast data access
* B-tree and bitmap index structures

3. Undo Data

* Old versions of data blocks
Used for:
* Rollback
* Read consistency
* Transaction recovery

4. Data Dictionary Data

* Metadata about database objects

Examples:
* Table definitions
* Column definitions
* User information
* Privileges

5. Segment Information

* Segment headers
* Free space management info
* Extent allocation details

6. Control Information in Datafile Header
(stored in the datafile header, not in blocks)

* File number
* Tablespace ID & name
* Checkpoint SCN
* Creation timestamp
* File status (ONLINE / OFFLINE)

7. Checkpoint Information

* Latest checkpoint SCN
* Used during crash & instance recovery

## Importance of datafile 

* Datafiles are important because they store the actual database data permanently and are essential for database operations, consistency, and recovery.

## Datafile size & location

<pre>SELECT name FROM v$datafile;</pre>
<pre>SELECT tablespace_name, file_name FROM dba_data_files;</pre>
<pre>SELECT tablespace_name,
       file_name,
       bytes/1024/1024 AS size_mb
FROM dba_data_files;</pre>

## Add Datafile to an Existing Tablespace & with AUTOEXTEND

<pre>ALTER TABLESPACE users
ADD DATAFILE '/u01/app/oracle/oradata/ORCL/users02.dbf'
SIZE 500M;</pre>

<pre>ALTER TABLESPACE users
ADD DATAFILE '/u01/app/oracle/oradata/ORCL/users03.dbf'
SIZE 500M
AUTOEXTEND ON
NEXT 100M
MAXSIZE 5G;</pre>

## How to Add New Tablespace with Datafile
<pre>CREATE TABLESPACE app_data
DATAFILE '/u01/app/oracle/oradata/ORCL/app_data01.dbf'
SIZE 500M
AUTOEXTEND ON
NEXT 100M
MAXSIZE 5G;</pre>



