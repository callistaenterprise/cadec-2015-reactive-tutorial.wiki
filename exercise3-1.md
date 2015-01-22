# ÖVNING 3 - Manuella tester blockerande routing-slip

## Testa blockerande routing-slip
Kod för denna finns under `exercises/src/min/java/.../exercise2`
vi kommer att anropa den blockerande routing-slip komponenten, titta på svaret samt loggutskrifter.

### 1 Starta projektet för blockerande routing-slip samt starta om service-providern
**Glöm inte att kolla så att du har DEBUG påslaget för dina komponenter!**

Kör följande kommandon:

    cd cadec-2015-reactive-tutorial/exercises
    ./gradlew bootRun

Exercises projektet är nu deployat på en jetty-instans som lyssnar på port 9080.

**Starta också om service-providern för att återgå till lägre svarstider (default)**

### 2 Happy day test 1
Testa att låna en bok som finns inne. Detta åstadkomms genom att ange ett valfritt bookId (i det närmaste...använd inte titeln STORMEN :) ). customerId är i detta fallet vafritt, men använd gärna föreslaget värde!

#### 2.1 Gör curlanrop mot blockerande routing-slip
Kör följande kommando:

    curl -i "http://localhost:9080/bookLoan?bookId=1&customerId=2"

#### 2.2 Verifiera svaret
Verifiera att anropet returnerar HTTP respons `200 OK` samt att resultatet ger `BORROWED`. Resultatet anger att boken nu är utlånad till angiven kund.

#### 2.3 Verifiera loggutskrifter för routern
Du kan följa flödet genom routing-slip genom loggutskrifterna som ser ut enligt följande: 

    Start processing bookLoan request, bookId: 1, customerId: 2
    Start request #1, check customer
    Got response #1, check customer
    Start request #2, check book
    Got response #2, check book
    Start request #3.1, borrow book
    Got response #3.1, borrow book
    Start request #4, confirm
    Got response #4, confirm
    Processing complete, time: 410 ms

#### 2.4 Verifiera loggutskrifter i service-providern
Logutskrifter skall se ut enligt följande: 

    Return calculated processing time: 53 ms
    New request: /library/checkCustomer?customerId=2, processing time: 53 ms.
    Leave request thread
    Request done
    Return calculated processing time: 73 ms
    New request: /library/checkBook?bookId=1, processing time: 73 ms.
    Leave request thread
    Request done
    Return calculated processing time: 70 ms
    New request: /library/borrowBook?bookId=1&customerId=2, processing time: 70 ms.
    Leave request thread
    Request done
    Return calculated processing time: 53 ms
    New request: /library/confirmBook?bookId=1&customerId=2, processing time: 53 ms.
    Leave request thread
    Request done

*Raden som anger "return calculated processing time" anger förväntad svarstid internt i service-providern för  anropet*

### 3 Happy day test 2
Testa att låna en bok som inte finns inne, dvs den skall reserveras. Nu skall du ange bookId == STORMEN som är den titel som alltid är utlånad.

#### 3.1 Gör curlanrop mot blockerande routing-slip
Kör följande kommando:

     curl -i "http://localhost:9080/bookLoan?bookId=STORMEN&customerId=2"

#### 3.2 Verifiera svaret
Verifiera att anropet returnerar HTTP respons `200 OK` samt att resultatet ger `RESERVED`. Resultatet anger att boken nu är reserverad till angiven kund.
    
#### 3.3 Verifiera loggutskrifter för routern
Du kan följa flödet genom routing-slip genom loggutskrifterna som ser ut enligt följande: 

    Start processing bookLoan request, bookId: STORMEN, customerId: 2
    Start request #1, check customer
    Got response #1, check customer
    Start request #2, check book
    Got response #2, check book
    Start request #3.2, reserve book
    Got response #3.2, reserve book
    Start request #4, confirm
    Got response #4, confirm
    Processing complete, time: 326 ms

#### 3.4 Verifiera loggutskrifter i service-providern
Logutskrifter skall se ut enligt följande: 

    Return calculated processing time: 88 ms
    New request: /library/checkCustomer?customerId=2, processing time: 88 ms.
    Leave request thread
    Request done
    Return calculated processing time: 53 ms
    New request: /library/checkBook?bookId=STORMEN, processing time: 53 ms.
    Leave request thread
    Request done
    Return calculated processing time: 56 ms
    New request: /library/reserveBook?bookId=STORMEN&customerId=2, processing time: 56 ms.
    Leave request thread
    Request done
    Return calculated processing time: 98 ms
    New request: /library/confirmBook?bookId=STORMEN&customerId=2, processing time: 98 ms.
    Leave request thread
    Request done

### 4 Testa felhantering
Testa att låna en bok med felaktigt kundid, ett customerId == FAKE    

#### 4.1 Gör curlanrop mot blockerande routing-slip
Kör följande kommando:

     curl -i "http://localhost:9080/bookLoan?bookId=1&customerId=FAKE"

#### 4.2 Verifiera svaret
Verifiera att anropet returnerar HTTP respons `404 Not Found`
    
#### 4.3 Verifiera loggutskrifter för routern
Du kan följa det avbrutna flödet genom routing-slip genom loggutskrifterna:

    Start processing bookLoan request, bookId: 1, customerId: FAKE
    Start request #1, check customer
    Error in request #1, check customer: {"timestamp":1419237796930,"status":404,"error":"Not Found","exception":"se.callista.cadec2015.tutorial.reactive.serviceprovider.library.NotFoundException","message":"Customer FAKE not found","path":"/library/checkCustomer"}, HttpStatus: 404, Url: http://localhost:8080/library/checkCustomer?customerId=FAKE
	Processing aborted with an error in request #1, check customer

#### 4.4 Verifiera loggutskrifter i service-providern
Logutskrifter skall se ut enligt följande: 

	Return calculated processing time: 81 ms
	New request: /library/checkCustomer?customerId=FAKE, processing time: 81 ms.
	Leave request thread
	Request failed: Customer FAKE not found

### 5 Testa timeout
Få en timeout genom att ange ett customerId == TIMEOUT

#### 5.1 Gör curlanrop mot blockerande routing-slip
Kör följande kommando:

    curl -i "http://localhost:9080/bookLoan?bookId=STORMEN&customerId=TIMEOUT"

#### 5.2 Verifiera svaret
Verifiera att anropet returnerar HTTP respons `504 Gateway Timeout`
	
#### 5.3 Verifiera loggutskrifter för routern
Du kan följa flödet genom routing-slip genom loggutskrifterna:

    Start processing bookLoan request, bookId: STORMEN, customerId: TIMEOUT
    Start request #1, check customer
    Error in request #1, check customer: Request timeout (10000 ms), HttpStatus: 504, Url: http://localhost:8080/library/checkCustomer?customerId=TIMEOUT
	Processing aborted with an error in request #1, check customer

#### 5.4 Verifiera loggutskrifter i service-providern
Logutskrifter skall se ut enligt följande: 

	New request: /library/checkCustomer?customerId=TIMEOUT, processing time: 11000 ms.
	Forcing timeout...
	Leave request thread
	Request done

## Nästa steg
**[Skriv om blocking routing-slip mha RxJava](exercise3-2)**    
