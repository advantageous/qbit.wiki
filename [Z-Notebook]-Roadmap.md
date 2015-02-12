# QBit roadmap

### Major


#### Servlets

1. Integrate with Servlet async request and WebSocket support
2. ***qbit-servlet***


#### Jetty support

1. ***qbit-jetty*** Build on top of ***qbit-servlet*** to provide jetty support for QBit

#### Support Spring integration

1. Work with Spring @Context listeners 
2. Work with @Service, @InProcService, @RestServer
3. Nice to have work with Spring AOP / Proxy support to create cglib proxies
4. ***qbit-spring*** sub project

#### Metrics engine, time series database

1. ***qbit-core*** improvement
2. Start with in-memory version
3. Use it and the event bus to explain QBit (IO, replication, etc.)

These are not minor importance overall. Just minor for the next few releases of QBit.

## Minor
1. kafka, camel, jms, and 0mq are great examples of things to integrate with 
1. they will aid in positioning QBit as a microservice framework
1. ***qbit-kafka*** Integrate QBit event bus with kafka
2. ***qbit-camel*** Integrate Camel with QBit event bus
3. ***qbit-jms*** Integrate JMS with QBit event bus 
4. ***qbit-0mq*** Integrate 0mq with QBit event bus
5. create new ring buffer base Queue
6. integrate with fast Queue from psycho blog
7. integrate with LMAX queue
8. **qbit-ratpack** I like ratpack. I want to combine QBit and ratpack.

## Bug parade - Gotta have missing features

### Major

1. uri params work in unit test but not integration server
2. embedded mode for vertx not working (works standalone but embedded broke)
3. @RequestMapping only does single uri, to be more like Spring MVC, needs to work with groups

### Minor

* Event Bus

1. Event bus no real difference between consume and publish. Not sure we can do much until we integrate with JMS or Kafka. Throwing an exception can mean we did not consume method. Needs plumbing. Might be part of the Kafka and/or JMS integration and not part of the core.
2. @EventChannel has a flag to use method name as part of event dispatch, we don't use it. Yet.


## Documentation roadmap

1. Document how callbacks work
2. Document how SystemManager works
3. Document how you can send non-REST / WebSocket RPC calls with a ServiceServer.
4. Document what a ServiceServer is
5. Create a TOC for main wiki and man github page
6. Create a website for the project
7. Use EventManager impl to explain QBit
8. Use Metrics engine to explain QBit



