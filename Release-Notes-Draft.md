The current release notes for the current build can be found under [releases](https://github.com/advantageous/qbit/releases) and there are 27 public releases in the maven repo.

## Added support for Reakt in QBit 1
* [Issue 663](https://github.com/advantageous/qbit/issues/663)

We added ability to convert to Reakt promises and Reakt Callbacks.

#### Using Promise for success
```java

import io.advantageous.qbit.reactive.Callback;
import io.advantageous.reakt.promise.Promise;
import static io.advantageous.qbit.reakt.Reakt.convertPromise;
import static io.advantageous.reakt.promise.Promise.promise;
...

        final AtomicReference<Employee> ref = new AtomicReference<>();
        final Promise<Employee> promise = promise();

        /* Set then callback in promise. */
        promise.then(ref::set);

        /* Convert promise to callback and then call the callback. */
        final Callback<Employee> employeeCallback = convertPromise(promise);
        employeeCallback.returnThis(new Employee("Rick"));
``` 


#### Using Promise for failure
```java

        /** Set up success callback and failure callback. */
        promise.then(ref::set)
               .catchError(error::set);

        /** Convert promise to callback and then call the callback with error. */
        final Callback<Employee> employeeCallback = convertPromise(promise);
        employeeCallback.onError(new IllegalStateException());
```