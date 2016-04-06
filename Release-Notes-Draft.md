* [660 Report back HttpClient connection issues](https://github.com/advantageous/qbit/issues/660)
* Implemented new Vertx EventBus bridge so QBit services can be called over the event bus. 
* [659 Improved WebSocket connection open handling](https://github.com/advantageous/qbit/issues/659)
* [656 Added Reactor One Shot task](https://github.com/advantageous/qbit/issues/656)

```java
        /* Add a task that repeats every ten seconds. */
        reactor.addOneShotAfterTask(10, TimeUnit.SECONDS, () -> {
            test.set(true);
            count.incrementAndGet();
        });
```
* [635 Improved Dispatch so creating things like Vertx EventBus bridge is possible](https://github.com/advantageous/qbit/issues/635)
* [631 Improved Serialization JSON strictness](https://github.com/advantageous/qbit/issues/631)
* [620 Added ability to filter requests before body is read to do things like filter on HttpRequest body size](https://github.com/advantageous/qbit/issues/620)
* [618 Fixed Hibernate Annotation breaking QBit problem](https://github.com/advantageous/qbit/issues/618)
* [614 Filters for HttpRequest and HttpResponse was added to support things like CORS response filters](https://github.com/advantageous/qbit/issues/614)
* [610 WebSocket RPC call fixes](https://github.com/advantageous/qbit/issues/610)
* Implemented Reactive Streams support
* [591 Fixed form handling issue when running embedded in Vertx instead of using Vertx as lib](https://github.com/advantageous/qbit/issues/591)
* [589 JSON list serialization was not working with nulls in list properly](https://github.com/advantageous/qbit/issues/589)
* [587 implement form params as part of http request](https://github.com/advantageous/qbit/issues/587)
* [586 issue warning if there is an attempt to create an interface with a blocking cal](https://github.com/advantageous/qbit/issues/586)
* [583 ServiceQueue should empty queue on stop](https://github.com/advantageous/qbit/issues/583)
* [582 EventManager.joinService needs a corresponding EventManager.leaveService](https://github.com/advantageous/qbit/issues/582)
* [576 addResponseDecorator is creating duplicate http headers](https://github.com/advantageous/qbit/issues/576)
* [575 of NoCache Header entry increments in every request if @NoCacheHeader is uses. ](https://github.com/advantageous/qbit/issues/575)
* [574 missing uri params was throwing an index out of bounds exception](https://github.com/advantageous/qbit/issues/574)
* [571 improved health system so it is fit to track errors and report them to monitoring systems](https://github.com/advantageous/qbit/issues/571)
* Added MDC support so that REST/WebSocket services can pass Logging MDC support to other downstream services. Request headers, request id, request info, etc. can be tracked in log to track down log message to originating request. [See MDC support documents](https://github.com/advantageous/qbit/wiki/%5BDocument%5D-MDC---Logging-Mapped-Diagnostic-Context,-RequestContext-and-HttpContext). There were several issues with this effort.

```java

final ManagedServiceBuilder managedServiceBuilder = managedServiceBuilder().setRootURI("/");

managedServiceBuilder.enableLoggingMappedDiagnosticContext();
```

* [568 Custom response when a message can't be parsed](https://github.com/advantageous/qbit/issues/568)
* Fixed integration issues with Guice interceptors and QBit.
* [563 Improved runtime speed of vertx tests](https://github.com/advantageous/qbit/issues/563)
* [562 Improve speed of websocket method call handling](https://github.com/advantageous/qbit/issues/562)
* [560 We were unable to send binary messages in websocket only text. Now we can send either text or binary](https://github.com/advantageous/qbit/issues/560)
* [559 Unable to open WebSocket connection message was confusing. Improved WebSocket handling and error messages](https://github.com/advantageous/qbit/issues/559)
* [549 Change QBit to ignore private methods and @IgnoreMethod](https://github.com/advantageous/qbit/issues/549)
*  We added DNS SVR records to the service discovery lib. [545 Improve DNS support](https://github.com/advantageous/qbit/issues/545)
* [540 Added Header annotation for all endpoints so we can properly control HTTP cache headers](https://github.com/advantageous/qbit/issues/540)
* [539 @RequestParam, @PathVariable, @HeaderParam does not give null value for optional request param.](https://github.com/advantageous/qbit/issues/539)
* [534 Made EventBusQueueAdapter recoverable by using a supplier](https://github.com/advantageous/qbit/issues/534)
* [533 Added base service class that takes a reactor, timer and statsCollector](https://github.com/advantageous/qbit/issues/533)
* [529 Map<String, Object> does not allow deeply nested lists and maps for JSON serialization / deserialization](https://github.com/advantageous/qbit/issues/529)
* [528 Take out hostname as an option for StatsReplication (some stats system encode the host name, some don't)](https://github.com/advantageous/qbit/issues/528)
* [526 Document a service marking itself in a failed state](https://github.com/advantageous/qbit/issues/526)
* [523 Add debugging for non started queues and queues that are filling up](https://github.com/advantageous/qbit/issues/523)
* [521 If batching is set to 1, create a no batch queue](https://github.com/advantageous/qbit/issues/521)
* We refactored the core Queuing classes, speed them up and simplified them.
* Added JMS as a QBit queue support
* [520 Support @GET, @DELETE, @HEAD, @POST, @PUT annotation in addition to @RequestMapping](https://github.com/advantageous/qbit/issues/520)
* [518 We now support Swagger for TextHttpResponse](https://github.com/advantageous/qbit/issues/518)
* [517 Add ability to specify a different contentType via RequestMapping](https://github.com/advantageous/qbit/issues/517)
* [516 QBit needs to ignores Scala generated methods](https://github.com/advantageous/qbit/issues/516)
* We added support to work with Scala from QBit. 
* [513 AsyncFutureBuilder for legacy integration and unit testing. Add support to make a blocking call to a non-blocking interface via a blocking get operation](https://github.com/advantageous/qbit/issues/513)
* AsyncFutureBuilder can support blocking calls for legacy integration and unit testing
* [499 Create websocket service client (ClientFactory) that is ServiceDiscovery aware](https://github.com/advantageous/qbit/issues/499)