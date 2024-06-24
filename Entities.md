Right after creating knowing the database design, entities implementations can be read more easily.

The entities are the objects that are stored in the database. The entities are the objects that are being converted to `DTO` objects. The entities are actually just database schemes. 

In this project, JPA is used to define the entities. JPA stands for Java Persistence API. JPA is a Java specification for managing relational data in Java applications. It's a simple way to create MySQL databases without writing SQL queries or creating tables. Because of JPA, the entities are automatically converted to tables in the database. 

The entities in classes are annotated with `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, etc. These annotations are used to define the database scheme. Only the `Role.java` class is not an entity. The `Role.java` class is used to define the roles in the application. The roles are used to define the permissions in the application.

There are a number of annotations that may not be self-explanatory. These are `@ManyToOne`, `@OneToMany`, `@OneToOne`, `@ManyToMany`. These annotations are used to define the relationship between the entities. For example, the `Device.java` class contains a `@ManyToOne` annotation. 

```java
// Device.java

@Table(name = "devices")
public class Device {

    // ...

    @ManyToOne
    @JoinColumn(name = "location_id")
    private Location location;

    // ...

}
```

This annotation is used to define the relationship between the `Device` and `Location` entity. The `Device` entity can only have one `Location` entity. The `Location` entity can have multiple `Device` entities. This is a many-to-one relationship. The `@ManyToOne` annotation is used to define the many-to-one relationship. The `@OneToMany` annotation is used to define the one-to-many relationship. The `@OneToOne` annotation is used to define the one-to-one relationship. The `@ManyToMany` annotation is used to define the many-to-many relationship.

The `User.java` class implements the `UserDetails` interface. This UserDetails interface is used to provide core user information to the spring security framework. Because of this implementations, some methods needs to be overriden for the user. There are 4 methods that start with `is`...(AccountNonExpired/AccountNonLocked/CredentialsNonExpired/Enabled). These methods are all returning true. This is because the application doesn't have any restrictions on the user. The `getAuthorities` method is used to get the authorities of the user. 

```java
// User.java

@Override
public Collection<? extends GrantedAuthority> getAuthorities() {
    return List.of(new SimpleGrantedAuthority(role.name()));
}
```

This method is used to return a collection of GrantedAuthority objects, which represent the authorities granted to the user. SimpleGrantedAuthority is created using the name of the user's role. SimpleGrantedAuthority is a concrete implementation of GrantedAuthority that takes a string representation of an authority granted to the user. More about the security if provided later in this documentation.