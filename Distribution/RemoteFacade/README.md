# Remote Facade

Remote Facade - provides a coarse-grained facade on fine-grained objects to improve efficiency over a network.

Any object that's intended to be used as a remote objects needs a coarse-grained interface that minimizes the number of calls needed to get something done.

A Remote Facade translates coarse-grained methods onto the underlying fine-grained objects. 

Remote Facade should not have a domain logic.

# How It Works

In a simple case, a Remote Facade replaces all the getting and setting methods with one getter and one setter, often referred to as bulk accessors.
When a client calls a bulk setter, facade reads the data from the seeting method and calls the individual accessors on the real object.

In a more complex case a single Remote Facade may act as a remote gateway for many fine-grained objects.

Remote Facade can be stateful or stateless.
If the interaction involves state across a session, then it nees to store session state somewhere using Client Session State or Database Session State, or an implementation of Server Session State.
As stateful a Remote Facade can hold on to its own state, which makes for an easy implementation of Server Session State, but this may lead to performance issues when you have thousands of simultaneous users.

Several other responsibilities can be added to a Remote Facade:
- secutity - an access contol which users can invoke methods
- transaction control - remote facade method can start a transaction, do all the internal work and the commit the transaction at the end.

Any facade should be a thin skin that has only minimal responsibilities.

## When to Use It

Use Remote Facade whenever you need remote access to a fine-grained object model.
You gain the advantages of a coarse-grained interface while still keeping the advantage of fine-grained objects, giving you the best of both worlds.

The most common use of this pattern is between a presentation and a Domain Model, where the two may run on different processes.

Remote Facades imply a synchronous - that is, a remote procedure call - style of distribution.
