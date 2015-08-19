The HTTP server allows you to pass a predicate.

```java
setShouldContinueHttpRequest(Predicate<HttpRequest> predicate) 
Predicate<HttpRequest> predicate.
```
The predicate allows for things like security interception.
Look for an auth header.
Reject request if auth header is not in place.


Predicates are nest-able.