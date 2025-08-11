# [REST API の作成](https://spring.pleiades.io/guides/gs/rest-service)

アプリケーションを起動する。

```shell
❯ ./gradlew bootRun    

> Task :bootRun

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v3.5.4)

2025-08-11T20:50:13.567+09:00  INFO 76347 --- [rest-service] [  restartedMain] c.e.restservice.RestServiceApplication   : Starting RestServiceApplication using Java 21.0.2 with PID 76347 (/Users/user/ghq/github.com/HitoroOhria/spring-boot-guides/rest-service/build/classes/java/main started by user in /Users/user/ghq/github.com/HitoroOhria/spring-boot-guides/rest-service)
2025-08-11T20:50:13.568+09:00  INFO 76347 --- [rest-service] [  restartedMain] c.e.restservice.RestServiceApplication   : No active profile set, falling back to 1 default profile: "default"
2025-08-11T20:50:13.584+09:00  INFO 76347 --- [rest-service] [  restartedMain] .e.DevToolsPropertyDefaultsPostProcessor : Devtools property defaults active! Set 'spring.devtools.add-properties' to 'false' to disable
2025-08-11T20:50:13.584+09:00  INFO 76347 --- [rest-service] [  restartedMain] .e.DevToolsPropertyDefaultsPostProcessor : For additional web related logging consider setting the 'logging.level.web' property to 'DEBUG'
2025-08-11T20:50:13.883+09:00  INFO 76347 --- [rest-service] [  restartedMain] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port 8080 (http)
2025-08-11T20:50:13.890+09:00  INFO 76347 --- [rest-service] [  restartedMain] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2025-08-11T20:50:13.890+09:00  INFO 76347 --- [rest-service] [  restartedMain] o.apache.catalina.core.StandardEngine    : Starting Servlet engine: [Apache Tomcat/10.1.43]
2025-08-11T20:50:13.902+09:00  INFO 76347 --- [rest-service] [  restartedMain] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
2025-08-11T20:50:13.902+09:00  INFO 76347 --- [rest-service] [  restartedMain] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 318 ms
2025-08-11T20:50:14.011+09:00  INFO 76347 --- [rest-service] [  restartedMain] o.s.b.d.a.OptionalLiveReloadServer       : LiveReload server is running on port 35729
2025-08-11T20:50:14.019+09:00  INFO 76347 --- [rest-service] [  restartedMain] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path '/'
2025-08-11T20:50:14.023+09:00  INFO 76347 --- [rest-service] [  restartedMain] c.e.restservice.RestServiceApplication   : Started RestServiceApplication in 0.602 seconds (process running for 0.743)
<==========---> 80% EXECUTING [5s]
> :bootRun
```

リクエストを投げる。

```shell
$ curl "http://localhost:8080/greeting"
{"id":2,"content":"Hello, World!"}

$ curl "http://localhost:8080/greeting?name=taro"
{"id":3,"content":"Hello, taro!"}
```
