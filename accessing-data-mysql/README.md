# [JPA で MySQL データアクセス](https://spring.pleiades.io/guides/gs/accessing-data-mysql)

MySQL コンテナを起動する。

```shell
$ docker compose up                    
[+] Running 1/1
 ✔ mysql Pulled                                                                                                                                                                                                                                         3.3s 
Attaching to guide-mysql
...

$ docker compose ps                    
NAME          IMAGE       COMMAND                  SERVICE   CREATED          STATUS          PORTS
guide-mysql   mysql:9.4   "docker-entrypoint.s…"   mysql     29 minutes ago   Up 39 seconds   0.0.0.0:3306->3306/tcp, [::]:3306->3306/tcp
```

アプリケーションを起動する。

```shell
$ ./gradlew bootRun

> Task :bootRun

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v3.5.4)

2025-08-11T20:54:01.230+09:00  INFO 78148 --- [accessing-data-mysql] [           main] c.e.a.AccessingDataMysqlApplication      : Starting AccessingDataMysqlApplication using Java 21.0.2 with PID 78148 (/Users/user/ghq/github.com/HitoroOhria/spring-boot-guides/accessing-data-mysql/build/classes/java/main started by user in /Users/user/ghq/github.com/HitoroOhria/spring-boot-guides/accessing-data-mysql)
2025-08-11T20:54:01.231+09:00  INFO 78148 --- [accessing-data-mysql] [           main] c.e.a.AccessingDataMysqlApplication      : No active profile set, falling back to 1 default profile: "default"
2025-08-11T20:54:01.250+09:00  INFO 78148 --- [accessing-data-mysql] [           main] .s.b.d.c.l.DockerComposeLifecycleManager : Using Docker Compose file /Users/user/ghq/github.com/HitoroOhria/spring-boot-guides/accessing-data-mysql/compose.yaml
2025-08-11T20:54:01.666+09:00  INFO 78148 --- [accessing-data-mysql] [           main] .s.b.d.c.l.DockerComposeLifecycleManager : There are already Docker Compose services running, skipping startup
2025-08-11T20:54:01.885+09:00  INFO 78148 --- [accessing-data-mysql] [           main] .s.d.r.c.RepositoryConfigurationDelegate : Bootstrapping Spring Data JPA repositories in DEFAULT mode.
2025-08-11T20:54:01.901+09:00  INFO 78148 --- [accessing-data-mysql] [           main] .s.d.r.c.RepositoryConfigurationDelegate : Finished Spring Data repository scanning in 12 ms. Found 1 JPA repository interface.
2025-08-11T20:54:02.050+09:00  INFO 78148 --- [accessing-data-mysql] [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port 8080 (http)
2025-08-11T20:54:02.056+09:00  INFO 78148 --- [accessing-data-mysql] [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2025-08-11T20:54:02.056+09:00  INFO 78148 --- [accessing-data-mysql] [           main] o.apache.catalina.core.StandardEngine    : Starting Servlet engine: [Apache Tomcat/10.1.43]
2025-08-11T20:54:02.074+09:00  INFO 78148 --- [accessing-data-mysql] [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
2025-08-11T20:54:02.074+09:00  INFO 78148 --- [accessing-data-mysql] [           main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 394 ms
2025-08-11T20:54:02.136+09:00  INFO 78148 --- [accessing-data-mysql] [           main] o.hibernate.jpa.internal.util.LogHelper  : HHH000204: Processing PersistenceUnitInfo [name: default]
2025-08-11T20:54:02.158+09:00  INFO 78148 --- [accessing-data-mysql] [           main] org.hibernate.Version                    : HHH000412: Hibernate ORM core version 6.6.22.Final
2025-08-11T20:54:02.171+09:00  INFO 78148 --- [accessing-data-mysql] [           main] o.h.c.internal.RegionFactoryInitiator    : HHH000026: Second-level cache disabled
2025-08-11T20:54:02.282+09:00  INFO 78148 --- [accessing-data-mysql] [           main] o.s.o.j.p.SpringPersistenceUnitInfo      : No LoadTimeWeaver setup: ignoring JPA class transformer
2025-08-11T20:54:02.293+09:00  INFO 78148 --- [accessing-data-mysql] [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Starting...
2025-08-11T20:54:02.443+09:00  INFO 78148 --- [accessing-data-mysql] [           main] com.zaxxer.hikari.pool.HikariPool        : HikariPool-1 - Added connection com.mysql.cj.jdbc.ConnectionImpl@75452aea
2025-08-11T20:54:02.443+09:00  INFO 78148 --- [accessing-data-mysql] [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Start completed.
2025-08-11T20:54:02.483+09:00  INFO 78148 --- [accessing-data-mysql] [           main] org.hibernate.orm.connections.pooling    : HHH10001005: Database info:
        Database JDBC URL [Connecting through datasource 'HikariDataSource (HikariPool-1)']
        Database driver: undefined/unknown
        Database version: 9.4
        Autocommit mode: undefined/unknown
        Isolation level: undefined/unknown
        Minimum pool size: undefined/unknown
        Maximum pool size: undefined/unknown
2025-08-11T20:54:02.766+09:00  INFO 78148 --- [accessing-data-mysql] [           main] o.h.e.t.j.p.i.JtaPlatformInitiator       : HHH000489: No JTA platform available (set 'hibernate.transaction.jta.platform' to enable JTA platform integration)
2025-08-11T20:54:02.795+09:00  INFO 78148 --- [accessing-data-mysql] [           main] j.LocalContainerEntityManagerFactoryBean : Initialized JPA EntityManagerFactory for persistence unit 'default'
2025-08-11T20:54:02.867+09:00  WARN 78148 --- [accessing-data-mysql] [           main] JpaBaseConfiguration$JpaWebConfiguration : spring.jpa.open-in-view is enabled by default. Therefore, database queries may be performed during view rendering. Explicitly configure spring.jpa.open-in-view to disable this warning
2025-08-11T20:54:03.001+09:00  INFO 78148 --- [accessing-data-mysql] [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path '/'
2025-08-11T20:54:03.005+09:00  INFO 78148 --- [accessing-data-mysql] [           main] c.e.a.AccessingDataMysqlApplication      : Started AccessingDataMysqlApplication in 1.942 seconds (process running for 2.092)
<==========---> 80% EXECUTING [5s]
> :bootRun
```

リクエストを投げる。

```shell
$ curl "http://localhost:8080/demo/add" -d name=First -d email=someemail@someemailprovider.com
Saved

$ curl "http://localhost:8080/demo/all"                                                       
[{"id":1,"name":"First","email":"someemail@someemailprovider.com"}]
```
