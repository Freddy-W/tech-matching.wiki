# Intro
Hier ga ik a.d.h.v. de CMD-competenties mijn eigen ontwikkelingen en mijn proces belichten tijdens Project Tech.

Tijdens dit project zijn wij bezig geweest met het maken van een website/applicatie waar gebruikers met elkaar gematched kunnen worden. Op onze website gaat dit over het bijwonen van- en reizen naar concerten. Gebruikers worden gematched op de concerten die zij willen bezoeken en zo kunnen ze aangeven dat ze met andere gebruikers mee willen rijden, of dat ze zelf een auto aanbieden om mensen mee te nemen. Ik zou zelf niet zeggen dat ik een hele grote rol had binnen de groep, maar ik heb mijn taken wel uitgevoerd waar dat nodig was. Vooral in de concepten had ik een grote rol, en ik heb ook veel technische dingen uitgezocht rondom API’s en het verwerken van data.

Mijn taken tijdens dit project:

Events weergeven a.d.h.v. de Ticketmaster API
Events van één artiest opzoeken a.d.h.v. de Ticketmaster API
De afstand tot een concert vanaf de gebruiker a.d.h.v. de OpenRouteServices API
De afstand van driver - passagiers - concert - passagiers - driver bereken a.d.h.v. de ORS API
Met de laatste twee functies een kosten berekening maken per concert en auto a.d.h.v. beide API's.
Filter systeem maken op basis van genre/plaats/datum (frontend filtering met List.js)
Data doorgeven tussen pagina’s zoals gekozen concert → auto aanbieden → listings

## 1. Oriënteren en begrijpen

Het project begon met het bedenken van een concept voor onze website. Wij kwamen eerst op drie ideeën uit:

Stedentrip app (matchen op stad en activiteiten binnen deze stad)
Carpool app voor concerten (matchen op concert)

We hadden eerst gekozen voor het stedentrip concept, maar na lang zoeken naar een goede API hebben we deze niet gevonden en hebben we dus besloten een ander concept uit te werken. Dit was wel even jammer omdat we al een beetje in dat idee zaten, maar het was ook meteen een goede les dat je concept soms pas echt werkt als je de juiste techniek en data ervoor hebt.

Vervolgens zijn we gaan kijken naar de producteisen. Een aantal producteisen waren:

Concerten kunnen zoeken
Filteren op soort concerten
Concerten kunnen opslaan
Locatie van concert kunnen zien
Matchen met gebruikers die naar een zelfde concert gaan

Ik heb mijzelf vooral verdiept in de werking van een API en hoe we dit konden gebruiken voor ons project. Ik heb gekeken naar verschillende API's en hoe deze toepasbaar zouden zijn op ons project. Ik heb hier onderzoek naar gedaan en heb uiteindelijk ook de taak gekregen om dit uit te werken voor ons project. Vooral Ticketmaster was een logische keuze omdat je daar direct events, venues en data zoals datum/tijd uit kon halen. Wel merkte ik snel dat je met API’s vaak onverwachte data terugkrijgt (zoals parkeer-tickets en permits die tussen de concerten stonden), waardoor je moet nadenken over filtering en foutafhandeling.

Daarnaast vond ik het in deze fase ook belangrijk om te begrijpen wat een gebruiker nou echt nodig heeft. Je kan technisch heel veel bouwen, maar als de gebruiker niet snel een concert kan vinden of niet weet wat het kost om mee te rijden, dan werkt de app eigenlijk niet.

## 2. Conceptualiseren & verbeelden

Ook hebben we job stories opgesteld voor ons concept. Hiermee konden voor onszelf duidelijk krijgen wat belangrijk is voor onze gebruiker. Zo zijn we achter een aantal punten gekomen. Zo is het belangrijk dat een gebruiker zonder moeite een concert kan vinden, en niet eerst door allerlei ingewikkelde stappen heen moet. Ook vonden we het belangrijk dat de gebruiker snel kan zien of het überhaupt handig is om met iemand mee te rijden, en wat de afstand/kosten ongeveer zijn.

In deze fase was ik vooral bezig met de structuur van de app. Bijvoorbeeld: hoe gaat een gebruiker van “concert zoeken” naar “concert kiezen” en daarna naar “auto zoeken” of “auto aanbieden”. Hier kwam ook het probleem naar voren dat je heel veel data moet doorgeven tussen pagina’s (eventId, venue, city, image etc.). Dat klinkt simpel maar dit werd later in de code best een groot punt, omdat je steeds opnieuw moest nadenken: waar komt deze data vandaan en hoe blijft het kloppen als je via een andere route navigeert?

Ook hebben we lo-fi schetsen gemaakt, dit hielp vooral om het filtergedeelte logisch neer te zetten. Ik vond dit zelf belangrijk omdat filters vaak het verschil maken tussen een fijne app en een frustrerende app. Als je 100 concerten laat zien zonder filters dan is het niet bruikbaar.

## 3. Prototypen & uitwerken

Na het design en het concept zijn we begonnen met het bouwen. We hadden als groep afgesproken om eerst met functionaliteit bezig te gaan, en de styling pas later te doen. Dit vond ik een goede keuze omdat het project technisch al best lastig was.

### Ticketmaster API (events ophalen)

We hebben eerst nog de API van Bandsintown geprobeerd. Die werkte wel, maar alleen met counts en bepaalde links. We konden daar niet alle informatie van één event zomaar weergeven. Het duurde erg lang voordat ik dit doorhad helaas. Daarom zijn we overgestapt op de Ticketmaster API.

De Ticketmaster API werkte aanzienlijk beter. Ik kwam er wel snel achter dat de response van Ticketmaster best groot en rommelig is. Je moet dus goed kijken waar de data zit (_embedded.events) en je moet ook foutafhandeling maken voor het geval dat _embedded niet bestaat.

Ook heb ik een endpoint gemaakt om standaard events te tonen op de homepagina, zodat de pagina niet leeg is totdat je iets invult. Dit was een duidelijke verbetering voor UX. Het zag er meteen proffesioneler uit als je default events kon zien als je de site opent. Ik heb dit gedaan met /events en dat direct laten laden via window.onload in de frontend.

Een probleem dat ik tegenkwam was dat Ticketmaster soms events teruggeeft zoals “Parking Permit” of “Comfort Seats”. Dat zijn geen events die wij per se weer willen geven, want het gaat bij ons alleen om het concert waar de gebruiker heen gaat. Uiteindelijk heb ik dit opgelost door filtering toe te passen op basis van woorden in de eventnaam. Dit vond ik wel leerzaam omdat ik hierdoor zag dat je niet klakkeloos een API kan gebruiken zonder soms zelf logica toe te moeten passen.

### Events zoeken op artiest

Daarna heb ik de artiest zoekfunctie gemaakt. Hierbij kwam ik erachter dat encoding belangrijk is, omdat spaties en speciale tekens anders je URL kapot maken. Dus moest ik encodeURIComponent() gebruiken. Ook moest ik in de backend goed opletten dat het endpoint correct werkte en geen errors gaf. Dit was vooral veel debuggen met console logs en kijken waar de fout zat. Soms zat de fout op hele simpele dingen als typfouten of de script.js juist linken.

### OpenRouteService API (afstand berekenen)

Een van mijn lastigste maar ook meest interessante taken was het toevoegen van OpenRouteService. Hiermee kon ik afstanden berekenen tussen adressen. Eerst moest ik leren hoe geocoding werkte: dus van adres → latitude/longitude. Daarna kon ik pas routes berekenen met de directions endpoint.

Hier was ik erg lang mee bezig en had ik ook problemen die vaker voorkwamen zoals:

* Sommige adressen die niet gevonden worden of verkeerd geïnterpreteerd worden
* Je moet blijkbaar goed opletten dat je lon/lat volgorde klopt
* Foutafhandeling als de API niks teruggeeft

Ik heb uiteindelijk functies gemaakt zoals geocodeAddress() en getDistanceKm() die ik kon hergebruiken. Dit vond ik een goede oplossing omdat ik anders telkens dezelfde code zou schrijven.

Later heb ik een uitgebreidere route gemaakt waarbij de bestuurder eerst langs passagiers rijdt, dan naar het concert, en daarna weer terug via dezelfde passagiers. Dat zou in een echte situatie het meest realistisch zijn, dus voor de kostenberekening was dit wel nodig. Dit was best ingewikkeld omdat je met een array van coördinaten moest werken, en die in de juiste volgorde moest zetten.

Uiteindelijk heb een volgorde gebruikt als deze (afhaneklijk van het aantal passagiers):

driver -> passenger 1 -> passenger 2 -> passenger 3 -> concert -> passenger 3 -> passenger 2 -> passenger 1 -> driver

Hierdoor kon ik een totale afstand berekenen voor de hele rit. Dit was een van de onderdelen waar ik wel trots op was, omdat het in het begin heel lastig voor mij leek en uiteindelijk toch werkte. Ik heb hier heel veel tijd in moeten steken en veel errors moeten oplossen, dus toen het uiteindelijk echt werkte was ik daar wel heel blij mee (ondanks dat je de route niet eens echt kan zien).

### Kosten berekening

Toen de afstand berekening werkte, kon ik ook de kosten berekening toevoegen. Ik heb samen met Geis een formule gemaakt gebaseerd op:

afstand / 15 (gemiddeld verbruik auto)
brandstofprijs (bijv. €2,59)
winstmarge (x 1,20)

Ook moest ik dit netjes afronden op 2 decimalen met toFixed(2) zodat de prijs er professioneel uitziet. Eerst had ik getallen met 10 decimalen, dat ziet er niet netjes uit.

Hier liep ik ook tegen het probleem aan dat ik ineens NaN kreeg. Dit kwam uiteindelijk omdat bepaalde waarden niet bestonden of als string binnenkwamen. Dit was een moment waar ik echt geleerd heb om altijd data te checken voordat je ermee gaat rekenen.

## 4. Evalueren

Tijdens het project heb ik veel getest door simpelweg de hele flow zelf te doorlopen. Bijvoorbeeld:

Concert kiezen -> auto aanbieden -> listing bekijken -> afstand berekenen -> kosten tonen

Hierdoor merkte ik snel waar dingen mis gingen, zoals lege pagina’s, verkeerde routes, of verkeerde filtering. Vooral bij de API’s moest ik constant checken of de response nog hetzelfde was en of de data niet ineens leeg bleef.

Ik vond het project soms frustrerend omdat fouten vaak niet meteen duidelijk waren. Bijvoorbeeld een simpele 500 error kon komen door iets kleins zoals een ontbrekende parameter, of een verkeerd teken in een API key. Ik heb zelfs gehad bij mijn kosten berekenen functie dat hij het al een tijdje deed, maar dat door een andere commit de script.js niet meer gelinkt was aan de juiste pagina. Daardoor kreeg ik geen foutmelding in de console, maar wist ik dus ook niet wat er mis ging. Maar ik heb hierdoor wel geleerd hoe belangrijk debugging is en hoe je stap voor stap problemen moet oplossen.

### Voldoet het prototype aan de randvoorwaarden?

Ik vind dat het prototype grotendeels voldoet aan de randvoorwaarden. Gebruikers kunnen:

* Concerten zoeken en filteren
* Concerten bekijken en selecteren
* Concerten opslaan op een account
* Een auto aanbieden of een auto zoeken
* Afstanden en kosten zien

De grootste toegevoegde waarde van mijn werk zit vooral in de afstand/kosten berekening, omdat dat belangrijk ka zijn om te beslissen of ze met iemand mee willen rijden.

### Wat zou ik verbeteren als volgende iteratie?

Als ik meer tijd had, zou ik vooral kijken naar:

* Betere foutmeldingen voor de gebruiker (i.p.v. alleen "... is niet beschikbaar") want hierdoor zag ik zelf soms ook niet wat er fout ging.
* Caching van API calls zodat je niet telkens opnieuw hoeft te geocoden, dat voelde als onnodig extra werk maar ik wist nu niet hoe dat anders had gekund.
* Betere filtering op Ticketmaster zodat je nog minder ruis terugkrijgt zoals parking permits of andere soorten seats.
* Een betere map functie zodat gebruikers letterlijk kunnen zien waar het concert is op een kaart.

Ook zou ik het mooi vinden om de kostenberekening dynamischer te maken, bijvoorbeeld gebaseerd op benzineprijs die automatisch geupdate wordt, of op het type auto dat de bestuurder invult. Dat wil dan wel zeggen dat er waarschijnlijk nog een andere API bij moet komen, en dan werd het voor nu te rommelig.

## Samen ontwerpen

De samenwerking dit Project vond ik af en toe wat moeizaam gaan. Geis en ik zijn wat "aanweziger" dan Toria en Freddy. Hierdoor is de dynamiek in de groep gelijk wat anders. Geis en ik zijn er niet altijd bij de lessen geweest, Toria en Freddy wel. Ondanks dat had ik het idee dat Geis en ik wel ons steentje bijdroegen en met onze eigen ideeën en initiatieven kwamen. 

De communicatie was niet sterk vond ik zelf. We waren erg afwachtend en gingen soms pas op het laatste moment keuzes maken of aan het werk. Er was in de werkgroepen ook weinig verbale communicatie, meer via de groepsapp. Hier had ik zelf ook wat van kunnen zeggen, maar heb dat niet gedaan. Geis en ik spreken elkaar al vaker buiten school, dus soms besproken wij ook dingen buiten de groep om. Dat was niet heel handig, want dan betrek je niet de hele groep bij alle keuzes/beslissingen.

De taakverdeling was vrij snel (via de groepsapp) gemaakt en deze was ook duidelijk. Er werd veel individueel gewerkt aan functies. Contact of vragen kwam eigenlijk alleen als er iets niet werkte en dit opgelost moest worden. Ik vind absoluut niet dat ik het meest heb gedaan, maar als er iets niet werkte kwam dat wel altijd bij Geis of mij te liggen. Dat vond ik soms wel vervelend. Over het algemeen zijn er geen vervelende dingen voorgevallen en verliep de samenwerking niet proffessioneel, maar uiteindelijk wel prima.

## Individuele feedback

### Freddy
Tip: Probeer meer te vragen als iets lastig is of als iets niet lukt. Je was soms erg lang bezig met een functie die misschien minder lang kon duren. Wees niet bang om hulp te vragen. Er kwam weinig communicatie vanuit jou en dat maakt het soms lastig om samen te werken of te helpen.

Top: Je nam goed initiatief bij de concepten. Je was altijd aanwezig bij de les en je noteerde dit ook goed en kon dit vervolgens terugkoppelen aan de groep. Dat was heel fijn! Ook met het ontwerp was je veel bezig, top.

### Toria
Tip: Probeer soms zelf te kijken wat er mis gaat als iets niet werkt. Ik had het idee dat als er iets even niet werkte de vraag gelijk in de groep kwam en dat Geis of ik dat op moest lossen. Ook als iets niet jouw functie is kan het wel goed zijn om er zelf even naar te kijken.

Top: Je functies waren goed uitgewerkt en je deed alles op tijd, dat was fijn. Je was ook altijd bij de lessen en was daardoor goed op de hoogte.

### Geis
Tip: Update de groep soms wat meer waar je mee bezig bent. Je werkt snel en hebt soms weinig geduld. Probeer eerst aan groepsgenoten te vragen hoe het gaat met het werken aan hun functie en hoe lang het nog duurt, voordat je zelf besluit de functie over te nemen.

Top: Werkt hard en zorgvuldig. Als er een vraag was in de groepsapp zat jij er bovenop. Je werkte alles snel uit en nam ook snel nieuwe taken op.

### David
Tip: Minder uitstellen en meer initiatief tonen. Soms heb ik best ideeën over bepaalde onderwerpen, maar ik kan erg afwachtend zijn. Mijn aanwezigheid in de les was ook erg matig omdat ik ook erg druk was met omstandigheden buiten school. Betere communicatie vanuit mijn kant hierover was wel goed geweest. Het duurde ook wat lang voordat ik helemaal opgestart was bij dit project.

Top: Functies zijn goed uitgewerkt en heb uiteindelijk veel kunnen helpen met foutafhandelingen.

## 6. Professioneel en georganiseerd ontwerpen

Voor onze hele groep ging dit denk ik nog niet zo goed. We deden alles een beetje met verbale afspraken en uit de losse pols. We hadden geen schema, geen afgesproken deadlines, geen document waarin we de voortgang bij hielden. Uiteindelijk deden we gewoon wat we dachten dat op dat moment nodig was. Dit werkte wel, maar het was niet professioneel en het had een stuk efficiënter gekund denk ik. 

We hebben weinig feedback aan elkaar gevraagd of gegeven. Iedereen was erg individueel bezig met het project. We waren niet erg georganiseerd bezig en hier zat dan ook veel ruimte voor verbetering. voor een volgende keer kunnen we beter een goede planning maken met deadlines, een document opstellen waarin we de voortgang bij kunnen houden en beter communiceren over wie waar mee bezig is en hoe dat gaat.

## .7 Vakkundig en onderzoeken ontwerpen

Ook hier hebben we een aantal steekjes laten vallen. Omdat we minder georganiseerd bezig waren zijn we ook minder bezig geweest met richtlijn en toegankelijkheid. Ik denk dat dit komt omdat we het een en ander al best lastig vonden en daarom deze punten zo laat mogelijk pas wilde behandelen. Hierdoor is er bijna niet gekeken naar het opschonen van de code, toegankelijkheid of linters.

Waar we wel goed en duidelijk naar gekeken hebben zijn:
* camelCase gebruiken
* Consistente en duidelijke structuur
* Happy flow
* Duidelijke informatie weergeven
* Gebruiksvriendelijkheid

## Conclusie

Door externe omstandigheden heb ik mij tijdens dit project niet ingezet zoals ik dat helemaal had gewild. Er waren ook zeker momenten dat ik meer intitiatief had kunnen tonen, of wat meer mijn handen uit de mouwen had kunnen steken, maar dit niet heb gedaan. Achteraf kan ik hier van balen, maar daar is nu helaas niet veel meer aan te doen. 

Toch ben ik trots op wat wij als team hebben neergezet en hoe het er allemaal uit is komen te zien. Ik heb mijzelf op het gebied van tech ook erg ontwikkeld. Dit vooral op het gebied van API's, Javascript en de communicatie tussen frontend en backend.


