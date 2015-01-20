# ÖVNING 1 - Lasttester blockerande router
För att köra lasttester kommer vi att använda en egenbyggd komponent som sett på teorigenomgången. Nedan korta instruktioner för att använda verktyget.

**OBS! Använd de värden som anges nedan då dessa är utprovade för dessa övningar!**

## 1 Slå av DEBUG
Inför våra lasttester behöver vi ändra lognivå från DEBUG till INFO för att våra program inte skall belastas med en massa onödiga utskrifter som stjäl CPU.

### 1.1 Ändra för service-providern
Under `src/main/resources` finns loggkonfigurationen i logback.xml

Ändra i raden från

`<logger name="se.callista" level="DEBUG"/>` 

till

`<logger name="se.callista" level="INFO"/>`

### 1.2 Ändra för routern
Under `src/main/resources` finns loggkonfigurationen i logback.xml

Ändra i raden från

`<logger name="se.callista" level="DEBUG"/>` 

till

`<logger name="se.callista" level="INFO"/>`

** Du behöver inte starta om applikationerna då denna konfiguration läses om automatiskt! **

## 2 Starta "RealTimeLoadTester" (RTLT)
*Använd lämpligtvis övre vänstra fönstret i Terminator för detta.*

Kör följande kommando:

    java -jar rtlt.war

## 3 Öppna RTLTs webbgränssnitt
1. Starta Firefox (gärna i ett eget fönster)
2. Klicka på länken Loadtest tool (http://localhost:9100)
3. Klicka på Connect knappen och se att fönstren börjar "rulla"

## 4 Starta anrop från RTLT
*Arrangera dina fönster så att du kan se webbgränsnittet till vänster, terminator fönstren uppe till höger och system monitor nere till vänster innan du börjar köra lasttester!*

### 4.1 Starta med en liten last
*Använd lämpligtvis nedre vänstra fönstret i Terminator för detta.*

För att kicka igång anrop från RTLT till vår Router komponent kör följande kommando:

    curl "http://localhost:9100/load?test=2&minMs=3000&maxMs=6000&tps=2"
    
### 4.2 Verifera i RTLTs webbgränssnitt
Följande bild visar ett exempel på hur webgränssnittet kan se ut
[[img/loadtest-1.png]]
* I övre fönstret ses svarstiden för hela anropet samt för anropet till service-providern,  dvs någonstans mellan 3 till 6 sekunder.
* I mitten fönstret ses antal anrop som gjorts per sekund (lyckade och felaktiga).
* I nedre fönstret ses antalet samtidiga anrop.

Under fönstren finns en sammanfattning för fönstren:

* Tps: 20
* ActualRps: 14, 
* ActualEps: 0, 
* ConcReqs: 88, 
* ReqNo: 1390, 
* Proc Ms: 4146, 
* Resp Ms: 4150, 
* P-95 Ms: 5900, 
* P-99 Ms: 6000, 
* Late Ms: 4

Sista raden anger vilket svarsintervall vår service-provider skall agera inom

NOTIFICATION: minMS: 3000, maxMs: 6000, exception: NaN

### 4.3 Verifiera nätverksanrop
Starta ett terminalfönster och ge följande kommado:

    sar -n DEV 3
    
Nu kan du se att det sker anrop över nätverket för den last vi genererat!      

### 4.4 Öka lasten stegvis och verifiera
Öka lasten stegvis, dvs ändra sista parametern. Verfiera efter varje ökning att det ser stabilt ut. Kika också på hur nätverkstrafiken ökar.
  
Ändra sista parametern (tps) i följande steg: **20, 50** dvs kör kommando enligt:

    curl "http://localhost:9100/load?test=2&minMs=3000&maxMs=6000&tps=20"

### 4.5 Öka lasten för att gå över gränsen
Nu kommer vi att öka lasten till vår router så att den inte klarar av detta. **Här är det vikigt att minska lasten (4.6) när felen börjar trilla in för att inte sänka den virtuella maskinen!** 
  
Ändra sista parametern (tps) till 60, dvs kör kommando enligt:

    curl "http://localhost:9100/load?test=2&minMs=3000&maxMs=6000&tps=60"

Nu skall vi ha gått över gränsen! De första tecken är att svarstiden börjar sticka iväg jämfört med bearbetningstiden. Antalet samtidiga anrop ökar också när vår routerkomponent inte klarar av att hantera alla anrop.
Snart börjar också felen trilla in och det är dags att minska lasten.
Nedanstående bild är ett exempel på hur detta kan se ut [[img/loadtest-2.png]]

### 4.6 Minska lasten 
Ändra sista parametern (tps) till 20, dvs kör följande kommando:

    curl "http://localhost:9100/load?test=2&minMs=3000&maxMs=6000&tps=20"

### 4.7 Verifiera minskningen
Vänta tills vår router har återhämtat sig innan du gör nästa steg!

### 4.8 Öka svartiden för att gå över gränsen
Simulera en störning av svarstiden hos bakomliggande komponent genom att öka svarstiden, ändra minMS till 4000 och maxMs till 7000, återställ också lasten (tps) till 50 samtidiga anrop dvs kör följande kommando:
    
    curl "http://localhost:9100/load?test=2&minMs=4000&maxMs=7000&tps=50"

### 4.9 Verifiera ökad svarstid
Efter ett tag ser du samma beteende som i steg 4.5, dvs en ökad svarstid hos vår service-provider ger samma resultat.

### 4.10 Stoppa anrop via RTLT
Ändra sista parametern (tps) till 0, dvs kör följande kommando:

    curl "http://localhost:9100/load?test=2&minMs=4000&maxMs=7000&tps=0"
    
Klicka även på Disconnect i din browser för RTLN gui:t.  

## Nästa steg
**[Skriv om blocking routern till att vara non-blocking](exercise1-4)**