# Bekanta dig med dev-box

## Keyboard bindingar
Utgår från Svenskt Windows tangentbord

På en Mac:

| - alt <

{ - alt 7

[ - alt 8

] - alt 9

} - alt 0

\ - alt +

**NOTE** För MAC-användare gäller det att undvika att ge Cmd-C då detta ger en skalad vy av Virtual Box, vilken kan vara besvärlig att hantera (man får en varning innan vyn). För att komma ur den skalade vyn ger man kommandot "Left cmd + C"

## Komma åt genvägar på skrivbordet
Menyvalet "Places -> Desktop" ger en folder med alla genvägar, se nedanstående bild.
[[img/desktop-folder.png]]

## Terminator
För att enkelt kunna ge kommandon för olika tjänster rekommenderas att använda programmet Terminator i boxen. Skapa fyra fönster enligt nedan. 

1. Starta Terminator genom att dubbelklicka på dess ikon
1. Högerklicka i fönstret och välj "Split Horizontally"
1. Högerklicka i det övre fönstret och välj "Split Vertically"
1. Högerklicka i det nedre fönstret och välj "Split Vertically"

Se följande bild för hur det ser ut efter dessa kommandon. [[img/terminator-setup2.png]] Här visas också till vad de olika fönstren kommer att användas till i kommande övningar.
Maximera gärna Terminator under de manuella testerna för att kunna se all utskrift.

## Firefox
Som webbläsare kommer vi att använda Firefox med en förberedd startsida enligt nedanstående bild. Första länken leder till wikin som du nu läser denna text på och den andra länken öppnar ett verktyg vi använder i våra lasttester.  [[img/firefox-startup.png]] 

Starta gärna två separata fönster av Firefox under övningarna. där ena fönstret visar övningsinstruktioner och det andra utskrifter från lasttestverktyget.

## System monitor
För att övervaka hur din virtuella maskin mår använder du en system monitor som nås via menyvalet "Applications -> System Tools -> System Monitor". Se följande bild som beskriver detta verktyg. Det är framförallt de två övre diagrammen som visar processor belastning och minnesutnyttjande som är intressanta. [[img/system-monitor.png]]


## Nätverkstrafik
För att se all nätverkstrafik framförallt under våra lasttester gör man detta genom atta starta ett kommadofönster och därefter ge följande kommado:

    sar -n DEV 3
    
Var tredje sekund får man en uppdatering över bl a sända och mottagna paket på nätverket.
[[img/nettworktraffic.png]]    

## Eclipse
Vi kommer att använda Eclipse för all kodning. Ett workspace är förberett med två importerade projekt, dels exercise projektet och dels service-provider projektet.
[[img/eclipse.png]]


## Nästa steg
**[Verifiering av dev-box](startup-3)**