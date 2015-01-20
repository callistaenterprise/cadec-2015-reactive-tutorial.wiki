# ÖVNING 1 - Manuella tester blockerande router


## Testa blockerande routern
Koden för denna finns under `exercises/src/main/java/.../exercise1`

Maximera gärna Terminator under de manuella testerna för att lättare kunna se alla utskrifter.

### 1 Starta projektet för blockerande router
*Använd lämpligtvis övre högra fönstret för detta.*

Kör följande kommandon:

    cd cadec-2015-reactive-tutorial/exercises
    ./gradlew bootRun

Exercise projektet är nu deployat på en jetty-instans som lyssnar på port 9080.

### 2 Happy day test
Anropa den blockerande routern, titta på svaret samt loggutskrifter.

#### 2.1 Gör curlanrop mot blockerande router
*Använd lämpligtvis nedre vänstra fönstret för detta.*

Kör följande kommando:
    
    curl -i "http://localhost:9080/router?qry=3"

#### 2.2 Verifiera svaret
Verifiera att anropet returnerar HTTP respons `200 OK`

#### 2.3 Verifiera loggutskrifter för routern
Logutskrifter skall se ut enligt följande: 

    Start route request to: http://localhost:8080/service?qry=3
    End route request, response: {"status":"Ok(3)","processingTimeMs":76}

#### 2.4 Verifiera loggutskrifter i service-providern
Logutskrifter skall se ut enligt följande: 

    Return calculated processing time: 88 ms
    1. Start processing request, expected processing time: 88 ms.
    2. Processing of request leave the request thread
    3. Processing of request done, deferredStatus = true

*Första raden sätter förväntad svarstid internt i service-providern*

### 3 Testa felhantering
Gör på samma sätt som för Happy Days men nu för att generera ett fel.

#### 3.1 Curlanrop
Kör följande kommando:

    curl -i "http://localhost:9080/router?qry=error"
    
#### 3.2 Verifiera svaret    
Verifiera att anropet returnerar HTTP respons `500 Server Error`
    
#### 3.3 Verifiera loggutskrifter för routern
Logutskrifter skall se ut enligt följande: 

    Error in request : {"timestamp":1418997780596,"status":500,"error":"Internal Server
    Error","exception":"java.lang.RuntimeException","message":"Error: Invalid query parameter,
    qry=error","path":"/service"}, HttpStatus: 500, Url: http://localhost:8080/service?qry=error
    
#### 3.4 Verifiera loggutskrifter i service-providern
Logutskrifter skall se ut enligt följande: 

    Return calculated processing time: 92 ms
    1. Start processing request, expected processing time: 92 ms.
    ... stacktrace ....
   
### 4 Testa timeout
Genom att sätta en parameter till timeout fås en timeout från vår router.

#### 4.1 Curlanrop
Kör följande kommando:

    curl -i "http://localhost:9080/router?qry=timeout"

#### 4.2 Verifiera svaret
Verifiera att anropet returnerar HTTP respons `504 Gateway Timeout`

    
#### 4.3 Verifiera loggutskrifter för routern
Logutskrifter skall se ut enligt följande:

    Start route request to: http://localhost:8080/service?qry=timeout
    Error in request : Request timeout (5000 ms), HttpStatus: 504, Url: http://localhost:8080/service?qry=timeout
    
#### 4.4  Verifiera loggutskrifter i service-providern
Logutskrifter skall se ut enligt följande:

    1. Start processing request, expected processing time: 20000 ms.
    2. Processing of request leave the request thread
    3. Processing of request done, deferredStatus = true
*När svaret i 3. skall returneras har routern redan returnerat ett time-out svar*

## Nästa steg
**[Lasttester blockerande router](exercise1-3)**