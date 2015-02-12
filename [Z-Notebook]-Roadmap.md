## QBit roadmap

##Major

* Support Spring integration

1. Work with Spring @Context listeners 
2. Work with @Service, @InProcService, @RestServer
3. Nice to have work with Spring AOP / Proxy support to create cglib proxies
4. *qbit-spring* sub project


* Servlets

1. Integrate with Servlet async request and WebSocket support
2. ***qbit-servlet***

* Metrics engine, time series database

1. *qbit-core*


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


