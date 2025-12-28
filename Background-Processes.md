# Defination 

* Background processes are internal Oracle processes that perform critical database tasks such as logging, recovery, and memory management in the background. That’s why background processes are the backbone of the Oracle database.

> They are mainly of two types: mandatory and optional.

* Mandatory (Required) Background Processes
* Optional (Non-Mandatory) Background Processes

> Why are Background Processes Necessary

If background processes do not exist:

* Data will not be written to disk
* COMMIT operations will not work
* Crash recovery will not be possible
* Failed user processes will not be cleaned up
* The database may hang or crash

# Mandatory Background Processes in Oracle Database

1. SMON
2. PMON
3. DBWn
4. CKPT
5. LGWR
* If any of these processes is not running, the instance will not start or will crash.



# System monitor process ( SMON )

* SMON (System Monitor Process) is a mandatory Oracle background process.It is responsible for system-level recovery, cleanup, and maintenance of the Oracle database.Whenever the database starts or crashes abnormally, the SMON process ensures that the database is brought back to a consistent and usable state.

## Main Functions of SMON

1. Instance Recovery (Crash Recovery)

If the database crashes due to:

* Power failure
* Server crash
* Abnormal shutdown

Then during the next startup, SMON automatically performs instance recovery.

>  What happens during recovery:

* Applies redo log entries to recover committed transactions
* Rolls back uncommitted transactions using undo data
* This guarantees data consistency.

2. Cleaning Temporary Segments

Temporary segments are created during:

* Sorting
* Hash joins
* Order by operations

If these segments are left behind due to abnormal termination, SMON cleans and deallocates them automatically.

3. Free Space Coalescing

Over time, tablespaces may become fragmented.
SMON:

* Merges adjacent free extents
* Creates larger continuous free space

This improves space management and performance.

4. Undo Tablespace / Rollback Recovery

If some transactions were left incomplete:

* SMON uses undo tablespace
* Rolls back incomplete transactions

Makes the database consistent

5. Data Dictionary Consistency

SMON also ensures:

* Internal data dictionary consistency
* Fixes metadata-related inconsistencies if found during recovery

## SMON work flow 
<pre>                ┌─────────────────────────┐
                │  SMON (System Monitor)  │
                └────────────┬───────────┘
                             │
                             ▼
          ┌───────────────────────────────────┐
          │  Instance Recovery at Startup     │
          │  - Performs crash recovery        │
          │  - Applies redo from redo logs   │
          │  - Recovers uncommitted transactions
          └───────────────────────────────────┘
                             │
                             ▼
          ┌───────────────────────────────────┐
          │  Clean Up Temporary Segments      │
          │  - Removes unused temp segments  │
          │  - Frees temp tablespace space   │
          └───────────────────────────────────┘
                             │
                             ▼
          ┌───────────────────────────────────┐
          │  Coalesce Free Space in Datafiles │
          │  - Merges contiguous free extents │
          │  - Reduces fragmentation          │
          └───────────────────────────────────┘
                             │
                             ▼
          ┌───────────────────────────────────┐
          │  Monitor and Recover Tablespaces   │
          │  - Checks for offline datafiles    │
          │  - Performs media recovery if req │
          └───────────────────────────────────┘
                             │
                             ▼
                ┌─────────────────────────┐
                │  End of SMON Activities │
                └─────────────────────────┘</pre>


# Process Monitor ( PMON )

* PMON (Process Monitor) is a mandatory Oracle background process that monitors user processes and performs cleanup when a user or server process fails unexpectedly.
It is an essential part of the Oracle instance architecture.


## Main Functions of PMON

1. Failed Process Cleanup

* If a user process or server process crashes (for example: network failure, client crash, or abnormal disconnect), PMON detects the failure and cleans up all resources used by that process.

2. Transaction Recovery

If the failed session had any uncommitted transactions, PMON automatically:

* Rolls back the uncommitted changes
* Ensures database consistency and integrity

3. Resource Deallocation

PMON releases all resources held by the failed process, such as:

* PGA memory
* Locks on database objects
* Temporary segments
* Session-related information

This prevents resource leakage in the database.

4. Restarting Failed Background Processes

* In some cases (especially in shared server / dispatcher environments), if certain background or dispatcher processes fail, PMON may restart them automatically.

5. Service Registration with Listener

PMON communicates with the Oracle Listener to:

* Register database services
* Register dispatcher processes
* Inform the listener about instance status

This is called dynamic service registration.

> PMON maintains information related to:

* Active and failed sessions
* Allocated resources
* Process status
* Listener registration details

## Why is PMON Important

* Ensures stability ------------- Keeps the database stable after session crashes
* Maintains consistency --------- Rolls back uncommitted transactions
* Frees resources --------------- Prevents memory and lock issues
* Supports connectivity --------- Helps listener manage client connections


## PMON Work Flow
<pre>User / Server Process
        |
        |  (Process Failure)
        v
      PMON
        |
        |-- Rollback uncommitted transactions
        |-- Release locks
        |-- Free PGA memory
        |-- Clean session state
        |
        v
Database Consistency Maintained</pre>


# Database Writer Process ( DBWn )

* DBWN (Database Writer) is a mandatory Oracle background process.
It is responsible for writing modified data blocks from the Database Buffer Cache (SGA) to the datafiles on disk.
In some systems, DBWN may appear as DBW0, DBW1, DBW2, etc., because Oracle can use multiple database writer processes for better performance.


## What Does DBWN Do 

When a user performs any DML operation such as:

* INSERT
* UPDATE
* DELETE

Oracle does not directly modify the data on disk.

Instead:

* The required data block is first loaded into the Database Buffer Cache.
* Changes are made in memory.
* The modified block becomes a dirty block.
* DBWN later writes these dirty blocks to the datafiles.

## When Does DBWN Become Active

DBWN works continuously in the background but becomes active (writes data) in the following situations:

1. Low Free Buffers in Buffer Cache
* When Oracle needs free buffers to read new blocks.

2. Checkpoint Event (CKPT)
* DBWN is signaled to write dirty blocks to ensure consistency.

3. Timeout
* DBWN periodically writes dirty blocks after a fixed interval.

4. Tablespace or datafile is taken offline

5. Database is shut down

6. Backup operations

## Why Is DBWN Important

* Performance ----------- Prevents users from waiting for disk writes
* Memory Management ----- Frees buffer cache space
* Data Consistency ------ Works with checkpoints
* Recovery Support ------ Enables crash recovery using redo logs


## DBWN work flow 
<pre>User Process
     |
     |  INSERT / UPDATE / DELETE
     v
Database Buffer Cache (SGA)
   [Dirty Block]
        |
        |  (Checkpoint / Low Space / Timeout)
        v
      DBWN
        |
        v
   Datafiles (Disk)</pre>

# Check point process ( CKPT ) 

* It is a mandatory Oracle Database background process that is responsible for maintaining data consistency and supporting database recovery.

When changes occur in the database (such as INSERT, UPDATE, or DELETE operations), those changes are not written directly to the datafiles.
Instead, they are first stored in the Database Buffer Cache (memory) and Change information (redo) is stored in the Redo Log Buffer

* The CKPT process ensures that these in-memory modified blocks are safely and consistently written to disk.

* The main responsibility of CKPT is to signal DBWR and inform it that:
> “A checkpoint has occurred; write all modified (dirty) buffers to the datafiles.”
Additionally, CKPT updates important latest checkpoint information in control file and datafile header 

## CKPT records the following critical information:


1. Checkpoint SCN (System Change Number)

* Indicates up to which SCN all dirty blocks have been written to disk
* Used as the starting point for crash recovery

2. Checkpoint Timestamp

* Date and time when the checkpoint occurred
* Helps Oracle correlate SCN with time

3. Redo Log Sequence Number

* Identifies which redo log file was current at the time of the checkpoint
* Helps locate redo records during recovery

4. Redo Log Block Address (RBA)

* Exact position in the redo log where the checkpoint occurred
* Enables precise redo application during recovery

5. Datafile Number and Status

* Identifies which datafiles are consistent up to the checkpoint SCN
* Confirms datafile synchronization

6. Checkpoint Position Information

* Links redo logs and datafiles
* Ensures datafile headers and control files are in sync

## What is Checkpoint SCN

* SCN (System Change Number) is a unique, continuously increasing number generated by Oracle for every committed transaction.
The Checkpoint SCN indicates up to which SCN all modified data blocks have been successfully written to disk.

## When does CKPT (Checkpoint) occur

The CKPT process is triggered in the following situations:

1. Redo Log Switch

* When the current redo log file becomes full
* Oracle switches to the next redo log file
* A checkpoint is triggered to record consistency

2. Database Shutdown (Normal or Immediate)

* Oracle performs a clean checkpoint
* Ensures all dirty blocks are written to datafiles
* Allows fast startup without recovery

3. Incremental (Automatic) Checkpoints

* Occur periodically in the background
* Controlled by Oracle internally (FAST_START_MTTR_TARGET)
* Helps limit crash recovery time

4. Tablespace or Datafile Operations

* When a tablespace or datafile is taken offline
* When a tablespace is put in backup mode
* When a datafile is added or dropped

5. Manual Checkpoint

* Forces an immediate checkpoint

6. Database Structural Changes

* Adding or dropping datafiles
* Certain control file updates

## Why CKPT is important 


* Crash Recovery ------------ Allows Oracle to determine from which SCN recovery must begin
* Data Consistency ---------- Ensures datafiles and redo logs remain synchronized
* Fast Database Startup ----- Fewer redo records need to be applied during recovery
* Efficient Disk I/O -------- Helps DBWR optimize writing of dirty blocks

## types of checkpoints

1. Full (Complete) Checkpoint

What it is

* Ensures all dirty blocks in the Database Buffer Cache are written to datafiles
* Brings the database to a fully consistent state

When it occurs

* Normal or Immediate database shutdown
* ALTER SYSTEM CHECKPOINT;
* When a tablespace is taken offline


2. Incremental Checkpoint (Automatic Checkpoint)

What it is

* Writes only a portion of dirty blocks, not all at once
* Runs continuously in the background

When it occurs

* every 3 sec 

3. Partial Checkpoint

What it is

* Checkpoint applied to specific files or tablespaces
* Does not involve the entire database

When it occurs

* Redo log switch
* Taking a tablespace or datafile offline
* Placing a tablespace in backup mode

## CKPT work flow 
<pre>       USER DML OPERATIONS
          (INSERT/UPDATE/DELETE)
                    |
                    v
        -------------------------
        |  Database Buffer Cache |
        |   (Holds dirty blocks) |
        -------------------------
                    |
                    v
        -------------------------
        |    Redo Log Buffer    |
        | (Change vectors info)|
        -------------------------
                    |
                    v
             LGWR WRITES
         redo entries to redo log
          files on COMMIT
                    |
                    v
         -------------------------
         |    CKPT Process       |
         |  (Checkpoint event)  |
         -------------------------
            |           |
            | signals   | updates
            | DBWR      v
            |    -------------------
            |    | Datafile Header |
            |    -------------------
            v
       DBWR WRITES
     dirty blocks to datafiles
                    |
                    v
         -------------------------
         |    Control File       |
         | (Checkpoint info)     |
         -------------------------</pre>


# Log writer process ( LGWR )

* LGWR (Log Writer) is a mandatory Oracle background process responsible for writing redo log buffer contents to redo log files on disk.
It ensures data durability and crash recovery in Oracle Database.

* LGWR is the Oracle background process that writes redo log buffer entries to redo log files on commit or buffer full. It ensures durability, crash recovery, and database consistency.”

## Main Responsibilities of LGWR

1. Writes redo entries to redo log files whenever:

* A transaction is committed
* Redo log buffer is full
* Every 3 seconds (timeout rule)
* During checkpoint operations

2. Helps maintain database consistency and fast crash recovery.
3. Works asynchronously, so it does not slow down user transactions.

## Redo Entry Contains:

A redo entry stores all information required to redo (reapply) or undo a change. Typically, it includes:

1. Transaction Information

* Transaction ID → identifies which transaction made the change
* Commit/rollback flags → indicates if the transaction is committed

2. Change Information

* Data block changes → before and after values (sometimes only after image, depending on block type)
* Row-level information → rowid, column values

3. System Change Number (SCN)

* Unique timestamp representing the exact point in DB when the change occurred
* Used for recovery and maintaining consistency

4. Undo Information

* Information to undo the change if the transaction is rolled back

5. Redo Operation Type

* Type of operation: INSERT, UPDATE, DELETE, DDL, etc.

## Why LGWR is important

* Data Durability: Ensures committed transactions are permanently recorded.
* Crash Recovery: Redo log files allow database recovery after failure.
* Performance: Sequential writes are faster than random writes.
* Consistency: Maintains database integrity.

## LGWR  work flow 
<pre>Step 1: User Transaction Start
  └─ User executes DML (INSERT / UPDATE / DELETE)

Step 2: Changes Stored in Redo Log Buffer
  └─ Oracle records changes in **Redo Log Buffer** (SGA)
       └─ Contains: transaction info, SCN, before/after data

Step 3: Commit Command
  └─ User issues COMMIT
       └─ Triggers LGWR to write redo buffer

Step 4: LGWR Writes Redo Log File
  └─ LGWR writes **Redo Log Buffer contents** to **Redo Log Files** on disk
       └─ Sequential write → fast and efficient
       └─ Includes all redo entries for committed transactions

Step 5: Transaction Complete
  └─ COMMIT is acknowledged to user
  └─ Data is now durable on disk
  └─ In case of DB crash, redo log can be used to recover changes

Step 6: Other Triggers for LGWR
  ├─ Redo Log Buffer full → LGWR writes automatically
  ├─ Every 3 seconds → timeout write
  └─ During **checkpoint** → part of DBWR/CKPT flow</pre>

# important optional background processes

1. ARCn
2. RECO
3. MMON & MMNL
4. RVWR
5. SMCO

# Archiver Process (ARCn)

This is arguably the most critical optional process. It only exists if the database is in ARCHIVELOG mode.

* Function: It copies filled online redo log files to a designated archive log destination (like a secondary disk or cloud storage).
* Importance: Without ARCn, you cannot perform a point-in-time recovery of the database if a media failure occurs.

# Recoverer Process ( RECO )

* Function: Automatically resolves distributed transaction failures in a distributed database environment.
* Optional? Only if you are using distributed transactions.

# Manageability Monitor (MMON & MMNL)

These processes power the Oracle "self-healing" and tuning features.

* MMON (Manageability Monitor): Periodically captures performance statistics and writes them to the Automatic Workload Repository (AWR). It also issues alerts for threshold violations (e.g., "Tablespace nearly full").
* MMNL (Manageability Monitor Light): Responsible for flushing the Active Session History (ASH) buffer from memory to disk when it gets full.


# Recovery Writer (RVWR)

This process is only active when the Flashback Database feature is enabled.

* Function: It writes "flashback logs" to the Fast Recovery Area (FRA). These logs store pre-images of data blocks.
+1
* Importance: It allows a DBA to "rewind" the entire database to a previous point in time to undo a major user error or logical corruption.

# Space Management Coordinator (SMCO)

This process was introduced to automate storage management.

* Function: It coordinates various space management tasks, such as proactive space allocation (extending data files) and reclaiming space from dropped segments.
* Importance: It reduces the manual overhead for DBAs by preventing "out of space" errors before they happen.








