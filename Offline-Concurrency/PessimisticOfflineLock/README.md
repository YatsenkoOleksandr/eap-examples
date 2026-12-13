# Pessimistic Offline Lock

Pessimistic Offline Lock - prevents conflicts between concurrent business transactions by allowing only one business transaction at a time to access data.

Since offline concurrency involves manipulating data for a business transaction that spans multiple requests, the simplest approach would seem to be having a system transaction open for the whole business transaction.
However, this doesn't always work well because transaction systems aren't geared to work with long transactions.

Pessimistic Offline Lock prevents conflicts by forcing business transaction to acquire a lock on a piece of data before it starts to use it, so that once you begin a business transaction you can be sure you will complete it without being bounced by concurrency control.

## How It Works

Pessimistic Offline Lock implementation has 3 phases:
- determining of what type of lock you need;
- building a lock manager;
- defining procedures for a business transaction to use locks.

### Lock types

There are several lock types:
- exclusive write lock - this avoids conflict by not allowing 2 business transactions to make changes to the same record simultaneously;
- exclusive read lock - this forces a business transaction to have the most recent data, regardless of its intention to edit.

There is also read/write lock which combines 2 lock types to combine restrictive locking of the excludsive read as well as increased concurrency of the exclusive write lock:

1. Read and write locks are mutually exclusive:
   - a record can't be write-locked if any other business transaction owns a read lock on it;
   - a record can't be read-locked if any other business transaction owns a write lock on it.
2. Concurrent read locks are acceptable - the existence of a single read lock prevents any business transaction from editing the record, so there is no harm in allowing any number of sessions as readers once one has been allowed to read.

Allowing multiple read locks is what increases system concurrency.
The downside of this scheme is an implementation complexity.

The wrong lock type and strategy might result to ineffective Pessimistic Offline Lock strategy which:
a. doesn't prevent conflict
b. affects the concurrency

### Lock Manager

Lock manager's job is to grant or deny any request by a business transaction to acquire or release a lock.
It's quite possible that your concept of a business transaction isn't some thing that can be uniquely identified, which makes it a bit difficult to pass a business transaction to the lock manager.
In this case consider your concept as a session.
As long as business transactions execute serially within a session, the session will be fine as a Pessimistic Offline Lock owner.

The lock manager could be an in-memory hash table or it might be a database table.
Lock manager should be a singleton.
In-memory lock will not work if application server is clustered - in this case use database-based lock.

Business transactions should interact with the lock manager only, its implementation must be private.


### Lock Manager usage in Business Transaction

An option is to perform an optimistic check on an item after you acquire the Pessimistic Offline Lock. You should be very sure that you have the latest version of an object after you’ve locked it, which usually translates to acquiring the lock before loading the data.

Usually we lock the ID (or primary key) that we use to find those objects.
This allows to obtain the lock before load.

Release lock when the business transaction completes.
However, it is not prohibited to relase lock earlier - but that should be reasoning.

Abort business transaction when it can't acquire the lock.
It is acceptable since Pessimistic Offline Lock should result in failure.

If the lock table is in the database, interact with it within a system transaction and full advantage of serialization capabilities of database provider.
With the exclusive read and exclusive write locks serialization use database constraint to enforce uniqueness on the column storing the lockable item's ID.
System transaction with serializable isolation level provides ultimate safety as it guarantess no inconsistent reads.

Be aware of possible deadlocks when users need different resources (user 1 locked resource A and need resource B, user 2 locked resource B and need resource A).
Throw an exception if lock is unavailable - this will prevent deadlock and necessity to resolve it.

Introduce lock timeout for lost sessions - implement timeout mechanism managed by application server.
Timeouts can be implemented by registering callback that releases all locks when the HTTP session becomes invalid.
Another option is to associate a timestamp with each lock and consider invalid any lock older than a certain age.

## When to Use It

Pessimistic Offline Lock is appropriate when the chance of conflict between concurrent sessions is high.
Locking is also appropriate when the cost of a conflict is too high.
Use Pessimistic Offline Lock where it's truly required.

If you have to use Pessimistic Offline Lock, you should also consider a long transaction.

Don’t use these techniques if your business transactions fit within a single system transaction.
Many system transaction pessimistic locking techniques ship with the application and database servers you’re already using, among them the `SELECT FOR UPDATE` SQL statement for database locking and application server locking.
