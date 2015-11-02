QBit now support specifying the contentType. The default contentType is "application/json".

```java

    @RequestMapping(value = "/hello8", contentType = "application/xml", code = HttpStatus.CREATED)
    public void hello8(final Callback<HttpTextResponse> callback) {

        final HttpTextResponse response = HttpResponseBuilder
                .httpResponseBuilder()
                .setBody("<xml><hi>hello world</hi></xml>")
                .setCode(201).buildTextResponse();
        callback.returnThis(response);
    }
```

Swagger meta data generation now works with `HttpTextResponse` and `HttpBinaryResponse`.
However if you use `HttpTextResponse` or `HttpBinaryResponse` there is no way to 
specify a response schema so generating clients might be suspect. 

