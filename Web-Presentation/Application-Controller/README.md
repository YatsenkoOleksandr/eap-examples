# Application Controller

A centralized point for handling screen navigation and the flow of an application

Application Controller contains flow logic. Input Controllers ask the Application Controller for the appropriate commands for execution against a model and the correct view to use depending on the application context.

# How It Works

An Application Controller has two main responsibilities: deciding which domain logic to run and deciding the view with which to display the response.
To do this it typically holds two structured collections of class references, one for domain commands to execute against in the domain layer and one of views.

For both the domain commands and the view, the application controller needs a way to store something it can invoke. A Command [Gang of Four] is a good choice, since it allows it to  easily get hold of and run a block of code.
The domain commands can be command objects that are part of the Application Controller layer, or they can be references to a Transaction Script or domain object methods in the domain layer.

# When to Use It

f the flow and navigation of your application are simple enough so that anyone can visit any screen in pretty much any order, there’s little value in a Application Controller.
The strength of an Application Controller comes from definite rules about the order in which pages should be visited and different views depending on the state of objects.