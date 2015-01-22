# Installera VirtualBox image (dev-box)
Till denna tutorial finns det en VirtualBox image (www.virtualbox.org) där all nödvändig programvara och tillhörande källkod finns installerad (nedan kallad dev-box). Denna image **skall** användas i denna tutorial.

Gör följande:

* Ladda ner och installera, vid behov, VirtualBox från [download](https://www.virtualbox.org/wiki/Downloads)
* Ladda ner image som en ova-fil från följande adress: [cadec-2015-reactive-tutorial-box-M7.ova](https://www.dropbox.com/s/gamfw7m4fkvhiq6/cadec-2015-reactive-tutorial-box-M7.ova?dl=0)
* Importera den virtuella maskinen med menyvalet `File -> Import Appliance`
 * **NOTE:** Under importen öka om möjligt antalet CPU'er till 4

[[img/dev-box-0.png]]

**Om du får problem liknande "VT-X" så kika lite längre ned för möjliga sätt att lösa detta**

* Starta den virtuella maskinen och logga in med användare "**user**" och lösenordet "**nio4you**"

Något liknande följande desktop skall då visas:

[[img/dev-box-1.png]]


## Problem med "VT-X"
* Problemet finns beskrivet på [följande länk på VirtualBox](https://forums.virtualbox.org/viewtopic.php?p=108857) med förslag på lösning genom att ändra BIOS på din dator.

* Även denna [länk till Microsoft beskriver en liknande lösning](https://social.technet.microsoft.com/forums/windows/en-US/12eacc32-0e24-475f-bf67-5ceddee58503/how-to-enable-intel-vtx-in-windows-8-).

* Som ett sista förslag på åtgärd kan man prova att slå av "I/O APCI" i dev-boxe'ns settings enligt nedanstående bild.

**OBS Då kör man enbart på en kärna vilket påverkar lasttesterna negativt"**

[[img/dev-tx.png]]



## Nästa steg
**[Bekanta dig med dev-box](startup-2)**