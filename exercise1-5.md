# ÖVNING 1 - Testa din lösning


## 1 Kör manuella tester

### 1.1 Slå på DEBUG

Glöm inte att ändra tillbaka loggnivån till DEBUG så att du kan se utskrifter i dina olika kommandofönster!

### 1.2 Kör manuella tester
Verifiera din lösning genom att köra testerna som du gjorde först mot din blockerande router:

*	Happy day test	

        curl -i "http://localhost:9080/router?qry=3"

*	Testa felhantering  

        curl -i "http://localhost:9080/router?qry=error"

*	Testa timeout  

        curl -i "http://localhost:9080/router?qry=timeout"

Loggutskrifter kan se något annorlunda ut men det skall fortfarande framgå att flödet fungerar som tänkt. Samt att fel och timeout loggas tydligt. Om du inte startat om din service-provider efter förra lasttestet kommer svaret att levereras efter 3 till 7 sekunder, dvs de värden vi angav i våra lasttester!

## 2 Kör lasttester
Nu är det dags att verifiera att lösningen tål en ökad last jämfört med föregående lasttest.

Se till att både din icke-blockerande router samt serviceprovider är igång och att **loggnivån är ändrad till INFO**.
Kicka på Connect i din browser för RTLN gui:t.

### 2.1 Starta anrop från RTLT
Börja med de värden som låg strax under gränsen i föregående test. Kör följande kommando:

    curl "http://localhost:9100/load?test=2&minMs=3000&maxMs=6000&tps=50"
    
### 2.2 Verifera resultatet
Förhoppningsvis ser allt bra ut!

### 2.3 Öka lasten stegvis och verifiera
Öka lasten stegvis, dvs ändra sista parametern. Verfiera efter varje ökning att det ser stabilt  ut. Kika också på hur nätverkstrafiken ökar.
  
Ändra sista parametern (tps) i följande steg: **60, 100, 250, 500** dvs kör kommando enligt:

    curl "http://localhost:9100/load?test=2&minMs=3000&maxMs=6000&tps=60"

### 2.4 Verifiera sista ökningen
Om allt går som det är tänkt skall nu din nya omskrivna router klara sista lastökningen!

### 2.4 Stoppa anrop via RTLT
Ändra sista parametern (tps) till 0, dvs kör följande kommando:

    curl "http://localhost:9100/load?test=2&minMs=3000&maxMs=6000&tps=0"

## Klar!
Nu är du klar med första övningen! Notera när nästa teoripass börjar!