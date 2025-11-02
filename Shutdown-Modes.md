### In Oracle Database, a "shutdown" is the process of cleanly closing the database and the associated instance. The type of shutdown you choose determines how Oracle handles current user connections, how it manages transactions, and the need for recovery upon the next startup.

### There are four main types of shutdown, which can be executed from SQL*Plus using the SHUTDOWN command with the appropriate option.

<img width="840" height="626" alt="image" src="https://github.com/user-attachments/assets/1b37fbd4-1308-4403-8512-b57182edd29e" />

### There are 3 normal users and 1 sys user.
### All are logged in.

<img width="1642" height="997" alt="image" src="https://github.com/user-attachments/assets/41e4bde9-10ef-4e8a-aa93-feb881d9e76f" />


## Shutdown Normal:

### This is the default and safest shutdown method.

### Command: SHUTDOWN or SHUTDOWN NORMAL

### During planned maintenance windows where you can afford to wait for users to finish their work and log out. It can take an indefinite amount of time if a user remains connected. 

<img width="1641" height="992" alt="image" src="https://github.com/user-attachments/assets/48430ff5-da12-4d9a-8b87-37662159ec56" />

## Shutdown Transactional:

### This mode is a compromise between safety and speed. It allows current transactions to complete but does not wait for the entire user session to end.

### Command: SHUTDOWN TRANSACTIONAL

### When you need to shut down the database more quickly than NORMAL but must allow active transactions to finish to prevent data loss. For example, before applying a patch where users have long-running sessions but you don't want to interrupt their current unit of work.

<img width="1636" height="987" alt="image" src="https://github.com/user-attachments/assets/f2966e50-a112-418d-b3d6-4e16e35e21de" />

.

### After rollback/commit the transaction, then only the database got closed.

<img width="1637" height="985" alt="image" src="https://github.com/user-attachments/assets/a02241b6-1948-4664-9ba0-954081d0794b" />

## Shutdown Immediate:

### This is the most frequently used method for planned, fast shutdowns, especially when you need to take control and cannot wait for users.

### Command: SHUTDOWN IMMEDIATE

### For most planned maintenance, backups, or when you need to shut down the database quickly and predictably. It's safe because it brings the database to a consistent state, but the rollback of large transactions can make it take longer.

<img width="1633" height="983" alt="image" src="https://github.com/user-attachments/assets/3bb792e5-fc01-4694-a402-318affcde110" />

### Even if there is no commit/rollback on transaction, the database will be closed.

## Shutdown Abort:

### This is the fastest but most unsafe shutdown method, equivalent to a database crash.

### Command: SHUTDOWN ABORT

### Only as a last resort when the database is hanging, unresponsive, or when other shutdown methods have failed. Also used in emergencies where the system must be powered down instantly (e.g., hardware failure). Never use it for a routine shutdown.

<img width="1640" height="987" alt="image" src="https://github.com/user-attachments/assets/7b4956bc-1787-431e-bdf4-ffcbe608ebe5" />

