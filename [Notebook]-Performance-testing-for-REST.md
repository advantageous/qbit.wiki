
##Performance testing for REST

QBit is similar to an actor model. QBit is actually an active object model.
The QBit services currently sit behind a queue. Calls are queued to the service, and
return messages are sent on a return queue. The programming model looks similar to 
Spring MVC, but it is actually a different model. However, it is still important
to show how QBit does against Spring MVC / Spring Boot. 
This comparison is not a true apples to apples comparison. 
It is not meant to upset anyone in the Spring MVC community.


