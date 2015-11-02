#### 1) Ability to specify "application/json" and HttpTextResponse working with swagger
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

***Related issues:***
* https://github.com/advantageous/qbit/issues/517
* https://github.com/advantageous/qbit/issues/518
* https://github.com/advantageous/qbit/issues/474

#### 2) Bug fix Scala integration
QBit now ignores Scala generated methods.
[Issue](https://github.com/advantageous/qbit/issues/516)

#### 3) Support @GET, @DELETE, @HEAD, @POST, @PUT 

Support `@GET`, `@DELETE`, `@HEAD`, `@POST`, `@PUT` annotation in addition to `@RequestMapping`.

The new annotations works like `@RequestMapping` except they default to the corresponding HTTP methods by default. 

[Issue](https://github.com/advantageous/qbit/issues/520)

#### 3) If batching is set to 1, create a no batch queue

We created a new queue sender that does not do batching.
This way if batching is set to 1 on the `QueueBuilder`, QBit create a no batch queue so that we are not creating arrays and keeping the GC busy.

[Issue](https://github.com/advantageous/qbit/issues/521)

#### 4) Add support to make a blocking call to a non-blocking interface via a blocking get/Future operation


Let's say you have an service as follows:

```java
    interface Foo {
        void getValue(Callback<Boolean> callback);
    }

    static class FooService implements Foo {

        @Override
        public void getValue(Callback<Boolean> callback) {
            callback.accept(true);
        }
    }

```


```java

        serviceQueue = ServiceBuilder.serviceBuilder().setServiceObject(new FooService()).buildAndStartAll();
        foo = serviceQueue.createProxy(Foo.class);
```

The call is async but for a test or some other reason, you want to call it and get an immediate result (QBit goes out of its way to make everything async, but sometimes especially for testing, you want to make a synchronous call).


Now you can!

```java
        final AsyncFutureCallback<Boolean> callback = AsyncFutureBuilder
                .asyncFutureBuilder().setSupportLatch(true).build(Boolean.class);

        foo.getValue(callback);

        ServiceProxyUtils.flushServiceProxy(foo);

        final Boolean result = callback.get();

        assertTrue(result);

```

[Issue](https://github.com/advantageous/qbit/issues/513)
