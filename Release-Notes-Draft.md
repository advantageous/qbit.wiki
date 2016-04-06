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
* [589 JSON list serialization was not working with nulls in list propertly](https://github.com/advantageous/qbit/issues/589)
* [587 implement form params as part of http request](https://github.com/advantageous/qbit/issues/587)
