# Rekommenderad mjukvara
### [Onshape](https://www.onshape.com/)
Online-baserat verktyg för att generera modeller att skriva ut, om du inte redan har en STL-fil.  Går också att hitta färdiga modeller på t.ex. [Thingiverse](http://www.thingiverse.com/).

### [Slic3r 1.2.9](http://slic3r.org/)
Program för att översätta från modeller i STL-format till instruktioner i G-code format.  I den här processen är det viktigt att du har [inställningar](https://raw.githubusercontent.com/makerslink/Machines/master/Prusa%20i3/Slic3r_config_bundle.ini) anpassade till skrivaren ifråga.

### [Printrun](https://github.com/kliment/Printrun)
Program för att skicka G-code till skrivaren.  Kan behöva 


# Nybörjarens guide till första utskriften
### 1. Justera bädden (vid behov).
Starta pronterface(en del av Printrun), välj "Connect" och home'a sedan alla axlar (Knappen med ett hus på).  Kolla därefter så att extruder-huvudet är precis vid bädden, när den är vid Z=0.  En bra tumregel är att det ska gå att glida in ett papper mellan bäddet och huvudet med minimal friktion, när huvudet är kallt och ingen stelnad plast sticker ut.  Använd ett papper och kolla så att det är så i alla 4 hörn av bädden.  Justera vid behov bäddens höjd med de två nedersta muttrarna i varje hörn runt bäddden.

### 2. Slice'a din modell.
Starta upp Slic3r och ladda ner de senaste inställningarna.  Ladda in dom i Slic3r genom File -> Load Config Bundle.  Du kan behöva justera inställningarna för just din utskrift, men de här utgör en bra grundplåt.  Lägg därefter till en eller flera modeller i Plater-vyn och välj sedan "Export G-code".  Spara filen på någon lämplig plats.

### 3. Genomför utskriften.
Starta pronterface(en del av Printrun), välj "Connect" och ladda sedan in din G-code med "Load File".  Ta ett ögonblick på dig att kontrollera så att allt är som det ska, att filamentet är på plats och att det är PLA-plast.  ABS kräver andra inställningar.  Ta sedan mod till dig och tryck på "Print".  Nu borde huvudet börja röra sig då den genomför sin startup-process.  Den kommer home'a de olika axlarna och samtidigt börja värma upp både bädden och extruder-huvudet.  Det kan ta några minuter, så var inte för otålig.  Därefter kommer den skriva ut en liten strimma för att rensa huvudet och sedan sätta igång med din utskrift.  Beroende på storlek och inställningar kan det ta ett tag, så sätt dig bekvämt och plocka fram en god bok.  Ser du att något blir fel redan tidigt i processen kan du avbryta med "Off", så slutar skrivaren arbeta efter några sekunder och du kan börja om från början.

### 4. Plocka av den utskrivna biten.
Var inte för ivrig här, när utskriften är klar kommer den utskrivna biten sitta rätt hårt på bädden tills bädden svalnat.  Vänta tills bädden är nära rumstemperatur, du kan känna efter lite försiktigt med ett finger, och när den sedan är sval borde du kunna plocka bort den utskrivna biten utan alltför stort besvär.  Är du för snabb medans bädden fortfarande är varm så finns risken att den varma plasten blir böjd.