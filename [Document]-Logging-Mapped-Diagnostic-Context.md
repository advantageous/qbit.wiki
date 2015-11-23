QBit, microservices lib, has implemented the Logging Mapped Diagnostic Context (MDC). Prior to MDC it was difficult to track properly everything in logs since we had no integration with [MDC](http://logback.qos.ch/manual/mdc.html). 



We added support for MDC to log the requests coming from Microservice you write:
* UserID
* First name, last name
* Request URI
* remote address
* browser/use-agent

For microservice to microservice calls (service to service) we can track the URI, source IP of the system, request URI. You should also be able to track (or set) any extra headers that will make sense to log in the context of the application.

This allows you to customize the Pattern used to log - and allows items to be properly pushed to [Splunk](http://www.splunk.com/en_us/homepage.html), [GreyLog](https://www.graylog.org/), or [LogStash](https://www.elastic.co/products/logstash). This allows the MDC fields to be used for real-time operational intelligence using tools like **Splunk**, **LogStash** and **GreyLog**. This allows you to search, analyze and log streams from your microservices log to learn about usages of these services which is critical for debugging and learning about how your microservices are used. Distributed logging and distributed log analysis is sort of a given in a microservices architecture. 
	
Modern logging systems are designed to audit and debug distributed applications. QBit being a reactive microservice lib allows the creation of in-proc services and remote services, i.e., distributed applications. The in-proc services run in one or more threads using an actor/service queue model. QBit MDC support crosses the Thread/Queue/Actor Message boundary to facilitated debugging and provide a complete async call stack which is essential for debugging a message passing system like QBit which relies of `ServiceQueue`'s.

Since QBit focuses on creating distributed systems you have to deal with multiple clients simultaneously when dealing with logging and auditing. The concepts of MDC (Mapped Diagnostic Contexts) was covered in the book
***Logging Diagnostic Messages in Pattern Languages of Program Design 3***, by Neil Harrison (Addison-Wesley, 1997). QBit uses SLF4J API for Mapped Diagnostic Contexts (MDC).