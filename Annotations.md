First, we will kick off with the annotations. In the project there is wide variety of annotations used. Annotations are used to add metadata to the classes and methods. Also define the behavior of the certain classes or methods in classes. It's good to know some main annotations that are used in the project. The next list contains some of the main annotations that are used in the project.

- `@Autowired`: used to inject the object dependency implicitly.
- `@Configuration`: used to define the configuration classes.
- `@Bean`: used to define the beans in the configuration classes. Beans are objects that are managed by the Spring IoC container.
- `@Component`: used to define the beans in the configuration classes.
- `@Service`: used to define the services in the services package.
- `@Entity`: used to define the database entities
- `@Repository`: used to define the repositories that communicate with the entities

This is only a small list of the used annotations. Sometimes they are hard to understand. Sometimes they speak for themselves. For example, we use a package called `lombok`. Lombok is a library that creates simple boiler plate code with annotations. Let's look at the class below:

```java
// Location.java

@Getter
@Setter
@Entity
@Table(name = "locations")
public class Location {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "name")
    private String name;

    @Column(name = "city")
    private String city;

// ...

}
```

The `@Getter` and `@Setter` annotations are used to create the getters and setters for the class. This makes the class more readable and easier to understand. Want to find out more about Lombok? [Read more about Lombok](https://projectlombok.org/)