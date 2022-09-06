If you need to specify a path variable or to get the http request, you can easily do so with LightRest
```java
@RestController
public class MyApi{
   @Mapping(path = "api/hello/{name}", protocol = "GET") // We tell LightRest that there is a path variable called "name"
   public ResponseEntity<String> getName(@PathVariable(name = "name") String name) { // We ask LightRest to populate the "name" method parameter with its value
       return ResponseEntity.ok("{\"message\": \"Hello, "+ name+"!\"}");
   }

   // We can also tell LightRest that we want the jetty Request or HttpServletRequest by simply adding it as a method param.
   @Mapping(path = "api/hello", protocol = "GET") 
   public ResponseEntity<String> getOrigin(Request request) { // We ask LightRest to populate the "request" method parameter with its value
       return ResponseEntity.ok("{\"message\": \"Hello, "+ request.getOrigin()+"!\"}");
   }
}
```