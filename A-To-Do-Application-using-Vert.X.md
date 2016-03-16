What’s the best way to learn about a framework? By building an application on it, of course! This post will get you kickstarted in Vert.X as we develop a simple Todo Web application.
###What "To Do" ?###
A ToDo app, in layman’s terms, simply maintains a list of todo entries.(Duh!) In geek speak, it is a CRUD application in which a user can create a todo entry and then view, modify and delete entries. As with any web application, we need to develop a frontend like a webpage; and a backend to write the Web services. Good news! Half our work is already done- thanks to the [todobackend](http://todobackend.com) site. 

The site has a readymade [client](http://todobackend.com/client/index.html), which we will be using as our front end. This website defines a simple web API in the form of a todo list and users can create their own identical APIs using various tech stacks, which is what we will be doing in this post. The site also provides a [spec runner](http://todobackend.com/specs/index.html) to verify that the user implementation is identical to the base implementation.

In this application, you will learn to:
* Setup [CORS](http://enable-cors.org/) in Vert.X
* Create RESTful services in Vert.X

Let’s jump right into the development, shall we?
###File->New->Project###
First step would be to create a Maven project. (You can use Gradle too, but for this blog we shall continue with Maven.)

Once that’s done, check if your project structure looks like this

```    
     ├── src
     │   └── main
     │       └── java
     └── pom.xml
```
Yes? Brilliant! Let’s update the pom.xml with dependencies and other properties. We will be using Vert.X Web API as mentioned in the dependencies of pom.xml. 

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns="http://maven.apache.org/POM/4.0.0"
        xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
   <modelVersion>4.0.0</modelVersion>
   <groupId>io.vertx.example</groupId>
   <artifactId>to-do-list</artifactId>
   <version>1.0-SNAPSHOT</version>
   <packaging>jar</packaging>

   <dependencies>
       <dependency>
           <groupId>io.vertx</groupId>
           <artifactId>vertx-web</artifactId>
           <version>3.2.1</version>
       </dependency>
   </dependencies>

   <build>
       <plugins>
           <plugin>
               <artifactId>maven-compiler-plugin</artifactId>
               <version>3.5.1</version>
               <configuration>
                   <source>1.8</source>
                   <target>1.8</target>
                   <encoding>UTF-8</encoding>
               </configuration>
           </plugin>
      </plugins>
   </build>
</project>
```
Once that’s out of the way, we can get started on the coding. 

###On your mark, get set, code!###
For every todo entry we need to maintain four pieces of information:
* Title      -  the ToDo task message
* Completed  -  whether the task has been completed or not
* URL        -  unique URL for every ToDo task
* Order      -  has an integer value

Let’s create the POJO class for a ToDo item

_**note:** It is important that we don't change the name of the fields as we will be encoding and decoding objects of this class using [Json](http://vertx.io/docs/apidocs/io/vertx/core/json/Json.html) class provided by Vert.X Core API._
```
public class ToDoItem {
    private String title;
    private boolean completed;
    private String url;
    private Integer order;

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public boolean getCompleted() {
        return completed;
    }

    public void setCompleted(boolean completed) {
        this.completed = completed;
    }

    public String getUrl() {
        return url;
    }

    public void setUrl(String url) {
        this.url = url;
    }

    public Integer getOrder() {
        return order;
    }

    public void setOrder(Integer order) {
        this.order = order;
    }
}

```
Next up, we have to maintain the todo list of items in our application. The user should be able to fetch all todo items, create a new todo item, delete as well as update an existing item. So, the next step is to write a service to support all these operations and maintain a list of todos.

```

public class ToDoService {

    public final static String ORDER = "order";
    public final static String TITLE = "title";
    public final static String COMPLETED = "completed";

    List<ToDoItem> toDoItemList;
    long counter;


    public ToDoService() {
        counter = 0;
        toDoItemList = new ArrayList<>();
    }

    public ToDoItem add(ToDoItem item) {
        item.setUrl(item.getUrl() + "/" + counter++);
        toDoItemList.add(item);
        return item;
    }

    public List<ToDoItem> getAll() {
        return toDoItemList;
    }

    public boolean remove(Predicate<ToDoItem> condition) {
        return toDoItemList.removeIf(condition);
    }

    public ToDoItem update(final String itemUrl, final Map<String, Object> updates) throws Exception {
        ToDoItem item = getToDoItem(testItem -> testItem.getUrl().equals(itemUrl));
        if (item == null)
            return null;
        for (Map.Entry<String, Object> update : updates.entrySet()) {
            switch (update.getKey()) {
                case ORDER:
                    item.setOrder((Integer) update.getValue());
                    break;
                case TITLE:
                    item.setTitle(update.getValue().toString());
                    break;
                case COMPLETED:
                    item.setCompleted((Boolean) update.getValue());
                    break;
                default:
                    throw new Exception(update.getKey());
            }
        }
        return item;
    }

    public ToDoItem getToDoItem(Predicate<ToDoItem> condition) {
        for (ToDoItem item : toDoItemList) {
            if (condition.test(item))
                return item;
        }
        return null;
    }

    public void clearToDos() {
        toDoItemList.clear();
    }
}
```
Now that we are done writing the service, it’s time to get to the heart of the application - Vert.x! We start off by creating a verticle. Verticles are chunks of code deployed and run by Vert.x. The advantage of Vert.X is that you don’t have to stick to one language. It is a polyglot framework - we can implement one verticle, in say Java and another in Groovy. (But for our application, we restrict ourselves to Java 8).

The verticle must implement the following **REST API** 

* **GET** /todo => _Will return the todo list_
* **POST** /todo => _Creates a todo item entry in the list_
* **DELETE** /todo => _Clears todo list_
* **GET** /todo/:id => _ Gets the todo which has url ending with /todo/{id value}_
* **DELETE** /todo/:id => _Deletes the todo which has url ending with /todo/{id value}_
* **PATCH** /todo/:id => _Updates the values of the existing todo entry_ 
```
public class ToDoVerticle extends AbstractVerticle {
    private final String TODO_URL = "/todo";
    private final String TODO_ID_URL = "/todo/:id";
    ToDoService toDoService;
    private Router router;

    @Override
    public void start() throws Exception {
        init();
        setRoutes();
        startServer();
    }

    private void init() {
        router = Router.router(vertx);
        toDoService = new ToDoService();
        setupCORS();
    }

    private void setRoutes() {
        router.get(TODO_URL).handler(this::getToDos);
        router.delete(TODO_URL).handler(this::clearToDo);
        router.post(TODO_URL).handler(this::createToDo);

        router.get(TODO_ID_URL).handler(this::getToDoWithId);
        router.delete(TODO_ID_URL).handler(this::deleteToDoWithId);
        router.patch(TODO_ID_URL).handler(this::updateToDoWithId);
    }

    private void startServer() {
        vertx.createHttpServer()
                .requestHandler(router::accept)
                .listen(Integer.getInteger("http.port"), System.getProperty("http.address", "0.0.0.0"));
    }

    private void setupCORS() {
        Set<HttpMethod> toDoUrlMethodSet = new HashSet<>(Arrays.asList(HttpMethod.GET,
                HttpMethod.DELETE, HttpMethod.POST, HttpMethod.PATCH, HttpMethod.OPTIONS));

        Set<HttpMethod> toDoIdUrlMethodSet = new HashSet<>(Arrays.asList(HttpMethod.GET,
                HttpMethod.DELETE, HttpMethod.PATCH, HttpMethod.OPTIONS));

        router.route(TODO_URL).handler(CorsHandler.create("*")
                .allowedMethods(toDoUrlMethodSet)
                .allowedHeader("Content-Type"));

        router.route(TODO_ID_URL).handler(CorsHandler.create("*")
                .allowedMethods(toDoIdUrlMethodSet)
                .allowedHeader("Content-Type"));
    }

    private void createToDo(RoutingContext context) {
        HttpServerRequest req = context.request();
        HttpServerResponse response = context.response();
        req.bodyHandler(buffer -> {
            ToDoItem item = Json.decodeValue(buffer.getString(0, buffer.length()), ToDoItem.class);
            if (item != null) {
                item.setUrl(context.request().absoluteURI());
                String responseJson = Json.encode(toDoService.add(item));
                response.setStatusCode(HttpResponseStatus.CREATED.code())
                        .end(responseJson);
                return;
            }
            response.setStatusCode(HttpResponseStatus.UNPROCESSABLE_ENTITY.code())
                    .end();
        });
    }

    private void getToDos(RoutingContext context) {
        context.response().setStatusCode(HttpResponseStatus.OK.code())
                .end(Json.encode(toDoService.getAll()));
    }

    private void getToDoWithId(RoutingContext context) {
        HttpServerResponse response = context.response();
        String toDoUrl = context.request().absoluteURI();
        Predicate<ToDoItem> condition = item -> item.getUrl().equals(toDoUrl);
        ToDoItem toDoItem = toDoService.getToDoItem(condition);
        if (toDoItem != null) {
            response.setStatusCode(HttpResponseStatus.OK.code())
                    .end(Json.encode(toDoItem));
        } else {
            response.setStatusCode(HttpResponseStatus.NOT_FOUND.code())
                    .end();
        }
    }

    private void clearToDo(RoutingContext context) {
        toDoService.clearToDos();
        context.response().setStatusCode(HttpResponseStatus.NO_CONTENT.code())
                .end(Json.encode(new ArrayList<>()));
    }

    private void deleteToDoWithId(RoutingContext context) {
        String toDoUrl = context.request().absoluteURI();
        HttpServerResponse response = context.response();
        Predicate<ToDoItem> condition = toDoItem -> toDoItem.getUrl().equals(toDoUrl);
        if (toDoService.remove(condition)) {
            response.setStatusCode(HttpResponseStatus.NO_CONTENT.code());
        } else {
            response.setStatusCode(HttpResponseStatus.NOT_FOUND.code());
        }
        context.response().end(Json.encode(new ArrayList<>()));
    }

    private void updateToDoWithId(RoutingContext context) {
        HttpServerRequest req = context.request();
        req.bodyHandler(buffer -> {
            HttpServerResponse response = context.response();
            String toDoItemUrl = req.absoluteURI();
            JsonObject jsonObject = new JsonObject(buffer.getString(0, buffer.length()));
            try {
                ToDoItem toDoItem = toDoService.update(toDoItemUrl, jsonObject.getMap());
                if (toDoItem != null) {
                    String toDoItemSerialized = Json.encode(toDoItem);
                    response.putHeader(HttpHeaders.CONTENT_LENGTH, String.valueOf(toDoItemSerialized.length()))
                            .write(toDoItemSerialized)
                            .setStatusCode(HttpResponseStatus.OK.code());
                } else {
                    response.setStatusCode(HttpResponseStatus.NOT_FOUND.code());
                }
            } catch (Exception e) {
                response.setStatusCode(HttpResponseStatus.UNPROCESSABLE_ENTITY.code());
            } finally {
                response.end();
            }
        });
    }
}
```
Don't get overwhelmed by the lines of code in the ToDoVerticle. To make it easier for you to understand, let's analyse the above code in bits and pieces. 

```
public void start() throws Exception {
        init();
        setRoutes();
        startServer();
    }
```
When the verticle is deployed, its start method is invoked. In this method, we have made sequential calls to init(), setRoutes() and startServer(). Let's look at what the init() method does.
``` 
 private void init() {
        router = Router.router(vertx);
        toDoService = new ToDoService();
        setupCORS();
    }
private void setupCORS() {
        Set<HttpMethod> toDoUrlMethodSet = new HashSet<>(Arrays.asList(HttpMethod.GET,
                HttpMethod.DELETE, HttpMethod.POST, HttpMethod.PATCH, HttpMethod.OPTIONS));

        Set<HttpMethod> toDoIdUrlMethodSet = new HashSet<>(Arrays.asList(HttpMethod.GET,
                HttpMethod.DELETE, HttpMethod.PATCH, HttpMethod.OPTIONS));
                   //TODO_URL = "/todo"
        router.route(TODO_URL).handler(CorsHandler.create("*")
                .allowedMethods(toDoUrlMethodSet)
                .allowedHeader("Content-Type"));
                   //TODO_ID_URL = "/todo/:id" 
        router.route(TODO_ID_URL).handler(CorsHandler.create("*")
                .allowedMethods(toDoIdUrlMethodSet)
                .allowedHeader("Content-Type"));
    }
```
In the init() method, we create a [Router](http://vertx.io/docs/apidocs/io/vertx/ext/web/Router.html) object. This router object is responsible for routing all incoming HTTP requests to the first matching [Route](http://vertx.io/docs/apidocs/io/vertx/ext/web/Route.html). A route then invokes the request handler, if the request's path, method, etc. match the criteria. So once the router object is created, we instantiate the ToDoService, followed by a method call to setupCORS(). 

For further understanding of CORS, you can refer to this [site](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS). Here for both the route "/todo" and "/todo/:id", we define the CORSHandler to allow only the mentioned set of HTTPMethods for those routes. The "_:id_" in route "_/todo/:id_" is called the path parameter. Now that we have understood the init() part, let's move on to the setRoutes() method.
```
private void setRoutes() {
                // TODO_URL = "/todo"
        router.get(TODO_URL).handler(this::getToDos);
        router.delete(TODO_URL).handler(this::clearToDo);
        router.post(TODO_URL).handler(this::createToDo);
                 //TODO_ID_URL = "/todo/:id" 
        router.get(TODO_ID_URL).handler(this::getToDoWithId);
        router.delete(TODO_ID_URL).handler(this::deleteToDoWithId);
        router.patch(TODO_ID_URL).handler(this::updateToDoWithId);
    }
```
Here, we tell the router how to deal with an incoming HttpRequest. For example, consider this
```
router.get(TODO_URL).handler(this::getToDos);
```
In the above code, we tell the router to invoke getToDos() method if a HttpRequest of HttpMethod **GET** arrives on the route TODO_URL = "/todo". Similarly you can interpret the other routes that has been defined. In the above code this::getToDos is a lambda expression that has been introduced in Java 8.

Lets look in to this handler - getToDos()
```
private void getToDos(RoutingContext context) {
        context.response().setStatusCode(HttpResponseStatus.OK.code())
                .end(Json.encode(toDoService.getAll()));
}

```
Every handler gets a [RoutingContext](http://vertx.io/docs/apidocs/io/vertx/ext/web/RoutingContext.html) object, for the accepted request. The context has access to [HttpServerRequest](http://vertx.io/docs/apidocs/io/vertx/core/http/HttpServerRequest.html) and [HttpServerResponse](http://vertx.io/docs/apidocs/io/vertx/core/http/HttpServerResponse.html). So when we get a GET request from the user, we encode the list of todo items as a json message and send it as a response with the http response status code as 200.

That was quite simple right? Now let's try understanding another handler, createToDo()
```
private void createToDo(RoutingContext context) {
        HttpServerRequest req = context.request();
        HttpServerResponse response = context.response();
        req.bodyHandler(buffer -> {
            ToDoItem item = Json.decodeValue(buffer.getString(0, buffer.length()), ToDoItem.class);
            item.setUrl(context.request().absoluteURI());
            String responseJson = Json.encode(toDoService.add(item));
            response.setStatusCode(HttpResponseStatus.CREATED.code())
                        .end(responseJson);
        });
    }
```  
When the user creates a new todo entry in the webpage, a **POST** request is received. The body of this request contains the information of this todo entry as a json string. We decode this Json string as a todo item and add it to the todo list and send the repsonse as json string of the created todo item and HTTP Status as **CREATED**. 

Similarly other REST API's have been implemented. So far we are done initializing the CORS handlers on the route and implementing the REST services. What's remaining is to start an HTTP Server. That's what the method call to         startServer() does.

```
private void startServer() {
        vertx.createHttpServer()
                .requestHandler(router::accept)
                .listen(Integer.getInteger("http.port"), System.getProperty("http.address", "0.0.0.0"));
}
```
We create a HttpServer which listens to a port and a host address as set in the system property. We attach a request handler for the server so that for all incoming request to this HttpServer, the router then routes the request to a matching route.

At last, we are done with coding. But aren't we missing a main method? Well we don't have to write one. We will be using the Launcher main class available in Vert.X Core API. With this, we can move on to the next step, packaging the application.

###TODO: Package Application###

The idea is to package the whole application along with all its dependencies as a single executable jar. So lets begin packaging our application. We will use the [Apache Maven Shade plugin](https://maven.apache.org/plugins/maven-shade-plugin/) to create a shaded executable jar. Lets update **pom.xml** to use this plugin for packaging.
```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>2.4.3</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <manifestEntries>
                            <Main-Class>io.vertx.core.Launcher</Main-Class>
                            <Main-Verticle>io.vertx.example.todo.verticles.ToDoVerticle</Main-Verticle>
                        </manifestEntries>
                    </transformer>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.AppendingTransformer">
                        <resource>META-INF/services/io.vertx.core.spi.VerticleFactory</resource>
                    </transformer>
                </transformers>
                <artifactSet />
                <outputFile>${project.build.directory}/${project.artifactId}-${project.version}-fat.jar</outputFile>
            </configuration>
        </execution>
    </executions>
</plugin>

```
The above code should reside inside the build tags of the **pom.xml** file. In the **Manifest Entries**, we have mentioned the Main class and the ToDoVerticle. To package the application, navigate to the directory where **pom.xml** is present and run the following command 
```
mvn package
```
This should generate the fat jar in the target directory. Now we can execute the application and test it with the todobackend client.

###TODO: Execute###

To execute the fat jar, use the following command
```
java -Dhttp.port=8000 -jar target/to-do-list-1.0-SNAPSHOT-fat.jar
```
We are setting the system property http.port to be 8000, on which the HttpServer will listen. If the application executes without any error and the verticle gets deployed, its time to test our web services by spec runner provided by the todobackend site. In order to  use that, navigate to this [site](http://www.todobackend.com/specs/index.html) and paste the link below in the text field and run the tests.
```
http://localhost:8000/todo
```
_**note:** The above link assumes that you are executing the application in your own machine (i.e. localhost). If that's not the case, modify the link to your server's address._

If all the test cases pass, cheers!You have successfully built your first web application using Vert.X. 

Now to use this todo application, we make use of the client provided by the todobackend site. Go to this [site](http://www.todobackend.com/client/index.html), paste the link to your server as mentioned above and enjoy your App. 


