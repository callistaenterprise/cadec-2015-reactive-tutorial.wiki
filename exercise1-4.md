# ÖVNING 1 - Koda!

## Skriv om blocking routern till att vara non-blocking
Koden som skall ändras finns i klassen `RouterController.java` som finns under `exercises/src/main/java/.../exercise1`.

Övningen genomförs genom att göra följande steg som beskrivs mer i detalj nedan:

1. Titta på de presentationen som beskriver skillnaden mellan blocking och non-blocking
2. Kopiera in given kod 
3. Fixa till koden, ersätt ?? i koden.
4. Plocka bort gammal eller redundant kod

**Hinner du inte eller inte får till det så kopiera från färdig lösning enligt nedan!** 

### 1 Använd presentationsmaterialet
Börja med att titta på presentationsmaterialet från [teorigenomgången](pdf/Theory-exercise-1.pdf). Sidan 6 visar kod för en blockerande lösning och bild 7 och 8 visar kod för  en icke-blockerande lösning.

### 2 Kopiera från halvt ifylld lösning
Koperia och klistra in nedanstående kod-snippet i din klass, längst ner förslagsvis.
	        
        @Autowired
        private AsyncHttpClientCallback asyncHttpClient; 
        
        @Autowired    
        private UtilCallback util;
        
        @RequestMapping("/router")
        public ?? <ResponseEntity<String>> router(@RequestParam(value = "qry", required = false, defaultValue = "")  String qry) {
        
            String url = serviceProviderUrl + "/service?qry=" + qry;
            LOG.debug("Start route request to {}", url);
            
            final ?? <ResponseEntity<String>> deferredResult = new ?? <>();
            
            asyncHttpClient.execute(url,
                throwable -> {
                    util.??;
                },
                
                response -> {
                    LOG.debug("End route request, setting the response on the deferred result: {}", response.getResponseBody());
                    deferredResult.setResult(util. ?? );
                }
            );
            // Return to let go of the precious thread we are holding on to...
            LOG.debug("Asynch non-blocking processing setup, return the request thread to the thread-pool");
            return ??;
        }

### 3 Ersätt ?? 
Ersätt alla ?? i koden med korrekt kod. Du kommer att behöva använda klassen `UtilCallback` och metoder från denna för din lösning.

### 4 Plocka bort "gammal" kod
Plocka bort "gammal" och redundant kod samt snygga till din lösning.

### 5 Kopiera från färdig lösning
Om du inte får till det eller inte hinner kan du klippa och **[klistra från färdig lösning som finns här!](https://github.com/callistaenterprise/cadec-2015-reactive-tutorial/blob/solution1/exercises/src/main/java/se/callista/cadec2015/tutorial/reactive/exercise1/RouterController.java)**

## Nästa steg
**[Testa din lösning (manuella tester och lasttester)](exercise1-5)**