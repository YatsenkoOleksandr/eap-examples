# Data Transfer Object

DTO - an object that carries data between processes in order to reduce the number of method calls.

When you are working with a remote interface (such as Remote Facade), each call to it is expensive.
As a result you need to reduce the number of calls, and that means thst you need to transfer more data with each call.

The solution is to create a Data Transfer Object (DTO) that can hold all the data for the call.

## How It Works

A single DTO usually contains more than just a single server object - it aggregates data from all the server objects that the remote object is likely to want data from.
Thus, if a remote object requests data about an order objects, the returned DTO will contain data from the order, the customer, the line items, the products on the line items, the delivery information, etc.

You can't transfer objects from a Domain Model - you have to transfer a simplified form of the data from the domain objects.

It makes sense to have a separate assessmbler object (mapper) for creating a DTO from the domain model, and updating the domain model from DTO.

## When to Use It

Use a DTO whenever you need to transfer multiple items of data between 2 process in a single method call.
