# Optimistic Offline Lock

Optimistic Offline Lock - prevents conflicts between concurrent business transactions by detecting a conflict and rolling back the transaction.

Often a business transaction executes across a series of system transactions.
Once outside the confines of a single system transaction, we can't depend on database alone to ensure that the business transaction will leave the record data in a consistent state.
With one session editing data that another is reading an inconsistent read becomes likely.

Optimistic Offline Lock solves this problem by validation that the changes about to be commited by one session don't conflicy with the changes of another session.
A successful pre-commit validation is obtaining a lock indicating it is ok to go ahead with the cahnges to the record data.

Optimistic Offline Lock assumes that the chance of session conflict is low, while Pessimistic Offline Lock assumes that the chance of session conflict is high and therefore limits the system's concurrency.

The expectation that session conflict isn't likely allows multiple users to work with the same data at the same time.

## How It Works

An Optimistic Offline Lock is obtained by validating that, in the time since a session loaded a record, another session hasn't altered it.
It can be acquired at any time but is valid only during the system transaction in which it is obtained.
Thus, in order to that a business transaction not corrupt record data it must acquire an Optimistic Offline Lock for each member of its change set during the system transaction in which it applies changes to the database.

The most common implementation is to associate a version number with each record in your system.
When a record is loaded that number is maintained by the session along with all other session state.
Getting the Optimistic Offline Lock is a matter of comparing the version stored in your session data to the current version in the record data.
Once the verification succeeds, all changes, including an increment of the version, can be committed.
The version increment is what prevents inconsistent record data, as a session with an old version can't acquire the lock.

With an RDBMS data store the verification is a matter of adding the version number to the criteria of any SQL statements used to update or delete a record.
A single SQL statement can both acquire the lock and update the record data.
The final step is for the business transaction to inspect the row count returned by the SQL execution.
A row count of 1 indicates success; 0 indicates that the record has been changed or deleted.
With a row count of 0 the business transaction must rollback the system transaction to prevent any changes from entering the record data.
At this point the business transaction must either abort or attempt to resolve the conflict and retry.

In addition to a version number for each record, storing information as to who last modified a record and when can be quite useful when managing concurrency conflicts.
It’s a bad idea to use the modification timestamp rather than a version count for your optimistic checks because system clocks are simply too unreliable, especially if you're coordinating across multiple servers.

In an alternative implementation the where clause in the update includes every field in the row.
The advantage here is that you can use the where clause without using some form of version field, which can be handy if you can't add a version field by altering the database tables.
The problem is that this complicates the UPDATE statement with a potentially large where clause, which may also affect the database performance.

Often implementing Optimistic Offline Lock is left at including the version in UPDATE and DELETE statements, but this fails to address the problem of an inconsistent read.
The version reread will only work with repeatable read or stronger isolation. Anything weaker requires an increment of the version.

A version check might be an overkill for certain inconsistent read problems.
It makes sense to check conditions rather than the version in some cases in order to improve system liveliness.

The Coarse-Grained Lock can help with certain inconsistent read by treating a group of objects as a single lockable item.

The typical Optimistic Offline Lock scheme won't prevent record insert.

## When to Use It

Optimistic concurrency management is appropriate when the chance of conflict between any two business transactions is low.
Consider using optimistic concurrency as the default approach to business transaction conflict management in any system you build. 

The pessimistic version works well as a complement to its optimistic counterpart.
