QBit supports REST. As part of its REST support, it supports arguments to service methods which are URI params.

Let's demonstrated this.

First a service class.

```java

    @RequestMapping("/adder-service")
    public static class AdderService {


        @RequestMapping("add/{0}/{1}")
        public int add(@PathVariable int a, @PathVariable int b) {

            return a + b;
        }
    }

```