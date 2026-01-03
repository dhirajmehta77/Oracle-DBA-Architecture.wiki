# Alert log file 

* The alert log file is a diagnostic log file in Oracle Database that records major database events, errors, and status changes.
It acts as the primary troubleshooting file for DBAs.
* The alert log file is the primary diagnostic file in Oracle that records critical database events and errors, and it is the first place a DBA checks during troubleshooting.

## What is the main purpose of the Alert Log File

* The main purpose of the alert log is to monitor database health and capture critical events such as startup, shutdown, errors, and recovery activities.

## Why is the Alert Log File important for a DBA

* It is the first file checked during database failures.
* Helps identify when and why a problem occurred.
* Essential for crash recovery analysis.
* Provides a timeline of database activities.
* Critical for performance and availability monitoring.

## Information Stored in Alert Log File
<pre>
+----------------------------------------------------+
|                 ALERT LOG FILE                     |
|   (alert_<instance_name>.log)                      |
+----------------------------------------------------+
|                                                    |
| 1. Database Startup Information                    |
|    - Instance started                              |
|    - SGA allocated                                 |
|    - Database mounted                              |
|    - Database opened                               |
|                                                    |
| 2. Database Shutdown Information                   |
|    - Normal / Immediate / Abort shutdown           |
|                                                    |
| 3. Redo Log Activity                               |
|    - Log switch (Group n → Group m)                |
|    - Log file archival status                     |
|                                                    |
| 4. Checkpoint Information                          |
|    - Checkpoint started                            |
|    - Checkpoint completed                          |
|                                                    |
| 5. Background Process Messages                     |
|    - LGWR errors                                   |
|    - DBWR errors                                   |
|    - ARCn failures                                 |
|                                                    |
| 6. Error & Warning Messages                        |
|    - ORA-00600 (Internal error)                    |
|    - ORA-04031 (Shared pool memory error)          |
|    - ORA-00060 (Deadlock detected)                 |
|                                                    |
| 7. Recovery Information                            |
|    - Instance recovery started                     |
|    - Crash recovery completed                      |
|                                                    |
| 8. Tablespace & Datafile Alerts                    |
|    - Tablespace almost full                        |
|    - Datafile offline / online                     |
|                                                    |
| 9. Parameter Change Records                        |
|    - ALTER SYSTEM SET (SPFILE)                     |
|                                                    |
| 10. Archive Log Information                        |
|     - Archive log created                          |
|     - Archive destination issues                   |
|                                                    |
+----------------------------------------------------+
</pre>

## Alert Log Location
<pre>select value from v$diag_info where name='Diag Trace';</[pre>

## How do you check or monitor the Alert Log File

On Linux systems:
<pre>tail -f alert_prod.log</pre>

## we can also check it ADRCI

 ADRCI (Automatic Diagnostic Repository Command Interpreter) is a command-line tool used to view and manage diagnostic data such as alert logs and trace files stored in ADR.

* Step 1: Start ADRCI
<pre>adrci</pre>

* Step 2: Set the ADR Home
<pre>adrci> set home diag/rdbms/prod/prod</pre>

* Step 3: View the Alert Log (Text Mode)
<pre>adrci> show alert</pre>

* Step 4: View Alert Log Continuously (Real-Time)
<pre>adrci> show alert -tail</pre>

<img width="668" height="367" alt="image" src="https://github.com/user-attachments/assets/2c3abc71-4352-4b43-a35f-2d47de3e91da" />


# Trace File

* A trace file in Oracle Database is a detailed diagnostic file that records errors, SQL execution steps, wait events, and process-level information. It is mainly used by DBAs for troubleshooting, performance tuning, and root cause analysis of database issues.

## Functions of a Trace File

The primary functions of a trace file are:

* To capture detailed error information
* To help in performance troubleshooting
* To record SQL execution steps
* To diagnose session-level and background process issues
* To provide evidence for Oracle Support (SR analysis)

## Importance of Trace Files

Trace files are extremely important because:
* They help DBAs perform root cause analysis
* They are essential for performance tuning
* They assist in diagnosing production issues
* They are required while raising Oracle Support Requests
* They help analyze unexpected database crashes and internal errors

> Without trace files, deep-level database troubleshooting and performance analysis is not possible.

## Information Stored in Trace File
<pre>
TRACE FILE
│
├── 1. HEADER INFORMATION
│   │
│   ├── Trace File Name
│   ├── Database Name
│   ├── Instance Name
│   ├── Oracle Version
│   ├── Operating System Details
│   ├── Timestamp (Trace Start Time)
│   └── Process ID (PID / SPID)
│
├── 2. SESSION INFORMATION
│   │
│   ├── Session ID (SID)
│   ├── Serial Number
│   ├── Database Username
│   ├── OS User
│   ├── Client Machine Name
│   ├── Program / Application Name
│   └── Module / Action
│
├── 3. SQL EXECUTION DETAILS
│   │
│   ├── SQL Text
│   │
│   ├── Parse Phase
│   │   ├── CPU Time
│   │   ├── Elapsed Time
│   │   └── Errors (if any)
│   │
│   ├── Execute Phase
│   │   ├── Number of Executions
│   │   ├── Rows Processed
│   │   └── CPU Usage
│   │
│   └── Fetch Phase
│       ├── Rows Returned
│       ├── Logical Reads
│       └── Physical Reads
│
├── 4. WAIT EVENTS INFORMATION
│   │
│   ├── Wait Event Name
│   ├── Wait Class
│   ├── Time Waited
│   ├── Number of Waits
│   └── Object / File / Block Details
│
├── 5. I/O STATISTICS
│   │
│   ├── Physical Reads
│   ├── Physical Writes
│   ├── Logical Reads (Buffer Gets)
│   ├── Direct Path Reads
│   └── Direct Path Writes
│
├── 6. ERROR INFORMATION
│   │
│   ├── ORA- Errors (e.g. ORA-00600, ORA-07445)
│   ├── Error Stack Trace
│   ├── Error Arguments
│   └── Timestamp of Error
│
├── 7. LOCK & LATCH INFORMATION
│   │
│   ├── Row Lock Contention
│   ├── Enqueue Waits
│   ├── Latch Gets / Misses
│   └── Mutex Contention (new versions)
│
├── 8. BACKGROUND PROCESS DETAILS
│   │
│   ├── Process Name (DBWR / LGWR / SMON / PMON)
│   ├── Internal Errors
│   ├── Process Failures
│   └── Recovery Related Information
│
├── 9. MEMORY & RESOURCE USAGE
│   │
│   ├── PGA Memory Usage
│   ├── UGA Usage (if applicable)
│   ├── Work Area Size
│   └── Sort / Hash Usage
│
└── 10. TRACE FOOTER
    │
    ├── Trace End Time
    ├── Total CPU Time
    ├── Total Elapsed Time
    └── Trace Completion Status
</pre>

## Check Current Session Trace File Name
<pre>SELECT value FROM v$diag_info WHERE name = 'Default Trace File';</pre>












