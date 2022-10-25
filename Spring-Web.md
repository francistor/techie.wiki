## Bootstrap

Go to [start.spring.io](https://start.spring.io) and select Maven project, Java 11 and Spring Web as a dependency.

This will create a project a main file with a `@SpringBootApplication` annotation. We'll add the `@ComponentScan` annotation for later use.

```java
@SpringBootApplication
@ComponentScan(basePackages = "com.indra.telco.**")
public class MyappApplication {
	public static void main(String[] args) {
		SpringApplication.run(MyappApplication.class, args);
	}
}
```

A dependency with lots of internal dependencies

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

The Spring boot plugin, that may be invoked for instance with `mvn spring-boot:run` (to run the application)

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-maven-plugin</artifactId>
    </plugin>
  </plugins>
</build>
```

The application can be run as is. It will use Tomcat and export port 8080.

## Adding a controller

Create a Controller class using the @Controller annotation.

```java
@Controller
public class AppController {

    private static Logger logger = LoggerFactory.getLogger(AppController.class);

    // Simple request for static page
    @RequestMapping("/staticHome")
    public String staticHome(){
        return "home.html";
    }
```

The @RequestMapping defines the path that is served by the method. If the static page is located under `resources/static` it will be sent back to the client.

## Reading input data and sending data to the View

Include a dependency for a template engine.

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```
To retrieve data from input the following annotations may be used:
* `@RequestParam(required = <true by default>)` will retrieve from the querystring or from a post
* `@PathVariable. Requires using the {<name>}` syntax in the `@RequestMapping`

The data to the view is sent in the Model method parameter, using `addAttribute`. The data will be available for the template

```java
    // Returns a template (in resources/templates directory)
    // Illustrates getting parameters from the URL (PathVariable) or from the querystring
    // The 'Model' will hold values that are usable in the template
    @RequestMapping("/templateHome/{user}")
    public String templateHome(@RequestParam(required = true) String color, @PathVariable String user, Model params){
        params.addAttribute("color", color);
        params.addAttribute("username", user);
        return "home.html";
    }
```

If returning a template, locate the file under the `resources/templates `folder.

The data may be used in a thymeleaf template using a syntax like this

```html
<tr th:each="p: ${products}">
  <td th:text="${p.name}"></td>
  <td th:text="${p.price}"></td>
</tr>
```

## Bean scopes

By default, the beans are singletons.

To change the scope, use the following annotations:
* `@RequestScope` to create a bean for each request
* `@SessionScope` to create a bean for each session

In order to invalidate a session, use a method with an `HttpSession` parameter and call invalidate() on it.

## REST and JSON encoding

Use the `@ResponseBody` annotation to instruct the Controller method to return the contents of the response instead of a pointer to a view. If the Controller is annotated with `@RestController`, this is equivalent to annotating all methods with `@ResponseBody`.

The method implementing the endpoint will have a parameter annotated @RequestBody that will receive the JSON encoded object. The output will be also automatically translated to JSON. Any type can be sent as response. For instance, we define a Product type

```java
public class Product {
    private String name;
    private double price;
// Ommited getters and setters
}
```

The encoding in the POST request would be like

```json
{
    "name": "myproduct", 
    "price": 12.9
}
```

And the code
```java
@ResponseBody
@PostMapping("/echoProduct")
public Product restGetProduct(@RequestBody Product inputProduct){
    return new Product(inputProduct.getName() + "_echo", inputProduct.getPrice());
}
```

## Custom responses

Handlers may return a ResponseEntity<response class>, with customizations for headers and status code.

```java
@ResponseBody
@PostMapping("/echoProductWithEntity")
public ResponseEntity<Product> restGetProductWithEntity(@RequestBody Product inputProduct){
  var p = new Product(inputProduct.getName() + "_echo", inputProduct.getPrice());

  return ResponseEntity.
    status(HttpStatus.ACCEPTED).
     header("customheader", "customvalue").
      body(p);
}
```

## Error treatment

You may want to be able to return a custom object representing an exception. In this case, the `ResponseEntity` must be generic `<?>`

```java
@ResponseBody
@PostMapping("/echoProductWithError")
public ResponseEntity<?> restGetProductWithError(@RequestBody Product inputProduct){

    return ResponseEntity.
        badRequest().
        header("custom header", "custom value").
        body(new ProductError("custom message"));
}
```

Also, a specific class may be create to treat specific exception types. The class must be annotated with `@RestControllerAdvice`, and each method, handling one Exception, annotated with `@ExceptionHandler(Exception type>.class)`.

The following code snippets shows the method throwing the exception and the handler class

```java
@ResponseBody
@PostMapping("/echoProductWithManagedError")
public ResponseEntity<?> restGetProductWithManagedError(@RequestBody Product inputProduct){

    throw new RuntimeException("there was a managed error");
}
```

```java
@RestControllerAdvice
public class ExceptionHandler {

    @org.springframework.web.bind.annotation.ExceptionHandler(RuntimeException.class)
    public ResponseEntity<ProductError> productErrorHandler(RuntimeException e){
        return ResponseEntity.
        badRequest().
        header("custom header", "custom value").
        body(new ProductError(e.getMessage()));
    }
}
```

## Invoking REST services

Enable OpenFeign as dependency

```xml
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-openfeign</artifactId>
	<version>3.1.4</version>
</dependency>
```

Create an interface that defines the function that will invoke the REST service. Openfeign will implement it under the hood. Use the annotations `@OpenFeign` with any unique `name`, and a `url` pointing to the REST service. The latter could be a parameter in `application.properties`.

```java
package com.indra.telco.product;

import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestHeader;

@FeignClient(name = "products", url = "${product.service.url}")
public interface ProductProxy {
    @PostMapping
    public Product getProduct(@RequestHeader String requestId, @RequestBody Product product);
}

```

Instruct Spring to scan for Feignclients using the `@EnableFeignClients` annotation.

```java
@SpringBootApplication
@ComponentScan(basePackages = "com.indra.telco")
@EnableFeignClients(basePackages = "com.indra.telco.product")
public class MyappApplication {
	public static void main(String[] args) {
		SpringApplication.run(MyappApplication.class, args);
	}
}
```

Just use it

```java
@ResponseBody
@PostMapping("/echoWithRestProxy")
public Product restProxyGetProduct(@RequestBody Product inputProduct){
        logger.info("executing /echoWithRestProxy");
        return productProxy.getProduct("fake request Id", inputProduct);
}
```














