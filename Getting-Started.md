To use LightRest, the first you need to do is to add it as a dependency to your maven or gradle project. This is described in the readme. 

Once you have it, the first step is writing a ``RestController``. This is a special class whose methods are going to be executed based on HTTP requests. Let's get started writing a simple hello world api.

```java
@RestController // The RestController annotation indicates lightrest that this is a rest controller class.
public class HelloRest {
   @Mapping(path = "api/hello", protocol = "GET) // This annotation indicates LightRest where we want to listen for requests for this endpoint
   public ResponseEntity<String> getHelloWorld() {  // The Generic type of ResponseEntity is the type of the response body. If this type is string, it gets directly sent, same if it's byte[], in the rest of the cases it gets turned into a json String with Gson.
   return ResponseEntity.ok("{\"message\": \"Hello world!\"}");
   }

}

```

Once we have the Rest Controller, we can tell LightRest about it:

```java
public class MyApi {
   public static void main(String[] args) {
      LightrestServer server = new LightrestServer(8080, new RestControllerClass<HelloRest, Identity, UUID>(new HelloRest(), new IdManager(), new PermsManager()), new Middleware[0]);
   }
}
```

We can now start our MyApi class and open ``http://localhost:8080/api/hello`` in a browser. You will be greeted with ``{"message": "Hello world!"}``.