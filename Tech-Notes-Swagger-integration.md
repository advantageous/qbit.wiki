We are working on some swagger integration.
We are not there yet.
But we are working on it. 
The idea being that we can generate a JSON file that can be imported into Swagger UI and then generate clients for endpoints.


It is not done yet.


If you had a service like this:
```java
package io.advantageous.qbit.meta.swagger;

/*
 * Copyright (c) 2015. Rick Hightower, Geoff Chandler
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *  		http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 * QBit - The Microservice lib for Java : JSON, WebSocket, REST. Be The Web!
 */
import io.advantageous.qbit.annotation.HeaderParam;
import io.advantageous.qbit.annotation.PathVariable;
import io.advantageous.qbit.annotation.RequestMapping;
import io.advantageous.qbit.annotation.RequestParam;

import static io.advantageous.boon.core.Str.sputs;





@RequestMapping("/sample/service")
public class SampleService {


    @RequestMapping("/simple1/")
    public String simple1() {
        return "simple1";
    }


    @RequestMapping("/call1/foo/{arg4}/{2}")
    public String method1(@RequestParam("arg1") final String arg1,
                          @HeaderParam("arg2") final int arg2,
                          @PathVariable final float arg3,
                          @PathVariable("arg4") final double arg4) {


        return sputs(arg1, arg2, arg3, arg4);
    }


    //"/call2/{2}/{arg4}")
    public String method2(final String arg1,
                          final int arg2,
                          final float arg3,
                          final double arg4) {

        return sputs(arg1, arg2, arg3, arg4);
    }


    @RequestMapping("/simple2/path/")
    public String simple2(@RequestParam("arg1") final String arg1) {
        return "simple2";
    }


}


```

Then we can generate a swagger file as so.

```javascript
{
    "swagger": "2.0",
    "info": {
        "contact": {},
        "license": {}
    },
    "host": "localhost",
    "basePath": "/servicesEngineEngine",
    "schemes": [
        "http",
        "https",
        "wss",
        "ws"
    ],
    "consumes": [
        "application/json"
    ],
    "produces": [
        "application/json"
    ],
    "paths": {
        "/call1/foo/{arg4}/{2}": {
            "get": {
                "operationId": "method1",
                "produces": [
                    "application/json"
                ],
                "responses": {
                    "200": {}
                }
            }
        },
        "/simple2/path/": {
            "get": {
                "operationId": "simple2",
                "produces": [
                    "application/json"
                ],
                "responses": {
                    "200": {}
                }
            }
        },
        "/method2": {
            "get": {
                "operationId": "method2",
                "produces": [
                    "application/json"
                ],
                "responses": {
                    "200": {}
                }
            }
        },
        "/simple1/": {
            "get": {
                "operationId": "simple1",
                "produces": [
                    "application/json"
                ],
                "responses": {
                    "200": {}
                }
            }
        }
    }
}

```

We really just started but there are a few API tools we would like to produce. 
Swagger being just one.

QBit has its own meta that we use to convert to swagger. 


See the class `io.advantageous.qbit.meta.swagger.MetaTransformerFromQbitMetaToSwagger` to see progress.

