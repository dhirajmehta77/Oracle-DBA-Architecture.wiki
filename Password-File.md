# Defination

* In Oracle Database, a Password File is a separate file that stores the passwords of administrative users, mainly those who have SYSDBA or SYSOPER privileges.
This file is used to allow remote administrative connections to the database.

## What Are the Functions of a Password File

Main function:
* It allows a database administrator to log in remotely with SYSDBA or SYSOPER privileges, even when the database is not open.

Example:

<pre>sqlplus sys/password@ORCL as sysdba</pre>

If the password file exists → login succeeds
If the password file does not exist → login fails

## Why Is the Password File Important

* Database is down ------------------- Remote SYSDBA login is still possible
* RMAN backup and recovery ----------- RMAN uses the password file for remote connections
* Data Guard / Standby database ------ Password file is mandatory
* Remote administration -------------- No need to log in physically on the server

## What Information Is Stored in a Password File

* Usernames (e.g., SYS) ------ Which administrative users are allowed
* Encrypted Passwords -------- Passwords are stored in encrypted format
* Privileges ----------------- Whether the user has SYSDBA or SYSOPER rights


## The password file is usually located at
<pre>$ORACLE_HOME/dbs/orapwORCL</pre>

## How to Create a Password File
<pre>orapwd file=orapwORCL password=NewPassword entries=5 force=y</pre>


# Important Parameters to Check

Password file usage depends on this parameter
<pre>SHOW PARAMETER remote_login_passwordfile;</pre>
<img width="710" height="113" alt="x1" src="https://github.com/user-attachments/assets/56f77354-67ce-4918-a3b3-243ee32c13f8" />
Values:

* EXCLUSIVE → One DB uses password file (recommended)
* SHARED → Multiple DBs share it (old)
* NONE → Password file not used

# Change SYS Password When Database Is OPEN
This is the most common and recommended method.

* Step 1: Login as SYSDBA
<pre>sqlplus / as sysdba</pre>

* Step 2: Change the SYS password
<pre>ALTER USER sys IDENTIFIED BY NewPassword;</pre>

# Change SYS Password When Database Is DOWN

You cannot use ALTER USER if DB is down.
In this case, you must recreate the password file.

* Step 1: Go to dbs directory
<pre>cd $ORACLE_HOME/dbs</pre>

* Step 2: Recreate password file
<pre>orapwd file=orapwORCL password=NewPassword entries=5 force=y</pre>

* Step 3: Start database
<pre>
sqlplus / as sysdba
startup
</pre>
















