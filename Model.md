The model package in the project is a very basic package which contains only two classes. These classes are only used for two tasks: (1) as a JSON incoming request or (2) as a JSON outgoing response.

```java
// LoginRequest.java

@Getter
@Setter
public class LoginRequest {

    private String email;
    private String password;

    public LoginRequest(String email, String password) {
        this.email = email;
        this.password = password;
    }
}
```

When the front end (client) is sending a login request with in the body the email and password as JSON, the `LoginRequest` object is used to map the incoming JSON to an object. This is done automatically by Spring. The `@RequestBody` annotation is used in the controller to map the incoming JSON. This is described in more detail, with examples, in the controllers section.