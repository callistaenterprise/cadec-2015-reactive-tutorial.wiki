# Verifiering av dev-box
Verifiering av dev-box görs genom att bygga och använda den tjänst som kommer att agera back-end i våra övningar.

## Bygg projektet för tjänsten
Använd ett av de fyra terminalfönstren i Terminator (ner till höger) och ge dessa två kommandon:

    cd cadec-2015-reactive-tutorial/service-provider
    ./gradlew build

En war-fil skall nu finnas i foldern `build/libs`.

## Test av tjänst 

### Starta tjänsten
Tjänsten startas genom att ge följande kommando;

    ./gradlew bootRun
    ...
    2015-01-07 09:47:40.172 INFO  main o.s.b.c.e.j.JettyEmbeddedServletContainer:96 - Jetty started on port: 8080
    2015-01-07 09:47:40.174 INFO  main s.c.c.t.r.s.Application:61 - Started Application in 2.157 seconds (JVM running for 2.58)
    > Building 80% > :bootRun

Service provider projektet är nu deployat på en jetty-instans som lyssnar på port 8080.

### Happy day test
Använd ett annat terminalfönster i Terminator (upp till höger) till och ge följande kommando:

    curl -i "http://localhost:8080/service?qry=3"
    
Verifiera att du får en HTTP respons `200 OK` samt lite mer information.

    HTTP/1.1 200 OK
    Content-Type: application/json;charset=UTF-8
    Transfer-Encoding: chunked
    Server: Jetty(8.1.15.v20140411)
    
    {"status":"Ok","processingTimeMs":64}

### Test av felhantering (sätt qry=error)
Kör därefter följande kommado:

    curl -i "http://localhost:8080/service?qry=error"

Verifiera att anropet returnerar HTTP respons `500 Server Error`    

    HTTP/1.1 500 Server Error
    Content-Type: application/json;charset=UTF-8
    Transfer-Encoding: chunked
    Server: Jetty(8.1.15.v20140411)
   
    {"timestamp":1418991733022,"status":500,"error":"Internal Server   Error","exception":"java.lang.RuntimeException","message":"Error: Invalid query parameter, qry=error","path":"/service"}

## Klar!
Du är nu klar med förberedelserna och förhoppningsvis har allt gått bra!