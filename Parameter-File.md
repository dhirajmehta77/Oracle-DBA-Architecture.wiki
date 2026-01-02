# Defination 

A Parameter File is a file that contains initialization parameters required to start an Oracle Database instance.

When you issue the command:
<pre>STARTUP</pre>

Oracle must know:
* How much SGA/PGA memory to allocate
* Which database to open
* Where control files are located
* How many background processes to start
All this information is read from the Parameter File.
> Without a parameter file, the Oracle database instance cannot start.


# There are 2 Types of Parameter Files

1. PFILE 
2. SPFILE 

# PFILE (Parameter File)

* A PFILE is a text-based initialization parameter file that stores database startup parameters.
* It Can be edited manually using text vi
* we can read PFILE contents by using cat command
* we have to shut down the database to make any changes in PFILE

## Functions of PFILE

1. Provides Startup Configuration to the Oracle Instance
2. Defines Memory Structure (SGA & PGA)
3. Specifies Control File Location
4. Controls Background Processes
5. Allows Manual Editing of Parameters
6. Used in Recovery and Troubleshooting
PFILE is very useful when:
* SPFILE is corrupted or missing
* Database is not starting
* Performing disaster recovery
7. Sets Database Behavior and Features
PFILE controls database behavior like:
* Archivelog mode support (LOG_ARCHIVE_DEST)
* Undo management (UNDO_TABLESPACE)
* Optimizer behavior
* Cursor and session handling

## Information Available in PFILE
<pre>
db_name=ORCL
control_files='/u01/oradata/ORCL/control01.ctl'
sga_target=1G
pga_aggregate_target=500M
undo_tablespace=UNDOTBS1
processes=300
</pre>

## PFILE Location

<pre>$ORACLE_HOME/dbs/initORCL.ora</pre>

# SPFILE (Server Parameter File)

* An SPFILE is a binary server-managed parameter file used by Oracle to store initialization parameters.
* Oracle automatically reads SPFILE at startup
* Changes made using SQL commands are saved permanently
* Used in production environments


## Functions of SPFILE

1. Provides Initialization Parameters at Startup
2. Automatically Maintained by Oracle
3. Stores Memory Configuration (SGA & PGA)
4. Can Be Recreated from PFILE
5. Supports Dynamic Parameter Changes

One of the most important functions of SPFILE is:
* Allows parameter changes using SQL
* Saves changes permanently
Example:
<pre>ALTER SYSTEM SET sga_target=4G;</pre>
Change is written directly to SPFILE and applied:

* Immediately (if dynamic), or
* After next restart (if static)


## Information Available in SPFILE
<pre>
SPFILE (Server Parameter File)
│
├── Instance Identification
│   ├── db_name
│   ├── db_unique_name
│   └── instance_name
│
├── Memory Configuration
│   ├── memory_target
│   ├── memory_max_target
│   ├── sga_target
│   ├── sga_max_size
│   ├── pga_aggregate_target
│   └── pga_aggregate_limit
│
├── Control File Information
│   └── control_files
│
├── Redo Log & Archiving
│   ├── log_archive_mode
│   ├── log_archive_dest_1
│   ├── log_archive_format
│   └── log_archive_max_processes
│
├── Datafile & Tablespace Settings
│   ├── db_create_file_dest
│   ├── db_create_online_log_dest_n
│   └── db_block_size
│
├── Background Process & Resource Limits
│   ├── processes
│   ├── sessions
│   ├── transactions
│   ├── db_writer_processes
│   └── job_queue_processes
│
├── Undo Management
│   ├── undo_management
│   ├── undo_tablespace
│   └── undo_retention
│
├── Optimizer & Performance
│   ├── optimizer_mode
│   ├── optimizer_features_enable
│   └── cursor_sharing
│
├── Security & User Limits
│   ├── remote_login_passwordfile
│   ├── resource_limit
│   └── audit_trail
│
├── Diagnostic & Trace Files
│   ├── diagnostic_dest
│   ├── background_dump_dest
│   ├── user_dump_dest
│   └── core_dump_dest
│
├── RAC / Instance-Specific Parameters (if applicable)
│   ├── instance_number
│   ├── thread
│   ├── undo_tablespace (instance-specific)
│   └── cluster_database
│
└── Hidden / Internal Parameters
    └── "_underscore_parameters"
</pre>

## SPFILE Location

<pre>$ORACLE_HOME/dbs/spfileORCL.ora</pre>


# How to Start a Database When Both PFILE and SPFILE Are Missing and the DB Is Down

 Create a Minimal PFILE and Start the Database
* Step 1: Manually Create a Minimal PFILE
At the OS level, create a text file:
Location
<pre>$ORACLE_HOME/dbs/initORCL.ora</pre>

> Minimum required parameters
<pre>
db_name=ORCL
memory_target=1G
control_files='/u01/oradata/ORCL/control01.ctl'
</pre>

* Step 2: Start the Database Using the PFILE
<pre>
sqlplus / as sysdba
STARTUP PFILE='$ORACLE_HOME/dbs/initORCL.ora';
</pre>

* Step 3: Recreate the SPFILE (Recommended)
<pre>CREATE SPFILE FROM PFILE;</pre>

Then restart normally:
<pre>
SHUTDOWN IMMEDIATE
STARTUP
</pre>

# If the Database Is RUNNING and Both PFILE and SPFILE Are Deleted

* No immediate impact on the running database

1. Database Keeps Running Normally

* Oracle reads PFILE/SPFILE only at startup
**Once the instance is started**
* Parameters are loaded into memory (SGA/PGA)
* DB does NOT continuously read PFILE or SPFILE
* So, Deleting PFILE/SPFILE does NOT crash the running database

2. Problem Appears Only on Restart

* When you try to restart the database:
* Oracle looks for SPFILE first
* If not found, it looks for PFILE
* If both are missing → startup fails

## Immediate Action (While DB Is Still Running)

* Step 1: Recreate PFILE from Memory
<pre>CREATE PFILE FROM MEMORY;</pre>
Even if SPFILE is deleted at OS level, Oracle can still create PFILE from memory if the DB was started using SPFILE.

* Step 2: Recreate SPFILE (Recommended)
<pre>CREATE SPFILE FROM PFILE;</pre>

* Step 3: Verify
<pre>SHOW PARAMETER spfile;</pre>

# What Is a Dynamic Parameter in Oracle

* A dynamic parameter is an initialization parameter that can be changed while the database is running, without restarting the database or instance.

## Function of Dynamic Parameters
Dynamic parameters exist to:

* Tune performance on a running system
* Adjust resource usage (memory, processes, sessions)
* Avoid downtime
* Support 24×7 production systems

Examples:
<pre>
DYNAMIC PARAMETERS
------------------
|
|--> open_cursors
|--> sga_target
|--> pga_aggregate_target
|--> session_cached_cursors
|--> cursor_sharing
|--> optimizer_mode
|--> workarea_size_policy
|--> sql_trace
</pre>

## DYNAMIC PARAMETER CHANGE FLOW
<pre>
DYNAMIC PARAMETER CHANGE
-----------------------

ALTER SYSTEM SET parameter=value SCOPE=BOTH
                 |
                 |
          Change Applied Immediately
           (No Restart Required)
                 |
                 |
        Value Saved in Memory + SPFILE
</pre>

## Dynamic Scope Options
<pre>
SCOPE OPTIONS (DYNAMIC PARAMETERS)
---------------------------------
|
|--> MEMORY   → Immediate effect (temporary)
|
|--> SPFILE   → Effect after restart
|
|--> BOTH     → Immediate + permanent
</pre>

# What Is a Static Parameter in Oracle

* A static parameter is an initialization parameter that cannot be changed while the database is running.
Any change to a static parameter requires a database restart to take effect.
* Static parameters are read only at instance startup.
* Static parameters cannot be changed in memory
> STATIC parameter ke liye SCOPE=MEMORY ya SCOPE=BOTH use nahi kar sakte.
<img width="611" height="275" alt="image" src="https://github.com/user-attachments/assets/0a03b79b-b67f-4f24-a09e-81db48a5937a" />

## Why Static Parameters Important
Static parameters control core structural and architectural settings of the database, such as:

* Database identity
* Physical file structure
* Memory boundaries
* Block size
Changing them while the DB is running could corrupt data or destabilize the instance, so Oracle enforces a restart.

Examples:
<pre>
STATIC PARAMETERS
-----------------
|
|--> processes
|--> db_block_size
|--> control_files
|--> db_name
|--> undo_tablespace
|--> instance_name
|--> cluster_database
|--> remote_login_passwordfile
</pre>
## STATIC PARAMETER CHANGE FLOW
<pre>
STATIC PARAMETER CHANGE
----------------------

ALTER SYSTEM SET parameter=value SCOPE=SPFILE
                 |
                 |
           Database Restart
         (Shutdown + Startup)
                 |
                 |
          New Value Active
</pre>

# Dynamic Parameter vs Static Parameter
<pre><html>
<body>
<!--StartFragment--><html><head></head><body>
Feature | Dynamic | Static
-- | -- | --
Change at runtime | ✅ Yes | ❌ No
Needs restart | ❌ No | ✅ Yes
ALTER SYSTEM allowed | ✅ Yes | ❌ No
Stored in SPFILE | Optional | Required

</body></html><!--EndFragment-->
</body>
</html></pre>

# How to Check if a Parameter Is Static or Dynamic

## Static Parameter

* Using V$PARAMETER (Most Common)

<pre>SELECT name, issys_modifiable FROM v$parameter WHERE name = 'db_block_size';</pre>
Output:
<img width="832" height="130" alt="1111111111" src="https://github.com/user-attachments/assets/6d4d4e84-f8ee-4320-8b85-6f8260cd3f4e" />


## Dynamic Parameters

*  Using V$PARAMETER (Most Common)

<pre>SELECT name, issys_modifiable FROM v$parameter WHERE name = 'optimizer_mode';</pre>
Output:
<img width="834" height="138" alt="image" src="https://github.com/user-attachments/assets/55aa83e1-902b-4d70-934e-e846315b45ad" />

# How to change specific parameters with Scope=both/spfile/memory
> Scope=memory
<pre>
SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 300
SQL> alter system set open_cursors=500 scope=memory;

System altered.

SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 500
SQL> shut immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area 1509945616 bytes
Fixed Size		    8896784 bytes
Variable Size		  905969664 bytes
Database Buffers	  587202560 bytes
Redo Buffers		    7876608 bytes
Database opened.
SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 300
</pre>

> Scope=Both
<pre>
SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 300
SQL> alter system set open_cursors=500 scope=both; 

System altered.

SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 500
SQL> 
SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  922746880 bytes
Database Buffers	  603979776 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 500
SQL> 
</pre>

> Scope=spfile
<pre>
SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 500
SQL> alter system set open_cursors=300 scope=spfile;

System altered.

SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 500
SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  922746880 bytes
Database Buffers	  603979776 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> show parameter open_cursors;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
open_cursors			     integer	 300
SQL></pre>




















