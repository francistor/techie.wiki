## @Configuration class and @bean annotation

Create a Configuration Class with methods to instantiate classes. Annotations are `@Configuration` and `@Bean` respectively

```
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

```
var context = new AnnotationConfigApplicationContext(ProjectConfig.class);
```

Now, the class can be instantiated, using the `getBean` method of the Spring context.

```
var p = context.getBean(Parrot.class);
System.out.println(p.getName());
```


