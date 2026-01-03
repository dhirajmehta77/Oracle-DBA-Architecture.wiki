A session is a logical connection between a user process and the Oracle database instance.
Whenever a user connects to the database, Oracle creates a session to track that user’s activity.

> To established a connection there are some prerequisites must be available on both side client side and server side 

1. SERVER SIDE

* Listener configured and running
* Database Instance open
* User Account Exists & Unlocked
* Password & Profile Valid

2. CLIENT SIDE

* Oracle Client Installed
* Network Reachability
* tnsnames.ora Configuration
* Correct Login Credentials

  **Now user fire connection string **

>  STEP 1: Client Connection Initiation
<pre>sqlplus scott/tiger@orcl</pre>

now on the client side there is a process initiate called user process 
* it accept the user sql statement 
* its read tnsnames.ora file it checks 
HOST NAME
IP
PORT N
*  The SQL statement is sent to the server listener through the network

> STEP 3: Listener Request Receive Karta Hai

The listener:
* Accepts the incoming request
* first of all it verify the network connectivity
HOST NAME 
IP
PORT NO
If everything get matched then listener allow the connection
* Validates the service name
* Identifies the target database instance

> Step 4: Server Process Allocation
The listener requests the database instance to allocate a server process.

Two possibilities:
* Dedicated Server: One server process is created for this user
* Shared Server: A dispatcher is assigned
* PGA is allocated for the server process
* UGA is allocated for the session.


> Step 5: Listener Hands Off the Connection

* The listener provides the server process address to the client
* The client and server process establish a direct connection
* The listener’s role ends here

> Step 6: User Authentication

The server process performs authentication:

* Verifies username & password in Data dictonary
* Checks account status (locked/expired)
* Applies profile rules
If authentication succeeds → continue
If authentication fails → ORA error

The session is now fully established and ready to accept user commands.

## Complete Session Establishment
<pre>
Client
  |
  |-- Connection Request
  |
Listener
  |
  |-- Service Validation
  |-- Server Process Assignment
  |
Server Process
  |
  |-- Authentication
  |-- Session Creation
  |-- UGA Allocation
  |-- PGA Allocation
  |
Database Instance
  |
  |-- Privilege & Tablespace Validation
  |
SESSION READY
</pre>








