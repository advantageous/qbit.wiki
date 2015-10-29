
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
