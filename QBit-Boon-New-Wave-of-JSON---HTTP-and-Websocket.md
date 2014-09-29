
Service handling with QBit.

Services in QBit are available via JSON, and a binary encoding format called BNSF (Binary Notation for Streaming and Framing). All services are available via REST, and Websocket. BNSF is still under development. 

QBit Boon also allows you to stream calls from front end servers (currently over websocket) handling many thousands and thousands (or even millions) of TPS to back-end servers handling very few connections but very large batches of requests so you can keep CPU intensive, in-memory services doing millions of TPS and avoid the normal expense of Cloud scale out. In essence, cost effective Cloud scale out. On a recent project we were able to achieve 2M TPS for a content rules engine with ten servers and one of the clients competitors uses 150 servers for a similar project and only gets around 200K TPS. It works. 

Currently QBit uses plain JSON and normal REST parameters to expose services to the web. Front end QBit services can communicate with the back end. QBit can batch requests and forward them to a back end server allowing you to put more objects in memory on fewer in-memory services on the back end. The full vision of QBit is beyond the scope of this document. But suffice it is to say that principles behind QBit have been deployed on high traffic websites to great effect. (It went really well).

You write QBit servers much like you would a Spring MVC REST services or just a plan Java class.

```java
    import com.example;

    public class EmployeeService {
        Map<Integer, Employee> map = new ConcurrentHashMap<>();

        public boolean addEmployee(Employee employee) {
            map.put(employee.id, employee);
            return true;
        }


        public boolean promoteEmployee(Employee employee, int level) {

            employee.level = level;

            final Employee employee1 = map.get(employee.id);

            employee1.level = level;


            map.put(employee.id, employee1);
            return true;
        }

        public Employee readEmployee(int id) {
            return map.get(id);
        }


        public boolean removeEmployee(int id) {
            map.remove(id);
            return true;
        }
    }

```

The above would be a QBit service. Notice that is has nothing special about it at all.
QBit uses apartment model threading and is similar in concept to the Actor model. 
QBit is like the strongly typed Actors in Akka. 

The above service would be available instantly to WebSocket and HTTP POST/GET traffic. 
No more code would be needed at all.


If you desire to create a truly REST app and not just a RESTful app, then you have the following constructs:

```java


    import com.example;

    @RequestMapping("/employeeRest/")
    public static class EmployeeService {
        Map<Integer, Employee> map = new ConcurrentHashMap<>();


        @RequestMapping("/employee/add")
        public boolean addEmployee(Employee employee) {
            map.put(employee.id, employee);
            return true;
        }


        @RequestMapping("/employee/search/")
        public Employee findEmployee(Employee employee) {
            return employee;
        }


        @RequestMapping("/employee/promote/{1}/{0}")
        public boolean promoteEmployee(int id, int level) {

            final Employee employee = map.get(id);

            employee.level = level;


            map.put(employee.id, employee);
            return true;
        }


        @RequestMapping("/employee/{0}")
        public Employee readEmployee(int id) {
            return map.get(id);
        }


        @RequestMapping("/employeeRead")
        public Employee readEmployeeWithParamBindings(
                @RequestParam(value="idOfEmployee") int id) {
            return map.get(id);
        }


        @RequestMapping("/addEmployeeWithParams")
        public boolean addEmployeeWithParams(
                @RequestParam(required =true, value="idOfEmployee") int id, Employee employee) {

            puts("addEmployeeWithParams CALLED", id, employee);
            map.put(id, employee);
            return true;

        }

        @RequestMapping("/employee/remove/")
        public boolean removeEmployee(int id) {
            map.remove(id);
            return true;
        }


        @RequestMapping("/async/")
        public void async(Handler<String> handler) {
            handler.handle("hi mom");
        }

        @RequestMapping("/asyncHelloWorld/")
        public void asyncHelloWorld(Handler<String> handler, String arg) {
            handler.handle("Hello " + arg);
        }

    }

```



QBit Boon supports 

```java
@Name 
@PathVariable
@RequestMapping
@RequestParam
@Service
@ServiceMethod
```

These annotations working in a very similar way to their Spring MVC counterparts.
QBit Boon runs inside of a reactive dev environment like Vertx. 
All services of QBit Boon are more like Akka Actors than typical Spring Services.


To make an async call, you can do use Boon's Handler<?> as follows:

```java

        @RequestMapping("/expensiveOperation/")
        public void expensiveOperation(final Handler<SomeObject> handler, final String param, final int i, int x) {

            //Do some stuff
            callOtherService(new Handler<SomeObjectOther>() {
                    public void handle(SomeOtherObject soo) {
                             ...
                             handler.handle(new SomeObject(...));
                    }
            });
        }


```

If you have to call a slower system, you typically do so with handlers so you do not block. 