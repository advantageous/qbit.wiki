There were a lot of features added that users asked for (some a long time ago).

As we touch things to add JSend, we found easy ways to add some features users have been asking for.

There is also some docs for JMS support, Kafka support, DNS Service Discovery, sending back HTTP response codes other than 200, and 202, sending error response codes other than 500, service discovery aware web socket proxies, kv store/ kv cache support for Redis (async), improvements in speed for services with just a few clients (QBit was built for high-volume so we had to add some things to make it faster for low volume), and more.


#### 1) Support for non-JSON bodies from REST end-points
Added support for String and byte[] to be passed without JSON parsing.

[Issue](https://github.com/advantageous/qbit/issues/506).
[Docs](https://github.com/advantageous/qbit/wiki) Added to wiki main.


```java

    @RequestMapping(value = "/body/bytes", method = RequestMethod.POST)
    public boolean bodyPostBytes( byte[] body) {
        String string = new String(body, StandardCharsets.UTF_8);
        return string.equals("foo");
    }

    @RequestMapping(value = "/body/string", method = RequestMethod.POST)
    public boolean bodyPostString(String body) {
        return body.equals("foo");
    }
```

If the Content-Type of the request is `null` or is `application/json` then we will parse the body as JSON.
If the Content-Type is set and is not `application/json` then we will pass the raw String or raw bytes. This allows you to handle non-JSON content from REST. It does not do any auto-conversion. You will get the raw bytes or raw UTF-8 string. 

```java

    @Test
    public void testNoJSONParseWithBytes() {

        final HttpTextResponse httpResponse = httpServerSimulator.sendRequest(
                httpRequestBuilder.setUri("/es/body/bytes")
                        .setMethodPost().setContentType("foo")
                        .setBody("foo")
                        .build()
        );
        assertEquals(200, httpResponse.code());
        assertEquals("true", httpResponse.body());
    }


    @Test
    public void testNoJSONParseWithString() {

        final HttpTextResponse httpResponse = httpServerSimulator.sendRequest(
                httpRequestBuilder.setUri("/es/body/string")
                        .setMethodPost().setContentType("foo")
                        .setBody("foo")
                        .build()
        );

        assertEquals(200, httpResponse.code());
        assertEquals("true", httpResponse.body());

    }
```

#### 2) Added HttpProxy support
You can proxy backend services from a single endpoint. 
This also allows you to do actions before sending the request, and to not forward the request based on a Predicate.

[Issue](https://github.com/advantageous/qbit/issues/500)
[Docs](https://github.com/advantageous/qbit/wiki/%5BZ-Doc%5D-Http-Proxy-example-and-lib)
[Code] (https://github.com/advantageous/qbit/tree/master/qbit/core/src/main/java/io/advantageous/qbit/proxy)


#### 3) Added ability to return different response codes for success

By default QBit sends a 200 (OK) for a non-void call (a call that has a return or a `Callback`).
If the REST operation has no return or no callback then QBit sends a 202 (Accepted).
There may be times when you want to send a 201 (Created) or some other code that is not an Exception. 
You can do that by setting `code` on `@RequestMapping`. By default the code is -1 which means use the default behavior.


[Issue](https://github.com/advantageous/qbit/issues/494)
[Docs](https://github.com/advantageous/qbit/wiki) Added to wiki main.
```java
  @RequestMapping(value = "/helloj7", code = 221)
    public void helloJSend7(Callback<JSendResponse<List<String>>> callback) {
        callback.returnThis(JSendResponseBuilder.jSendResponseBuilder(Lists.list(
                "hello " + System.currentTimeMillis())).build());
    }
```

#### 4) Working with non JSON responses


[Issue](https://github.com/advantageous/qbit/issues/500)
[Docs](https://github.com/advantageous/qbit/wiki) Added to wiki main.


You do not have to return JSON form rest calls.
You can return any binary or any text.

#### 4.1) Returning non JSON from REST call
```java
      @RequestMapping(method = RequestMethod.GET)
        public void ping2(Callback<HttpTextResponse> callback) {

            callback.returnThis(HttpResponseBuilder.httpResponseBuilder()
                    .setBody("hello mom").setContentType("mom")
                    .setCode(777)
                    .buildTextResponse());
        }
```


#### 4.2) Returning binary from REST call
```java
      @RequestMapping(method = RequestMethod.GET)
        public void ping2(Callback<HttpBinaryResponse> callback) {

            callback.returnThis(HttpResponseBuilder.httpResponseBuilder()
                    .setBody("hello mom").setContentType("mom")
                    .setCode(777)
                    .buildBinaryResponse());
        }
```

#### 5) Create websocket service client that is ServiceDiscovery aware


#### ServiceDiscovery-aware websocket service client
```java
        final Client client = clientBuilder
                .setServiceDiscovery(serviceDiscovery, "echo")
                .setUri("/echo").setProtocolBatchSize(20).build()
                 .startClient();

        final EchoAsync echoClient = client.createProxy(EchoAsync.class, "echo");
```

Currently the `clientBuilder` will load all service endpoints that are registered under the service name,
and randomly pick one. 

In the future we can RoundRobin calls or shard calls to websocket service and/or provide auto fail over if the connection is closed. We do this for the event bus that uses service discovery but it is not baked into WebSocket based client stubs yet.

[Issue](https://github.com/advantageous/qbit/issues/499).

#### For comparison here is a non-ServiceDiscovery version.
```java

        final ClientBuilder clientBuilder = ClientBuilder.clientBuilder();
        final Client client = clientBuilder.setHost("localhost")
                .setPort(8080).setUri("/echo")
                .build().startClient();

        final EchoAsync echoClient = client.createProxy(EchoAsync.class, "echo");

```

Recall `ServiceDiscovery` includes [Consul](https://consul.io/) based, watching JSON files on disk, and DNS SVR records. It is easy to write your own service discovery as well and plug it into QBit.

#### 6) JSend support for serialization and swagger

We started to add [JSend](https://labs.omniti.com/labs/jsend) support. 
The JSend is supported for marshaling JSend objects, and via our Swagger support.

```java

@RequestMapping("/hw")
public class HelloWorldJSend {

    public static class Hello {
        final String hello;

        public Hello(String hello) {
            this.hello = hello;
        }
    }

    @RequestMapping("/hello")
    public String hello() {
        return "hello " + System.currentTimeMillis();
    }



    @RequestMapping("/helloj")
    public JSendResponse<String> helloJSend() {

        return JSendResponseBuilder.jSendResponseBuilder("hello " + System.currentTimeMillis()).build();
    }


    @RequestMapping("/helloj2")
    public JSendResponse<Hello> helloJSend2() {

        return JSendResponseBuilder.jSendResponseBuilder(new Hello("hello " + System.currentTimeMillis())).build();
    }


    @RequestMapping("/helloj3")
    public JSendResponse<List<String>> helloJSend3() {

        return JSendResponseBuilder.jSendResponseBuilder(Lists.list("hello " + System.currentTimeMillis())).build();
    }


    @RequestMapping("/helloj4")
    public JSendResponse<List<Hello>> helloJSend4() {

        return JSendResponseBuilder.jSendResponseBuilder(Lists.list(new Hello("hello " + System.currentTimeMillis()))).build();
    }


    @RequestMapping("/helloj5")
    public void helloJSend5(Callback<JSendResponse<List<Hello>>> callback) {

        callback.returnThis(JSendResponseBuilder.jSendResponseBuilder(Lists.list(new Hello("hello " + System.currentTimeMillis()))).build());
    }

    @RequestMapping("/helloj6")
    public void helloJSend6(Callback<JSendResponse<List<String>>> callback) {
        callback.returnThis(JSendResponseBuilder.jSendResponseBuilder(Lists.list(
                "hello " + System.currentTimeMillis())).build());
    }


    @RequestMapping(value = "/helloj7", code = 221)
    public void helloJSend7(Callback<JSendResponse<List<String>>> callback) {
        callback.returnThis(JSendResponseBuilder.jSendResponseBuilder(Lists.list(
                "hello " + System.currentTimeMillis())).build());
    }
```

Hitting the above

```
# String respnose
curl http://localhost:8080/hw/hello | jq .
"hello 1446088919561"

# JSend wrapping a a string
$ curl http://localhost:8080/hw/helloj | jq .
{
  "data": "hello 1446088988074",
  "status": "success"
}

#JSend wrapping a domain Object Hello
$ curl http://localhost:8080/hw/helloj2 | jq .
{
  "data": {
    "hello": "hello 1446089041902"
  },
  "status": "success"
}

#JSend wrapping a list of domain objects
$ curl http://localhost:8080/hw/helloj5 | jq .
{
  "data": [
    {
      "hello": "hello 1446089152089"
    }
  ],
  "status": "success"
}

```

Use [jq](https://stedolan.github.io/jq/) to get pretty print JSON from QBit.

In this example we setup the admin interface as well so we can query swagger gen.

#### Starting up admin
```java
    public static void main(final String... args) {
        final ManagedServiceBuilder managedServiceBuilder =
                ManagedServiceBuilder.managedServiceBuilder().setRootURI("/");

        /* Start the service. */
        managedServiceBuilder.addEndpointService(new HelloWorldJSend())
                .getEndpointServerBuilder()
                .build().startServer();

        /* Start the admin builder which exposes health end-points and meta data. */
        managedServiceBuilder.getAdminBuilder().build().startServer();

        System.out.println("Servers started");

        managedServiceBuilder.getSystemManager().waitForShutdown();


    }

```

#### Showing swagger support for JSend

```javascript
$ curl http://localhost:7777/__admin/meta/ | jq .

{
  "swagger": "2.0",
  "info": {
    "title": "application title goes here",
    "description": "Description not set",
    "contact": {
      "name": "ContactName not set",
      "url": "Contact URL not set",
      "email": "no.contact.email@set.me.please.com"
    },
    "version": "0.1-NOT-SET",
    "license": {
      "name": "licenseName not set",
      "url": "http://www.license.url.com/not/set/"
    }
  },
  "host": "localhost:8080",
  "basePath": "/",
  "schemes": [
    "http",
    "https",
    "wss",
    "ws"
  ],
  "consumes": [
    "application/json"
  ],
  "definitions": {
    "jsend-array-String": {
      "properties": {
        "data": {
          "type": "string"
        },
        "status": {
          "type": "string",
          "description": "Status of return, this can be 'success', 'fail' or 'error'"
        }
      },
      "description": "jsend standard response"
    },
    "Hello": {
      "properties": {
        "hello": {
          "type": "string"
        }
      }
    },
    "jsend-Hello": {
      "properties": {
        "data": {
          "$ref": "#/definitions/Hello"
        },
        "status": {
          "type": "string",
          "description": "Status of return, this can be 'success', 'fail' or 'error'"
        }
      },
      "description": "jsend standard response"
    },
    "jsend-String": {
      "properties": {
        "data": {
          "type": "string"
        },
        "status": {
          "type": "string",
          "description": "Status of return, this can be 'success', 'fail' or 'error'"
        }
      },
      "description": "jsend standard response"
    },
    "jsend-array-Hello": {
      "properties": {
        "data": {
          "type": "array",
          "items": {
            "$ref": "#/definitions/Hello"
          }
        },
        "status": {
          "type": "string",
          "description": "Status of return, this can be 'success', 'fail' or 'error'"
        }
      },
      "description": "jsend standard response"
    }
  },
  "produces": [
    "application/json"
  ],
  "paths": {
    "/hw/helloj7": {
      "get": {
        "operationId": "helloJSend7",
        "summary": "no summary",
        "description": "no description",
        "produces": [
          "application/json"
        ],
        "responses": {
          "221": {
            "description": "no return description",
            "schema": {
              "$ref": "#/definitions/jsend-array-String"
            }
          }
        }
      }
    },
    "/hw/helloj6": {
      "get": {
        "operationId": "helloJSend6",
        "summary": "no summary",
        "description": "no description",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "no return description",
            "schema": {
              "$ref": "#/definitions/jsend-array-String"
            }
          }
        }
      }
    },
    "/hw/helloj5": {
      "get": {
        "operationId": "helloJSend5",
        "summary": "no summary",
        "description": "no description",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "no return description",
            "schema": {
              "$ref": "#/definitions/jsend-array-Hello"
            }
          }
        }
      }
    },
    "/hw/helloj4": {
      "get": {
        "operationId": "helloJSend4",
        "summary": "no summary",
        "description": "no description",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "no return description",
            "schema": {
              "$ref": "#/definitions/jsend-array-Hello"
            }
          }
        }
      }
    },
    "/hw/helloj3": {
      "get": {
        "operationId": "helloJSend3",
        "summary": "no summary",
        "description": "no description",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "no return description",
            "schema": {
              "$ref": "#/definitions/jsend-array-String"
            }
          }
        }
      }
    },
    "/hw/helloj2": {
      "get": {
        "operationId": "helloJSend2",
        "summary": "no summary",
        "description": "no description",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "no return description",
            "schema": {
              "$ref": "#/definitions/jsend-Hello"
            }
          }
        }
      }
    },
    "/hw/helloj": {
      "get": {
        "operationId": "helloJSend",
        "summary": "no summary",
        "description": "no description",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "no return description",
            "schema": {
              "$ref": "#/definitions/jsend-String"
            }
          }
        }
      }
    },
    "/hw/hello": {
      "get": {
        "operationId": "hello",
        "summary": "no summary",
        "description": "no description",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "no return description",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    }
  }
}

```

To learn more about swagger see [swagger](http://swagger.io/).

More work is needed to support JSend error and failures.

[Issue 492](https://github.com/advantageous/qbit/issues/492),
[Issue 491](https://github.com/advantageous/qbit/issues/491)

[Example](https://github.com/advantageous/qbit/blob/master/examples/standalone/src/main/java/io/advantageous/qbit/example/jsend/HelloWorldJSend.java)

[JSend Code](https://github.com/advantageous/qbit/tree/master/qbit/core/src/main/java/io/advantageous/qbit/jsend)



#### 7) Add kv store / cache support part of core


[KVStore code](https://github.com/advantageous/qbit/tree/master/qbit/core/src/main/java/io/advantageous/qbit/kvstore)

[Redis KVStore implementation](https://github.com/advantageous/qbit/tree/master/qbit/redis/src/main/java/io/advantageous/qbit/kvstore)

[Documentation Design](https://github.com/advantageous/qbit/wiki/%5BZ-Design-Doc%5D-Cache-API)

```java

        final KeyValueStoreService<Todo> todoKVStoreInternal = JsonKeyValueStoreServiceBuilder
                .jsonKeyValueStoreServiceBuilder()
                .setLowLevelKeyValueStoreService(keyValueStore)
                .buildKeyValueStore(Todo.class);

        todoKVStore.putWithConfirmation(callback, 
                "testPutWithConfirmationWrapped", new Todo(value));
        
```

#### 8) Custom exception error codes

You can use `HttpStatusCodeException` to send custom HTTP error codes and to wrap exceptions. 

#### Custom http error code exceptions
```java
    @RequestMapping("/echo3")
    public String echoException() {
        throw new HttpStatusCodeException(700, "Ouch!");

    }

    @RequestMapping("/echo4")
    public void echoException2(final Callback<String> callback) {
        callback.onError(HttpStatusCodeException.httpError(900, "Ouch!!"));
    }

    @RequestMapping("/echo5")
    public void echoException3(final Callback<String> callback) {

        try {

            throw new IllegalStateException("Shoot!!");
        }catch (Exception ex) {
            callback.onError(HttpStatusCodeException.httpError(666, ex.getMessage(), ex));

        }
    }
```

#### 10) Improved speed for HTTP Rest services that have only a few client

QBit was originally written for high-end, high-traffic, high-volume services.
It needed to be tuned to work with just a few clients as well as high-end.

[Issue](https://github.com/advantageous/qbit/issues/454)

#### 11) Bug fixes

* [Issue DELETE is allowed to have a body but QBit does not support it](https://github.com/advantageous/qbit/issues/477)
* [Issue with Vertx 3 integration](https://github.com/advantageous/qbit/issues/450)
* [Issue with Spring AOP and QBit on the same project](https://github.com/advantageous/qbit/issues/488)
* [Refactoring core Queue lib caused an issue with CPU which was fixed](https://github.com/advantageous/qbit/issues/483)
* [defaultValue not working for @RequestParam](https://github.com/advantageous/qbit/issues/435)
* [RequestParam optional not working](https://github.com/advantageous/qbit/issues/437)
* [Default port not getting set for ManageServiceBuilder](https://github.com/advantageous/qbit/issues/438)
* [Fixed issue with wrong exception getting sent for Callback handler and improved exception handling output overall](https://github.com/advantageous/qbit/issues/443)

There were quite a few potential issue that end up not being issue, but we wrote better test cases to prove (if only to ourselves) that these were not issues.



#### 12) Created JMS (and Kafka support) support so JMS looks like regular QBit queue

[Issue](https://github.com/advantageous/qbit/issues/445),
[Documentation](https://github.com/advantageous/qbit/wiki/%5BZ-Docs%5D-JMS-Support-in-QBit-JMSService,-JmsServiceBuilder,-JmsTextQueue,-JmsTextReceiveQueue,-JsonQueue,-EventBusQueueAdapter),[Code JMS](https://github.com/advantageous/qbit/tree/master/qbit/jms/src)


#### 13) Added DNS based ServiceDiscovery support

[Docs Notes](https://github.com/advantageous/qbit/wiki/%5BZ-Design-Doc%5D-DNS-based-service-discovery-and-implementation-notes)

#### 14) Improved body and param error handling with correct HTTP code

[Change QBit REST to send 400 instead of 404 if parameters are missing](https://github.com/advantageous/qbit/issues/472)

We were sending a 404 if any params (header, path, request param) or the body was missing.
Now we send the correct error code which is 400 (badly formed request). 


#### 15) Swagger support now supports Maps

Our swagger support supported Lists of domain objects but not List of Strings or List of ints. It does now. Our swagger support did not support Maps. It was sort of there but not all the way there. It does now. It was working for 95% of the swagger cases and now it is more like 98%. 

A good example of this and a good example of a snake eating its own tail is our Admin interface.

```java


/**
 * Health system is used to provide information about the microserivce for health,
 * JVM parameters for debugging, system properties, info about the OS and Swagger
 * meta data for API gateway documents and client generation. 
 */
@RequestMapping("/__admin")
public class Admin {


    /** Health service. Admin provides a facade to the health service. */
    private final HealthServiceAsync healthService;


    /**
     * End point that describes the admin.
     */
    private final ServiceEndpointInfo adminServiceEndpoint;


    /**
     * End point that describes the services.
     */
    private final ServiceEndpointInfo serviceEndpointInfo;


    private final Logger logger = LoggerFactory.getLogger(Admin.class);

    /**
     * Admin uses the reactor to manage callbacks and periodic jobs.
     */
    private final Reactor reactor;


    /**
     * Memory JMX bean to query JVM state.
     */
    private final MemoryMXBean memoryMXBean;

    /**
     * OS JMX bean to query OS info.
     */
    private final OperatingSystemMXBean operatingSystemMXBean;

    /**
     * Thread JMX bean to query # of threads.
     */
    private final ThreadMXBean threadMXBean;

    /**
     * Runtime JMX bean to query info about JVM version.
     */
    private final RuntimeMXBean runtimeMXBean;


    /**
     * List of blacklisted words that we do not allow when we query the env variables and system properties.
     */
    private final  List<String> blackListForSystemProperties;


    /**
     * Construct the admin
     * @param healthService health service
     * @param adminContextMetaBuilder meta data support for the Admin itself.
     * @param contextMetaBuilder meta data support
     * @param adminJobs list of periodic admin jobs
     * @param reactor reactor
     * @param blackListForSystemProperties black list for env variables and system properties we don't want queried.
     */
    public Admin(final HealthServiceAsync healthService,
                 final ContextMetaBuilder contextMetaBuilder,
                 final ContextMetaBuilder adminContextMetaBuilder,
                 final List<AdminJob> adminJobs,
                 final Reactor reactor,
                 final List<String> blackListForSystemProperties) {

        this.reactor = reactor;
        for (AdminJob adminJob : adminJobs) {
            reactor.addRepeatingTask(adminJob.every(), adminJob.timeUnit(),
                    adminJob.runnable());
        }

        this.serviceEndpointInfo = createServiceEndpointInfo(contextMetaBuilder);
        this.adminServiceEndpoint = createServiceEndpointInfo(adminContextMetaBuilder);
        this.healthService = healthService;

        memoryMXBean = ManagementFactory.getMemoryMXBean();
        operatingSystemMXBean = ManagementFactory.getOperatingSystemMXBean();
        threadMXBean = ManagementFactory.getThreadMXBean();
        runtimeMXBean = ManagementFactory.getRuntimeMXBean();
        this.blackListForSystemProperties = blackListForSystemProperties;

    }

    private ServiceEndpointInfo createServiceEndpointInfo(final ContextMetaBuilder contextMetaBuilder) {


        final ContextMeta context = contextMetaBuilder.build();
        final MetaTransformerFromQbitMetaToSwagger metaToSwagger =
                new MetaTransformerFromQbitMetaToSwagger();

        ServiceEndpointInfo serviceEndpointInfo;

        try {
            serviceEndpointInfo = metaToSwagger.serviceEndpointInfo(context);
        } catch (Exception ex) {
            serviceEndpointInfo = null;
            logger.warn("Unable to handle initialize swagger meta-data. The admin will still start.", ex);
        }
        return serviceEndpointInfo;
    }



    /**
     * Run a gc if possible.
     * @return true if no exceptions
     */
    @RequestMapping(value = "/suggest-gc", summary = "run a gc if possible",
            description = "Run a System.gc().",
            returnDescription = "if run and there were no exceptions, returns true"
    )
    public boolean suggestGC() {
        System.gc();
        return true;
    }

    /**
     * Read annotation.
     * @return swagger meta data
     */
    @RequestMapping(value = "/meta/", summary = "swagger meta data about this service",
                    description = "Swagger meta data. Swagger is used to generate " +
                            "documents and clients.",
                    returnDescription = "returns Swagger 2.0 JSON meta data."
                    )
    public ServiceEndpointInfo getServiceEndpointInfo() {

        return serviceEndpointInfo;
    }


    /**
     * Read annotation.
     * @return swagger meta data for admin
     */
    @RequestMapping(value = "/admin-meta/", summary = "swagger meta data about the admin services",
            description = "Swagger admin meta data for the admin itself. Swagger is used to generate " +
                    "documents and clients.",
            returnDescription = "returns Swagger 2.0 JSON meta data."
    )
    public ServiceEndpointInfo getAdminServiceEndpoint() {

        return adminServiceEndpoint;
    }


    /**
     *
     * Read annotation.
     * @param callback callback
     */
    @RequestMapping(value = "/ok",
            summary = "simple health check",
            description = "Health check. This returns true if all nodes (service actors) are healthy",
            returnDescription = "true if all nodes are healthy, false if all nodes are not healthy")
    public void ok(final Callback<Boolean> callback) {

        healthService.ok(callback::accept);
        healthService.clientProxyFlush();
    }



    /**
     * Checks to see if the key is black listed
     * @param key key
     * @return true if blacklisted
     */
    private final boolean isBlackListed(final String key){
        return blackListForSystemProperties.stream()
                .anyMatch(blackListedWord -> key.toUpperCase()
                        .contains(blackListedWord.toUpperCase()));
    }


    @RequestMapping(value = "/system/property/",
            summary = "",
            description = "",
            returnDescription = "")
    public Map<String, String> getSystemProperties() {
        Map<String, String> propertyMap = new LinkedHashMap<>(System.getProperties().size());

        System.getProperties().entrySet().stream()
                .filter(entry -> !isBlackListed((String) entry.getKey()))
                .forEach(
                        entry -> propertyMap.put(entry.getKey().toString(), entry.getValue().toString()));
        return propertyMap;
    }


    @RequestMapping(value = "/system/property",
            summary = "",
            description = "",
            returnDescription = "")
    public String getSystemProperty(@RequestParam(value = "p", required = true) final String propertyName) {

        if (!isBlackListed(propertyName)) {
            return System.getProperties().getProperty(propertyName);
        } else {
            return "***********";
        }
    }



    @RequestMapping(value = "/env/variable/",
            summary = "",
            description = "",
            returnDescription = "")
    public Map<String, String> getEnvironmentVariables() {

        final Map<String, String> envMap = new LinkedHashMap<>(System.getenv().size());
        System.getenv().entrySet().stream()
                .filter(entry->!isBlackListed(entry.getKey()))
                .forEach(entry->envMap.put(entry.getKey(), entry.getValue()));

        return envMap;
    }

    @RequestMapping(value = "/env/variable",
            summary = "",
            description = "",
            returnDescription = "")
    public String getEnvironmentVariable(@RequestParam(value = "v", required = true)
                                             final String variableName) {

        if (!isBlackListed(variableName)) {
            return System.getenv(variableName);

        } else {
            return "***********";
        }
    }

    @RequestMapping(value = "/available-processors",
            summary = "Available Processors",
            description = "This value may change during a particular invocation of the virtual" +
                    " machine.  Applications that are sensitive to the number of available" +
                    " processors should therefore occasionally poll this property and adjust" +
                    " their resource usage appropriately.",
            returnDescription = "the maximum number of processors available to the virtual" +
                    "machine; never smaller than one")
    public int getAvailableProcessors() {
        return Runtime.getRuntime().availableProcessors();
    }


    @RequestMapping(value = "/memory/free",
            summary = "Free Memory",
            description = "The amount of free memory in the Java Virtual Machine." +
                    "Calling the `gc` method may result in increasing the value returned" +
                    "by `freeMemory`.",
            returnDescription = "Returns the amount of free memory in the Java Virtual Machine.")
    public long getFreeMemory() {
        return Runtime.getRuntime().freeMemory();
    }


    @RequestMapping(value = "/memory/total",
            summary = "Total Memory",
            description = "Total Memory",
            returnDescription = "Total Memory")
    public long getTotalMemory() {
        return Runtime.getRuntime().totalMemory();
    }


    @RequestMapping(value = "/memory/max",
            summary = "Max Memory",
            description = "Max Memory",
            returnDescription = "Max Memory")
    public long getMaxMemory() {
        return Runtime.getRuntime().maxMemory();
    }

    @RequestMapping(value = "/memory/heap/usage",
            summary = "Heap Usage",
            description = "Heap Usage",
            returnDescription = "Heap Usage")
    public long getMemoryHeapUsage() {

        return memoryMXBean.getHeapMemoryUsage().getUsed();
    }

    @RequestMapping(value = "/memory/non-heap/usage",
            summary = "Non-heap Usage",
            description = "Non-heap Usage",
            returnDescription = "Non-heap Usage")
    public long getMemoryNonHeapUsage() {
        return memoryMXBean.getNonHeapMemoryUsage().getUsed();
    }


    @RequestMapping(value = "/thread/count",
            summary = "Thread count",
            description = "Thread count",
            returnDescription = "Thread count")
    public int getThreadCount() {
        return threadMXBean.getThreadCount();
    }


    @RequestMapping(value = "/os/load-average",
            summary = "OS load average for last minute",
            description = "The system load average is the sum of the number of runnable entities" +
                    " queued to the {@linkplain #getAvailableProcessors available processors}" +
                    " and the number of runnable entities running on the available processors" +
                    " averaged over a period of time." +
                    " The way in which the load average is calculated is operating system" +
                    " specific but is typically a damped time-dependent average.",
            returnDescription = "Returns the system load average for the last minute.")
    public double getSystemLoadAverage() {
        return operatingSystemMXBean.getSystemLoadAverage();
    }


    @RequestMapping(value = "/os/name",
            summary = "OS Name",
            description = "The operating system name",
            returnDescription = "Returns the operating system name")
    public String getOSName() {
        return operatingSystemMXBean.getName();
    }

    @RequestMapping(value = "/os/arch",
            summary = "OS Architecture",
            description = "OS Architecture",
            returnDescription = "OS Architecture")
    public String getOSArch() {
        return operatingSystemMXBean.getArch();
    }


    @RequestMapping(value = "/os/version",
            summary = "OS Version",
            description = "OS Version",
            returnDescription = "OS Version")
    public String getOSVersion() {
        return operatingSystemMXBean.getVersion();
    }


    @RequestMapping(value = "/runtime/classpath",
            summary = "Classpath",
            description = "The classpath of the JVM that is running",
            returnDescription = "Classpath")
    public String getClassPath() {
        return runtimeMXBean.getClassPath();
    }


    @RequestMapping(value = "/runtime/boot-classpath",
            summary = "Boot classpath",
            description = "Boot classpath",
            returnDescription = "Boot classpath")
    public String getBootClassPath() {
        return runtimeMXBean.getBootClassPath();
    }


    @RequestMapping(value = "/runtime/vm-version",
            summary = "JVM version",
            description = "JVM version",
            returnDescription = "JVM version")
    public String getVmVersion() {
        return runtimeMXBean.getVmVersion();
    }


    @RequestMapping(value = "/runtime/vm-vendor",
            summary = "JVM Vendor",
            description = "JVM Vendor",
            returnDescription = "JVM Vendor")
    public String getVmVendor() {
        return runtimeMXBean.getVmVendor();
    }


    @RequestMapping(value = "/runtime/lib-path",
            summary = "Runtime library path",
            description = "Runtime library path",
            returnDescription = "Runtime library path")
    public String getLibPath() {
        return runtimeMXBean.getLibraryPath();
    }


    @RequestMapping(value = "/runtime/spec-name",
            summary = "Spec name",
            description = "Specification of JVM name",
            returnDescription = "Spec name")
    public String getSpecName() {
        return runtimeMXBean.getSpecName();
    }



    @RequestMapping(value = "/runtime/spec-version",
            summary = "Spec version",
            description = "Spec version",
            returnDescription = "Spec version")
    public String getSpecVersion() {
        return runtimeMXBean.getSpecVersion();
    }

    @RequestMapping(value = "/runtime/spec-vendor",
            summary = "Spec vendor",
            description = "Spec vendor",
            returnDescription = "Spec vendor")
    public String getSpecVendor() {
        return runtimeMXBean.getSpecVendor();
    }


    @RequestMapping(value = "/healthy-nodes/",
            summary = "List of healthy nodes",
            description = "List of nodes that are healthy.",
            returnDescription = "List of healthy nodes")
    public void findAllHealthyNodes(final Callback<List<String>> callback) {

        healthService.findHealthyNodes(callback::accept);
        healthService.clientProxyFlush();
    }


    @RequestMapping(value = "/load-nodes/",
            summary = "Load all health info about all nodes",
            description = "Load all health info about all nodes",
            returnDescription = "list of healthy nodes")
    public void loadNodes(final Callback<List<NodeHealthStat>> callback) {
        healthService.loadNodes(callback);
        healthService.clientProxyFlush();
    }

    /**
     *
     * Read annotation.
     * @param callback callback
     */
    @RequestMapping(value = "/all-nodes/",
            summary = "Finds all nodes that have registered with health system",
            description = "Finds all service actors and endpoints that are registered with the health system." +
                    "Each node will periodically check in with the health system." +
                    "Nodes can mark themselves unhealthy or just fail to check in",
            returnDescription = "List of node names")
    public void findAllNodes(final Callback<List<String>> callback) {

        healthService.findAllNodes(callback::accept);
        healthService.clientProxyFlush();
    }


    @QueueCallback({QueueCallbackType.IDLE, QueueCallbackType.EMPTY,
    QueueCallbackType.LIMIT})
    public void process() {
        this.reactor.process();
    }


}
```

Now you can query our admin interface and get a swagger description of it which can be used to generate clients. 

#### Swagger of admin
```sh
{
  "swagger": "2.0",
  "info": {
    "title": "QBit Admin interface",
    "description": "QBit Admin interface, used to administrate and query status of QBit services",
    "contact": {
      "name": "ContactName not set",
      "url": "http://www.mammatustech.com/",
      "email": "no.contact.email@set.me.please.com"
    },
    "version": "0.9",
    "license": {
      "name": "licenseName not set",
      "url": "https://github.com/advantageous/qbit/blob/master/License"
    }
  },
  "host": "localhost:7777",
  "basePath": "/",
  "schemes": [
    "http",
    "https",
    "wss",
    "ws"
  ],
  "consumes": [
    "application/json"
  ],
  "definitions": {
    "NodeHealthStat": {
      "properties": {
        "name": {
          "type": "string"
        },
        "ttlInMS": {
          "type": "integer",
          "format": "int64"
        },
        "lastCheckIn": {
          "type": "integer",
          "format": "int64"
        },
        "reason": {
          "$ref": "#/definitions/HealthFailReason"
        },
        "status": {
          "$ref": "#/definitions/HealthStatus"
        }
      }
    },
    "ApiInfo": {
      "properties": {
        "title": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "termsOfService": {
          "type": "string"
        },
        "contact": {
          "$ref": "#/definitions/Contact"
        },
        "version": {
          "type": "string"
        },
        "license": {
          "$ref": "#/definitions/License"
        }
      }
    },
    "HealthFailReason": {
      "properties": {
        "name": {
          "type": "string"
        },
        "ordinal": {
          "type": "integer",
          "format": "int32"
        }
      }
    },
    "License": {
      "properties": {
        "name": {
          "type": "string"
        },
        "url": {
          "type": "string"
        }
      }
    },
    "HealthStatus": {
      "properties": {
        "name": {
          "type": "string"
        },
        "ordinal": {
          "type": "integer",
          "format": "int32"
        }
      }
    },
    "ServiceEndpointInfo": {
      "properties": {
        "swagger": {
          "type": "string"
        },
        "info": {
          "$ref": "#/definitions/ApiInfo"
        },
        "host": {
          "type": "string"
        },
        "basePath": {
          "type": "string"
        },
        "schemes": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "consumes": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "definitions": {
          "type": "object",
          "additionalProperties": {
            "$ref": "#/definitions/String"
          }
        },
        "produces": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "paths": {
          "type": "object",
          "additionalProperties": {
            "$ref": "#/definitions/String"
          }
        }
      }
    },
    "Contact": {
      "properties": {
        "name": {
          "type": "string"
        },
        "url": {
          "type": "string"
        },
        "email": {
          "type": "string"
        }
      }
    }
  },
  "produces": [
    "application/json"
  ],
  "paths": {
    "/__admin/os/load-average": {
      "get": {
        "operationId": "getSystemLoadAverage",
        "summary": "OS load average for last minute",
        "description": "The system load average is the sum of the number of runnable entities queued to the {@linkplain #getAvailableProcessors available processors} and the number of runnable entities running on the available processors averaged over a period of time. The way in which the load average is calculated is operating system specific but is typically a damped time-dependent average.",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Returns the system load average for the last minute.",
            "schema": {
              "type": "number",
              "format": "double"
            }
          }
        }
      }
    },
    "/__admin/memory/non-heap/usage": {
      "get": {
        "operationId": "getMemoryNonHeapUsage",
        "summary": "Non-heap Usage",
        "description": "Non-heap Usage",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Non-heap Usage",
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        }
      }
    },
    "/__admin/os/name": {
      "get": {
        "operationId": "getOSName",
        "summary": "OS Name",
        "description": "The operating system name",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Returns the operating system name",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/system/property": {
      "get": {
        "operationId": "getSystemProperty",
        "produces": [
          "application/json"
        ],
        "parameters": [
          {
            "name": "p",
            "in": "query",
            "description": "no description",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/suggest-gc": {
      "get": {
        "operationId": "suggestGC",
        "summary": "run a gc if possible",
        "description": "Run a System.gc().",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "if run and there were no exceptions, returns true",
            "schema": {
              "type": "boolean"
            }
          }
        }
      }
    },
    "/__admin/available-processors": {
      "get": {
        "operationId": "getAvailableProcessors",
        "summary": "Available Processors",
        "description": "This value may change during a particular invocation of the virtual machine.  Applications that are sensitive to the number of available processors should therefore occasionally poll this property and adjust their resource usage appropriately.",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "the maximum number of processors available to the virtualmachine; never smaller than one",
            "schema": {
              "type": "integer",
              "format": "int32"
            }
          }
        }
      }
    },
    "/__admin/memory/max": {
      "get": {
        "operationId": "getMaxMemory",
        "summary": "Max Memory",
        "description": "Max Memory",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Max Memory",
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        }
      }
    },
    "/__admin/runtime/boot-classpath": {
      "get": {
        "operationId": "getBootClassPath",
        "summary": "Boot classpath",
        "description": "Boot classpath",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Boot classpath",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/all-nodes/": {
      "get": {
        "operationId": "findAllNodes",
        "summary": "Finds all nodes that have registered with health system",
        "description": "Finds all service actors and endpoints that are registered with the health system.Each node will periodically check in with the health system.Nodes can mark themselves unhealthy or just fail to check in",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "List of node names",
            "schema": {
              "type": "array",
              "items": {
                "type": "string"
              }
            }
          }
        }
      }
    },
    "/__admin/runtime/vm-version": {
      "get": {
        "operationId": "getVmVersion",
        "summary": "JVM version",
        "description": "JVM version",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "JVM version",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/env/variable": {
      "get": {
        "operationId": "getEnvironmentVariable",
        "produces": [
          "application/json"
        ],
        "parameters": [
          {
            "name": "v",
            "in": "query",
            "description": "no description",
            "required": true,
            "type": "string"
          }
        ],
        "responses": {
          "200": {
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/process": {
      "get": {
        "operationId": "process",
        "summary": "no summary",
        "description": "no description",
        "responses": {
          "202": {
            "description": "returns success",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/load-nodes/": {
      "get": {
        "operationId": "loadNodes",
        "summary": "Load all health info about all nodes",
        "description": "Load all health info about all nodes",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "list of healthy nodes",
            "schema": {
              "type": "array",
              "items": {
                "$ref": "#/definitions/NodeHealthStat"
              }
            }
          }
        }
      }
    },
    "/__admin/runtime/classpath": {
      "get": {
        "operationId": "getClassPath",
        "summary": "Classpath",
        "description": "The classpath of the JVM that is running",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Classpath",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/system/property/": {
      "get": {
        "operationId": "getSystemProperties",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "schema": {
              "type": "object",
              "additionalProperties": {
                "type": "string"
              }
            }
          }
        }
      }
    },
    "/__admin/memory/total": {
      "get": {
        "operationId": "getTotalMemory",
        "summary": "Total Memory",
        "description": "Total Memory",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Total Memory",
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        }
      }
    },
    "/__admin/runtime/vm-vendor": {
      "get": {
        "operationId": "getVmVendor",
        "summary": "JVM Vendor",
        "description": "JVM Vendor",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "JVM Vendor",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/runtime/spec-vendor": {
      "get": {
        "operationId": "getSpecVendor",
        "summary": "Spec vendor",
        "description": "Spec vendor",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Spec vendor",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/runtime/spec-name": {
      "get": {
        "operationId": "getSpecName",
        "summary": "Spec name",
        "description": "Specification of JVM name",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Spec name",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/runtime/lib-path": {
      "get": {
        "operationId": "getLibPath",
        "summary": "Runtime library path",
        "description": "Runtime library path",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Runtime library path",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/admin-meta/": {
      "get": {
        "operationId": "getAdminServiceEndpoint",
        "summary": "swagger meta data about the admin services",
        "description": "Swagger admin meta data for the admin itself. Swagger is used to generate documents and clients.",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "returns Swagger 2.0 JSON meta data.",
            "schema": {
              "$ref": "#/definitions/ServiceEndpointInfo"
            }
          }
        }
      }
    },
    "/__admin/memory/free": {
      "get": {
        "operationId": "getFreeMemory",
        "summary": "Free Memory",
        "description": "The amount of free memory in the Java Virtual Machine.Calling the `gc` method may result in increasing the value returnedby `freeMemory`.",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Returns the amount of free memory in the Java Virtual Machine.",
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        }
      }
    },
    "/__admin/os/arch": {
      "get": {
        "operationId": "getOSArch",
        "summary": "OS Architecture",
        "description": "OS Architecture",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "OS Architecture",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/meta/": {
      "get": {
        "operationId": "getServiceEndpointInfo",
        "summary": "swagger meta data about this service",
        "description": "Swagger meta data. Swagger is used to generate documents and clients.",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "returns Swagger 2.0 JSON meta data.",
            "schema": {
              "$ref": "#/definitions/ServiceEndpointInfo"
            }
          }
        }
      }
    },
    "/__admin/env/variable/": {
      "get": {
        "operationId": "getEnvironmentVariables",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "schema": {
              "type": "object",
              "additionalProperties": {
                "type": "string"
              }
            }
          }
        }
      }
    },
    "/__admin/healthy-nodes/": {
      "get": {
        "operationId": "findAllHealthyNodes",
        "summary": "List of healthy nodes",
        "description": "List of nodes that are healthy.",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "List of healthy nodes",
            "schema": {
              "type": "array",
              "items": {
                "type": "string"
              }
            }
          }
        }
      }
    },
    "/__admin/memory/heap/usage": {
      "get": {
        "operationId": "getMemoryHeapUsage",
        "summary": "Heap Usage",
        "description": "Heap Usage",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Heap Usage",
            "schema": {
              "type": "integer",
              "format": "int64"
            }
          }
        }
      }
    },
    "/__admin/os/version": {
      "get": {
        "operationId": "getOSVersion",
        "summary": "OS Version",
        "description": "OS Version",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "OS Version",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    },
    "/__admin/thread/count": {
      "get": {
        "operationId": "getThreadCount",
        "summary": "Thread count",
        "description": "Thread count",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Thread count",
            "schema": {
              "type": "integer",
              "format": "int32"
            }
          }
        }
      }
    },
    "/__admin/ok": {
      "get": {
        "operationId": "ok",
        "summary": "simple health check",
        "description": "Health check. This returns true if all nodes (service actors) are healthy",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "true if all nodes are healthy, false if all nodes are not healthy",
            "schema": {
              "type": "boolean"
            }
          }
        }
      }
    },
    "/__admin/runtime/spec-version": {
      "get": {
        "operationId": "getSpecVersion",
        "summary": "Spec version",
        "description": "Spec version",
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "Spec version",
            "schema": {
              "type": "string"
            }
          }
        }
      }
    }
  }
}


```

