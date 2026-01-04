# Read Consistency

* Oracle ensure that when you run a select querry you always see the data as it was at the moment your querry started not the new changes being made by other transactions 

## What is the function of Read Consistency

The main functions of Read Consistency are:
* To prevent dirty reads
* To ensure data does not change during query execution
* To return the same result set for a query

Oracle achieves this using UNDO data.

## How does Read Consistency work

Oracle follows these steps:

1. A query starts execution
2. Oracle records the current SCN (System Change Number)
3. If a modified data block is encountered:
* Oracle retrieves old data from the UNDO segment
* Applies rollback to reconstruct the old version
4. The user is shown the consistent version of the data
* This process is called a consistent read.

## Importance of Read Consistency

Read Consistency is important because:

* It prevents dirty reads
* Reports and SELECT queries return accurate data
* Data reliability is maintained in multi-user environments
* Query results do not change midway during execution

Without read consistency:
* Reports could be incorrect
* Users might see partially updated data
* Data integrity could be compromised

**Example (Session-Based)**

> session - 1 

<img width="794" height="485" alt="image" src="https://github.com/user-attachments/assets/84dd60c9-7020-499b-ab54-a772492fd944" />

> session - 2 

<img width="828" height="407" alt="image" src="https://github.com/user-attachments/assets/535034c3-f655-41e5-bac4-9c1bc984608f" />

Why?

* Session 1 updated the row but did not commit
* Oracle uses UNDO data to show the old value
* This behavior is called Read Consistency

> session - 1 
<img width="360" height="105" alt="image" src="https://github.com/user-attachments/assets/f5883476-16a6-42ba-b783-761ddddacbf0" />

> session - 2 
<img width="810" height="403" alt="image" src="https://github.com/user-attachments/assets/88c490b5-e22b-42f8-adc9-f5f39e63bf4c" />


# Undo Retention policy 

UNDO Retention Policy defines how long Oracle should retain undo data in the undo tablespace before it can be overwritten.

Undo data is required for:
* Read consistency
* Transaction rollback
* Flashback operations

UNDO Retention Policy specifies the minimum time (in seconds) for which undo records should be preserved after a transaction commits.
* By default it is 15 min 
<pre>UNDO_RETENTION = 900   -- 15 minutes</pre>
This means Oracle tries to keep undo data for at least 15 minutes.

## Function of UNDO Retention Policy

The main functions are:

1. Support Read Consistency
* Allows long-running queries to access older versions of data

2. Support Rollback
* Enables users to rollback uncommitted or failed transactions

3. Enable Flashback Features
* Flashback Query
* Flashback Table
* Flashback Transaction

4. Prevent ORA-01555 (Snapshot Too Old)
* By keeping undo data available for a longer duration

## How to increase UNDO_RETENTION

<pre>
SHOW PARAMETER undo;
ALTER SYSTEM SET UNDO_RETENTION = 1800;
</pre>
<img width="723" height="385" alt="image" src="https://github.com/user-attachments/assets/fa79afcd-8bac-487e-b6da-67042cb219d3" />
* 30m × 60s = 1800 seconds

## How UNDO Retention Works (Internally)

1. A transaction modifies data
2. Oracle stores old values in the UNDO tablespace
3. After commit:
* Undo is not immediately deleted
* It becomes expired only after retention time is met
4. If undo tablespace needs space:
* Oracle may overwrite expired undo
* If no expired undo exists → Oracle may reuse unexpired undo (depending on policy)

## Types of UNDO Retention Policy

1. BEST EFFORT (Default)

* Oracle tries to honor UNDO_RETENTION
* But may overwrite undo if space is required

2. GUARANTEE

* Oracle guarantees undo retention for the specified time
* Undo will not be overwritten, even if tablespace is full

<pre>ALTER TABLESPACE undotbs1 RETENTION GUARANTEE;</pre>
Risk: DML may fail with ORA-30036 if undo tablespace becomes full.

## Importance of UNDO Retention Policy

UNDO Retention is important because:

* Long-running SELECT queries work properly
* Prevents ORA-01555 (Snapshot Too Old)
* Enables flashback operations
* Ensures reliable rollback of transactions
* Maintains read consistency in multi-user systems

Without proper undo retention:
* Queries may fail
* Flashback may not work
* Reports may return errors

## Example UNDO_RETENTION = 600 (10 minutes)

> Session - 1 (Long Query):
<pre>SELECT * FROM emp;   -- takes 20 minutes</pre>
* started at 7:00 AM

> Session - 2 ( Update + commit ) 
<pre>
UPDATE emp SET salary = 1000 where empno=7369;
COMMIT;
</pre>
* Someone updated at 7:05 AM and also committed

> Session - 1 
session 1 will get snapshot too old error coz the UNDO_RETENTION = 600 (10 minutes) only so session 1 will get result only if it querry will excuted under 7:15 AM 
<pre>ORA-01555: snapshot too old</pre>


# ROLLBACK

ROLLBACK is a SQL command used to undo changes made by the current transaction and restore the database to its previous consistent state.
* Only changes that are not committed can be rolled back.

## Functions of ROLLBACK

The main functions of rollback are:

* Cancel uncommitted INSERT / UPDATE / DELETE operations
* Restore data to its previous values
* Use undo data to reverse changes
* Prevent incorrect transactions from being permanently saved

## How does ROLLBACK work

* Oracle generates UNDO data for every DML operation
* Undo data is stored in the UNDO tablespace
* When ROLLBACK is executed:
Oracle reads the undo records
Reverses the changes made by the transaction

## Importance of ROLLBACK

1. Data consistency
* Ensures incorrect changes do not become permanent.

2. Error handling
* Safely cancels transactions when an error occurs.

3. Protection from user mistakes
* Helps recover from accidental UPDATE or DELETE operations.

4. Crash recovery
* Oracle automatically rolls back uncommitted transactions after a crash.


## When does ROLLBACK occur automatically

Oracle performs an automatic rollback when:
* User session disconnects unexpectedly
* Database or instance crashes
* A DML error occurs
* A deadlock is detected

## Example
<pre>
SQL> select * from emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    100 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

SQL> update emp set sal=800 where empno=7369;

1 row updated.

SQL> select * from emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

SQL> rollback;

Rollback complete.

SQL> select * from emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    100 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

SQL></pre>
<img width="800" height="442" alt="image" src="https://github.com/user-attachments/assets/88638dec-2f17-4722-bb1c-2a8904036bd3" />
<img width="805" height="563" alt="image" src="https://github.com/user-attachments/assets/b53a8391-5351-42f5-83f9-4a74fdab2c29" />

# Roll Forward

* Roll forward is the process of applying redo log records to datafiles during instance or media recovery. it replays committed or uncommitted transactions to bring datafiles to a consistent state. Roll forward uses redo logs and its performed by SMON  during startup  recovery.

Roll Forward is a database recovery process that reapplies committed changes from redo logs to datafiles to restore the database after a failure.

## Functions of ROLL FORWARD

The main functions of roll forward are:
* Reapply committed transactions from redo logs
* Bring datafiles to the latest consistent state
* Recover the database after crash or media failure
* Apply only committed data

## How does ROLL FORWARD work

* Oracle records every committed transaction in redo log files
* During recovery:
1. Oracle reads the redo logs
2. Missing changes are re-applied to the datafiles
3. This process is called roll forward

## Importance of ROLL FORWARD

1. Prevents data loss
* Ensures committed data is not lost after a crash.

2. Maintains database consistency
* Synchronizes datafiles with redo logs.

3. Enables fast recovery
* Avoids full database restore in most crash scenarios.











