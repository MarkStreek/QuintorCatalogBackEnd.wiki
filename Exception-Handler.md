The exception handler is a single class, but very important for the client. In simple words, when a client is requesting information of wants to add data and something is wrong, this class comes in to work. The exception handler is used to catch exceptions that are thrown in the application. Let's take a look at the handler that's called when a user tries to login with invalid credentials (incorrect username of password):

```java
// ExceptionController.java

@RestControllerAdvice
public class ExceptionController {

    private static final Logger log = LoggerFactory.getLogger(ExceptionController.class);

    @ExceptionHandler(value = {BadCredentialsException.class})
    @ResponseStatus(value = HttpStatus.BAD_REQUEST)
    public ReturnMessage badCredentialsException(BadCredentialsException ex, WebRequest request) {
        log.error("Bad credentials exception: {}", ex.getMessage());
        return new ReturnMessage(
                HttpStatus.BAD_REQUEST.value(),
                new Date(),
                "Incorrecte login gegevens: " + ex.getMessage(),
                request.getDescription(true));
    }

    // ...

}
```

The error is defined, so the application knows to call this method when a `BadCredentialsException` is thrown. The right status code is returned and a `ReturnMessage.java` object is sent to the client. First, the error is logged. Then, a new `ReturnMessage` object is created with the right information. 

It's as simple as that. Because every exception is returning a *fixed* pattern (`ReturnMessage`), It's easier to let the user - in the font end - know what's going on.
