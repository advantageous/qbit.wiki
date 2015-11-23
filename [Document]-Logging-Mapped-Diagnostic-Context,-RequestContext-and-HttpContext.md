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

Since QBit, the microservices lib, focuses on creating distributed systems you have to deal with multiple clients simultaneously when dealing with logging and auditing. The concepts of MDC (Mapped Diagnostic Contexts) was covered in the book ***Logging Diagnostic Messages in Pattern Languages of Program Design 3***, by Neil Harrison (Addison-Wesley, 1997). QBit uses SLF4J API for Mapped Diagnostic Contexts (MDC).

## Examples of using MDC

QBit provides the class `ManagedServiceBuilder` which is a utility class for when you are running in a PaaS like Heroku or Docker. It also allows you to share stat, health and system manager setup. You can also do things like enable stats (statsD support baked in), and install service discovery / distributed health (Consul, SkyDNS), etc. 

The `ManagedServiceBuilder` to support MDC now provides a method `enableLoggingMappedDiagnosticContext()`. This installs the correct QBit interceptors to provide MDC logging and to create an async service call stack. 


Let's demonstrate how this works with a simple example `RestService`.

@RequestMapping ("rest")
public class RestService {

    private final Logger logger = LoggerFactory.getLogger(RestService.class);

...

    @RequestMapping ("mdc")
    public void mdc(final Callback<Map<String,String>> callback) {
        logger.info("CALLED MDC");
        callback.returnThis(MDC.getCopyOfContextMap());
    }
...

```

To make mdc work for the log, we will add the logback.xml file to the Java resources.

#### /resources/logback.xml
```xml
<configuration>

    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n- 
%X{requestRemoteAddress} - %X{requestUri} - %X{requestHttpMethod}%n</pattern>
        </encoder>
    </appender>


    <logger name="io.advantageous.qbit" level="DEBUG"/>

    <root level="INFO">
        <appender-ref ref="STDOUT"/>
    </root>
</configuration>
```

Notice the syntax `%X{requestRemoteAddress}`, this allows you to access the current HTTP request's remote address.

 
When constructing this service, you have to call `enableLoggingMappedDiagnosticContext`.

#### Turning on MDC support for ManagedServiceBuilder

```java

        final ManagedServiceBuilder managedServiceBuilder = ManagedServiceBuilder.managedServiceBuilder();
        managedServiceBuilder.setRootURI("/");
        managedServiceBuilder.enableLoggingMappedDiagnosticContext();

        final RestService restService = new RestService();

        managedServiceBuilder.addEndpointService(restService);


        managedServiceBuilder.getEndpointServerBuilder().build().startServer();

```

At this point you can access the service with curl as follows:

#### Accessing the service with curl to see mdc

```sh
 curl http://localhost:8080/rest/mdc | jq .
{
  "requestRemoteAddress": "0:0:0:0:0:0:0:1:63772",
  "requestUri": "/rest/mdc",
  "requestHttpMethod": "GET"
}

```

#### Output of log
```
18:57:00.516 [QueueListener|Send Queue  rest] INFO  i.a.qbit.example.mdc.RestService - CALLED MDC
- 0:0:0:0:0:0:0:1:63797 - /rest/mdc - GET
```

Notice that the `requestRemoteAddress`, `requestUri`, and `requestHttpMethod` was output to the log.

This is important and nice. But what if you have downstream services, i.e., ServiceQueue service or a ServiceBundle service. These services are running on other threads. Will QBit pass handle this case? Yes. Yes it will. 

