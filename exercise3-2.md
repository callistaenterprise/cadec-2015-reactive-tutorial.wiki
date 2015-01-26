# ÖVNING 3 - Koda!

    
## Skriv om koden mha RxJava
Vi kommer att koda i `BookLoanController.java` och skriva om denna kod mha RxJava. Klassen återfinns under `exercises/src/main/java/.../exercise2`.

Övningen genomförs på samma sätt som tidigare genom att gå igenom ett antal steg. 

### 1 Använd presentationsmaterial
Börja med att titta på presentationsmaterialet från [teorigenomgången](pdf/Theory-exercise-3.pdf). Sidorna 27 till 29 visar koden för en lösning baserad på RxJava.

### 2 Använd halvt ifylld lösning
Koperia och klistra in nedanstående kod-snippet i din klass, längst ner förslagsvis. 
**Du kommer att behöva använda kod från blockerande koden t.ex. URL:er, så släng inget ännu**

    @Autowired
    private UtilRx util;
    
    @RequestMapping("/bookLoan")
    public DeferredResult<ResponseEntity<String>> routingSlip(
        @RequestParam (value = "bookId",     required = true) String bookId,
        @RequestParam (value = "customerId", required = true) String customerId) {
        
        LOG.debug("Start processing bookLoan request, bookId: {}, customerId: {}", bookId, customerId);
        
        long timestamp = System.currentTimeMillis();
        
        final DeferredResult<ResponseEntity<String>> deferredResult = new DeferredResult<>();
        
        // Setup an observable, i.e. declare the processing
        ?? <State> observable =

            // Run Check Customer and Check Book in parallel
            Observable.from(Arrays.asList(
                new Request( ?? ),
                new Request( ??)))
            .flatMap(request -> util.execute(request))
            .buffer(2)

            // Run either Borrow Book or Reserve Book
            .flatMap(results -> {
                State state = new State();
                if (util.isBookStatus(results, RESULT_AVAILABLE)) {
                    state.setAction(RESULT_BORROWED);
                    return util.execute( ?? );
                } else {
                    state.setAction(RESULT_RESERVED);
                    return util.execute( ?? );
                }
            })

            // Wrap up with the final Confirm step
            .flatMap(state -> util.execute( ??));

        // Subscribe to the observable, i.e. start the processing

        // Subscribe to the observable, i.e. start the processing
        ?? subscription = observable.subscribe(
            state -> {
                // We are done, create a response and send it back to the caller
                long processingTimeMs = System.currentTimeMillis() - timestamp;
                LOG.debug("Processing complete, time: {} ms", processingTimeMs);
                deferredResult.setResult(util.libraryActionResult2Response(state.getAction(), (int) processingTimeMs));
            },
            throwable -> {
                CommunicationException commEx = (CommunicationException) throwable;
                LOG.error("Processing aborted with an error in request {}", commEx.getRequestName());
                deferredResult.setErrorResult(commEx.getErrorResponse());
            }
        );
        
        // Unsubscribe, i.e. tear down any resources setup during the processing
        deferredResult.onCompletion(() -> subscription.unsubscribe());
        
        // Return to let go of the precious thread we are holding on to...
        LOG.debug("Non-blocking processing setup, return the request thread to the thread-pool");
        return deferredResult;
    }

### 3 Ersätt ??
Ersätt alla ?? i koden med korrekt kod. 

### 4 Plocka bort "gammal" kod
Plocka bort "gammal" och redundant kod samt snygga till din lösning.

### 5 Kopiera från färdig lösning
Använd nedanstående länk för att komma till en komplett lösning och klistra in i din klass om du inte får till det eller kommer i tidsnöd.

**[Komplett lösning finns här!](https://github.com/callistaenterprise/cadec-2015-reactive-tutorial/blob/solution2-rx/exercises/src/main/java/se/callista/cadec2015/tutorial/reactive/exercise2/BookLoanController.java)**

## Nästa steg
**[Testa din lösning ](exercise3-3)**