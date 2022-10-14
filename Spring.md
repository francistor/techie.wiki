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

```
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




