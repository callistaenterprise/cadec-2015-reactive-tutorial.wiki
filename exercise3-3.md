# ÖVNING 3 - Testa din lösning

## 1 Kör manuella tester
**Glöm inte att kolla så att du har DEBUG påslaget för dina komponenter!**
Verifiera din lösning genom att köra testerna som du gjorde tidigare:

*	Happy day test 1
	
        curl -i "http://localhost:9080/bookLoan?bookId=1&customerId=2"

*	Happy day test 2  
   
        curl -i "http://localhost:9080/bookLoan?bookId=STORMEN&customerId=2"

*	Testa felhantering  

        curl -i "http://localhost:9080/bookLoan?bookId=1&customerId=FAKE"

*	Testa timeout  

        curl -i "http://localhost:9080/bookLoan?bookId=STORMEN&customerId=TIMEOUT"

Loggutskrifter kan se något annorlunda ut men det skall fortfarande framgå att flödet fungerar som tänkt. Samt att fel loggas tydligt.

## 2 Kör lasttester
Kör lasttester på din lösning för verifiering att den klarar en rejäl last.
Se till att både din RxJava baserade routing-slip samt serviceprovider är igång och att **loggnivån är ändrad till INFO**..
Kicka på Connect i din browser för RTLN gui:t.

### 2.1 Starta anrop från RTLT
Börja med låga värden på lasten för att verifiera att allt fungerar, samt svarstider mellan 1 till 2 sekunder. Kör följande kommando:
	
	curl "http://localhost:9100/load?test=3&minMs=1000&maxMs=2000&tps=5"
    
### 2.2 Verifera resultatet
Förhoppningsvis ser allt bra ut! Observera att för varje anrop som görs till routing-slip komponenten så skapar det fyra anrop till bakomliggande tjänst, dvs **tps mot denna tjänst är fyra gånger så hög**!

### 2.3 Öka lasten stegvis och verifiera
Öka lasten stegvis, dvs ändra sista parametern. Verfiera efter varje ökning att det ser stabilt  ut. Kika också på hur nätverkstrafiken ökar.
  
Ändra sista parametern (tps) i följande steg: **50, 100, 250** dvs kör kommando enligt:


    curl "http://localhost:9100/load?test=3&minMs=1000&maxMs=2000&tps=50"

### 2.4 Verifiera sista ökningen
Efter ett tag ser du denna ökning få genomslag då samtidiga anrop ökar och stabiliserar sig på en högre nivå.

Detta får räcka som bevis för att routing-slip nu klarar en hög last med RxJava! 

### 2.5 Stoppa anrop via RTLT
Ändra sista parametern (tps) till 0, dvs kör följande kommando:

    curl "http://localhost:9100/load?test=3&minMs=1000&maxMs=2000&tps=0"
    
## Klar
Nu är du klar med sista övningen!