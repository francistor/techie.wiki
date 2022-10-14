## @Configuration class and @bean annotation

Create a Configuration Class with methods to instantiate classes. Annotations are `@Configuration` and `@Bean` respectively

```java
@Configuration
public class ProjectConfig {
    @Bean
    Parrot Parrot() {
        var p = new Parrot();
        p.setName("koko");
        return p;
    }
}
```

Instantiate an Spring context with `AnnotationConfigApplicationContext` passing the above class as a parameter

```java
var context = new AnnotationConfigApplicationContext(ProjectConfig.class);
```

Now, the class can be instantiated, using the `getBean` method of the Spring context.

```java
var p = context.getBean(Parrot.class);
System.out.println(p.getName());
```

If there is more than one bean for the same type, a name can be used. That name may be the one of the method that instantiates the class or the method can use a @Bean annotation with a name parameter. For instance

```java
# In the configuration class
    @Bean(name = "my second parrot")
    Parrot AnotherParrot(){
        var p = new Parrot();
        p.setName("Koko another");
        return p;
    }

# To instantiate. We could not have the name in the @Bean annotation and use "AnotherParrot" as name instead.
var p = context.getBean("my second parrot", Parrot.class);
```

## Using stereotype annotations

Useful if we can annotate the class to be instantiated.

Anotate the class to be instantiated with `@Component`.

```java
@Component
public class Parrot {

    private String name = "default name";
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
}
```

The Configuration class must be annotated with `@Configuration` and also with `@ComponentScan(basePackages = <package to scan>)`. No more code is necessary

```java
@Configuration
@ComponentScan(basePackages = "com.example")
public class ProjectConfig {
}

```

## Adding beans programatically

Using the `Context` `registerBean` method, that requires a lambda that instantiates the class.

```java
Supplier<Parrot> parrotSupplier = () -> x;
context.registerBean("parrot1",
Parrot.class, parrotSupplier);
```

## Wiring

If a class managed by Spring includes a constructor which requires another class also managed by Spring and there is only one instance of that one, it is automatically assigned.

If there are more instances of that class, you can use the @Qualifier annotation to specify which one to wire.

For instance, these are the annotations for the target class

```java
@Component
@Qualifier("Canary")
public class Canary implements Bird{

    private String name = "default canary name";

    @Override
    public String getName() {
        return name;
    }

    @Override
    public void setName(String name) {
        this.name = name;
    }
    
}
```

And this is the code of the class using it

```java
@Component
public class Person {
    private String name = "default person name";
    private Bird bird;

    // Constructor
    Person(@Qualifier("Canary") Bird bird){
        this.bird = bird;
    }
// Rest of code
}
```






