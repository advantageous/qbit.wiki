The HTTP server allows you to pass a predicate.

```java
setShouldContinueHttpRequest(Predicate<HttpRequest> predicate) 
Predicate<HttpRequest> predicate.
```
The predicate allows for things like security interception.
Look for an auth header.
Reject request if auth header is not in place.


Predicates are nest-able.

To support this, we added `addShouldContinueHttpRequestPredicate(final Predicate<HttpRequest> predicate)` to the HttpServerBuilder.

The HttpServerBuilder will keep a list of predicates, and register them with the HttpServer when it builds the http server.

You can add your own predicates or replace the default predicate mechanism.

#### HttpServerBuilder
```java
    private RequestContinuePredicate requestContinuePredicate = null;

    public RequestContinuePredicate getRequestContinuePredicate() {
        if (requestContinuePredicate == null) {
            requestContinuePredicate = new RequestContinuePredicate();
        }
        return requestContinuePredicate;
    }

    public HttpServerBuilder setRequestContinuePredicate(final RequestContinuePredicate requestContinuePredicate) {
        this.requestContinuePredicate = requestContinuePredicate;
        return this;
    }

    public HttpServerBuilder addShouldContinueHttpRequestPredicate(final Predicate<HttpRequest> predicate) {
        getRequestContinuePredicate().add(predicate);
        return this;
    }



public class RequestContinuePredicate implements Predicate<HttpRequest>{

    private final CopyOnWriteArrayList <Predicate<HttpRequest>> predicates = new CopyOnWriteArrayList<>();

    public RequestContinuePredicate add(Predicate<HttpRequest> predicate) {
        predicates.add(predicate);
        return this;
    }

    @Override
    public boolean test(final HttpRequest httpRequest) {
        boolean shouldContinue;

        for (Predicate<HttpRequest> shouldContinuePredicate : predicates) {
            shouldContinue = shouldContinuePredicate.test(httpRequest);
            if (!shouldContinue) {
                return false;
            }
        }
        return true;
    }
}
``` 

We added a bunch of unit tests to make sure this actually works. :)



