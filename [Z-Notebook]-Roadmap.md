## QBit roadmap

* Support Spring integration

1. Work with Spring @Context listeners 
2. Work with @Service, @InProcService, @RestServer
3. Nice to have work with Spring AOP / Proxy support to create cglib proxies
4. *qbit-spring* sub project

## Bug parade - Gotta have missing features

Major
** uri params work in unit test but not integration server
** embedded mode for vertx not working (works standalone but embedded broke)
** @RequestMapping only does single uri, to be more like Spring MVC, needs to work with groups

Minor
** Event bus no real difference between consume and publish
*** Not sure we can do much until we integrate with JMS or Kafka
*** Throwing an exception can mean we did not consume method.
*** Needs plumbing
*** Might be part of the Kafka and/or JMS integration and not part of the core


## Documentation roadmap

