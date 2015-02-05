This is the second part of this Rough Cut. 

So I said this before and I will say this again.
QBit is a lib not a framework.
You can use it with Spring, Vertx, Jetty, etc.
It does not want to take over your world.

But if you look at the last example, with the system event bus, it is starting to look a lot like EJB. WHICH IS NOT A GOOD THING FOR QBIT. Well, you don't have to use the system event bus. 

So if you want to use the system event bus, we make it easy. But you can use **a QBit event bus** and still have no compile time dependencies to QBit. You would do this by using a **private event bus**.

Remember that even Annotations are not compile time dependency because you can define your own and if they have the same name and params at QBit, then QBit will happily use them (same for Boon, this is a theme).

QBit is interface by convention like Go and Rust. It is not compile time dependent interfaces.
You can develop QBit services in standalone jar files that do not have any compile time dependencies on QBit.


Ok.. Enough monologue, let's get cracking.

Continuing our last [last example of the event bus](https://github.com/advantageous/qbit/wiki/%5BRough-Cut%5D-Working-with-event-bus). 
