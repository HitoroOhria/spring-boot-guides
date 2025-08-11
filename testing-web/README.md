# [MockMvc と @MockBean で Web レイヤーテスト](https://spring.pleiades.io/guides/gs/testing-web)

テストを実行する。

```shell
$ ./gradlew test

> Task :compileTestJava
/Users/user/ghq/github.com/HitoroOhria/spring-boot-guides/testing-web/src/test/java/com/example/testingweb/WebMockTest.java:21: warning: [removal] MockBean in org.springframework.boot.test.mock.mockito has been deprecated and marked for removal
    @MockBean
     ^
1 warning
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
2025-08-11T22:58:32.078+09:00  INFO 11116 --- [testing-web] [ionShutdownHook] o.s.b.w.e.tomcat.GracefulShutdown        : Commencing graceful shutdown. Waiting for active requests to complete
2025-08-11T22:58:32.081+09:00  INFO 11116 --- [testing-web] [tomcat-shutdown] o.s.b.w.e.tomcat.GracefulShutdown        : Graceful shutdown complete

[Incubating] Problems report is available at: file:///Users/user/ghq/github.com/HitoroOhria/spring-boot-guides/testing-web/build/reports/problems/problems-report.html

BUILD SUCCESSFUL in 2s
4 actionable tasks: 2 executed, 2 up-to-date
```
