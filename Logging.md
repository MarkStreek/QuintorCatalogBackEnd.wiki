Logging is applied in this project. It's easily readable in the console where the jar is running. Additionally, the logs are written to a file called: `application.log`. The name of the log file can be changed in the `application.properties` file:

```java
logging.file.name=application.log
logging.level.root=info
logging.level.org.springframework.web=info
logging.level.org.hibernate=info
```

The levels of the logging are default set to `info`. This means that only the info logs are written to the log file. The levels can be changed to `debug`, `error`, `warn`, `trace`, etc. The levels are used to filter the logs. For example, if you only want to see the error logs, you can set the level to `error`.
