
#### Support for non-JSON bodies from REST end-points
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

#### Added HttpProxy support
You can proxy backend services from a single endpoint. 
This also allows you to do actions before sending the request, and to not forward the request based on a Predicate.

[Issue](https://github.com/advantageous/qbit/issues/500)
[Docs](https://github.com/advantageous/qbit/wiki/%5BZ-Doc%5D-Http-Proxy-example-and-lib)
[Code] (https://github.com/advantageous/qbit/tree/master/qbit/core/src/main/java/io/advantageous/qbit/proxy)

