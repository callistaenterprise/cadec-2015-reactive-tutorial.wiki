# ÖVNING 1 - Starta service-provider

> Test av tjänsten förväntas ha genomförts innan denna tutorial via sidan [förberedelser](https://github.com/callistaenterprise/cadec-2015-reactive-tutorial/wiki/startup).

## 1. Starta service-providern
*Använd lämpligtvis nedre högra fönstret för detta.*

**Starta tjänsten**

    cd cadec-2015-reactive-tutorial/service-provider
    ./gradlew bootRun
    ...
    2015-01-07 09:47:40.172 INFO  main o.s.b.c.e.j.JettyEmbeddedServletContainer:96 - Jetty started on port: 8080
    2015-01-07 09:47:40.174 INFO  main s.c.c.t.r.s.Application:61 - Started Application in 2.157 seconds (JVM running for 2.58)
    > Building 80% > :bootRun


Service provider projektet är nu deployat på en jetty-instans som lyssnar på port 8080.

## Nästa steg
**[Manuella tester av blockerande router](exercise1-2)**