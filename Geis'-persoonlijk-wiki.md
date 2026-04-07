# Intro
Op deze wiki omschrijf ik mijn ontwikkeling en proces bij Project Tech. Dit laat ik zien door middel van de CMD-Competenties.

Voor dit project hebben wij een webpagina gemaakt waarop je samen met andere concertliefhebbers naar een evenement kan rijden (carpoolen). In het groepje was ik niet per se een leider, maar kwam ik vaak wel met het initiatief om wat toe te voegen of aan te passen, of om ergens mee te helpen waar dat nodig was. Mijn taken waren voornamelijk de:
* Login & registratie pagina.
* User pagina.
* Review's laten zien & aanmaken
* Listings maken & joinen.
* CSS voor index, gekozen-concert & listings.

## 1. Oriënteren en begrijpen

Op het begin van ons proces moesten wij een idee bedenken waarop we onze website gingen baseren. Hier kwamen de 3 volgende ideeën uit:
1. Een carpool app voor concerten
2. Een stedentrip app, waar je een route uitgestippeld krijgt op basis van de aangegeven eisen. (musea, concerten etc)
3. Een fotografie app, waar mensen op basis van hun type fotografie (carspotting, natuurfoto's) kunnen afspreken & afspreken om samen foto's te maken.

Uiteindelijk hebben we voor het eerste idee gekozen. Deze sprak ons het meeste aan en hadden we al een goed idee wat voor API we ervoor konden gebruiken.

Vervolgens hebben we gekeken naar gebruikersbelangen. Hierbij hebben we 2 persona's gemaakt: de bestuurder & de passagiers. Hier kwam voornamelijk uit dat de passagiers zo makkelijk mogelijk hun concert & een auto willen vinden om mee te gaan. Dit kan bijvoorbeeld door middel van logische filters & een duidelijke & intuïtieve UI. Ook moeten ze alle listings goed kunnen vergelijken zodat ze de meest voordelige kunnen kiezen. De bestuurders willen zo makkelijk mogelijk hun listing toevoegen aan de app, en duidelijk zien wie meegaat, en waar ze dan heen moeten om hun op te halen. We hebben ook nog Job Stories gemaakt, deze staan in de algemene wiki.

## 2. Conceptualiseren & verbeelden

Op basis van de gebruikerseisen & Job Stories, zijn we bezig gegaan met een Lo-fi schets van onze web app. Hier waren we echt alleen bezig met de indeling & werking van de app. We waren hier aan het bedenken hoe de bestuurders hun auto zo makkelijk mogelijk hun auto kunnen toevoegen, en hoe de passagiers zich vervolgens makkelijk aan deze listing kunnen toevoegen, hier was ik best actief mee bezig. Uiteindelijk hebben we ervoor gekozen om de gebruiker een optie te geven als ze een concert hebben geselecteerd om hun auto aan te bieden, of juist een auto te zoeken.
[[https://github.com/Freddy-W/tech-matching/blob/main/static/images/app-1.png|alt=app design 1]]
[[https://github.com/Freddy-W/tech-matching/blob/main/static/images/app-2.png|alt=app design 2]]

## 3. Prototypen & uitwerken
Na het afronden van het concept & het design ben ik begonnen aan de log in & registratie pagina. Hiervoor moest ik data sturen van en naar de database; op het begin was dit best wel lastig om onder de knie te krijgen, maar na wat YouTube video's kijken, websites zoals stack overflow & de wiki van MongoDB bekijken, heb ik gekozen om **Mongoose** te gebruiken. Ook heb ik er natuurlijk voor gezorgd dat de wachtwoorden op een veilige manier bewaard worden door middel van **bcryptjs**. Deze encrypt de wachtwoorden en slaat deze op in de database. 
We hebben met het groepje afgesproken dat we beginnen met puur en alleen functionaliteit van de pagina. De CSS komt pas als laatste aan kaart, zodat eerst alles goed werkt voordat we het er goed uit laten zien. 
Een van de grootste dingen waar ik tijdens het coderen tegen aanliep was de juiste info meegeven naar de volgende pagina (listing id, event id, user id vooral). Hierdoor was het veel worstelen met variabelen doorgeven aan de volgende pagina & deze op de juiste manier laten zien.
Mijn favoriete pagina om te maken was de individuele listings pagina, hier kwam toch alles samen waar ik aan had gewerkt, en dat maakte het heel fijn om aan te werken


### Log-in/registratie pagina
Voor de log in & registratie pagina was het mijn eerste keer dat ik met MongoDB werkte, hierdoor was het veel dingen proberen en uitvogelen hoe het werkte. Nadat ik de informatie had gepost op de database, en deze ook weer terug kon halen om te checken of een user wel echt bestond, moest ik ook opslaan dat ze ingelogd waren om pagina's zoals de listing aanmaken & joinen werkend te maken. Hiervoor had ik sessions gebruikt. Sessions slaan de informatie van de user 1 dag in de cookies op, zodat ze ingelogd blijven.

<img width="674" height="430" alt="image" src="https://github.com/user-attachments/assets/dfbffb84-d27d-4966-bfca-5e09371be672" />
<img width="741" height="541" alt="image" src="https://github.com/user-attachments/assets/1b5f1add-2379-4d32-bf5b-3767975c3f75" />

### User pagina
Na het maken van de Log-in en registratie pagina hield ik mij bezig met de user pagina. Hier moest alle informatie komen van de user, en moest de user deze ook aan kunnen passen. Hier was het eigenlijk een kwestie van de data uit de database meegeven aan de .ejs, zodat ik deze vervolgens kon callen in het ejs bestand zelf. Dit was uiteindelijk gelukt, en deed hij het ook als je op iemand anders profiel klikte op bijvoorbeeld de listing.
 
<img width="587" height="313" alt="image" src="https://github.com/user-attachments/assets/3cdf1e10-8734-46d5-b02f-c6007fad76f5" />

### Listings pagina
De listings pagina was een stuk lastiger, want er kwamen ineens een heleboel samen zoals de event id, user id, en nog alle andere users. Ik heb hiervoor gekozen om alle event data constant in de URL mee te geven, en wanneer je op een listing klikt, hij alleen de listing id meegeeft.

<img width="908" height="587" alt="image" src="https://github.com/user-attachments/assets/34e28ead-10c8-4448-ad6d-25e591b36990" />
<img width="947" height="409" alt="image" src="https://github.com/user-attachments/assets/270f8c7b-11e5-403c-b86d-401c6a63a06d" />
<img width="675" height="359" alt="image" src="https://github.com/user-attachments/assets/8c0da0d0-011f-459f-9a58-9be7ac115463" />

Ook hebben we een losse pagina per listing, hier kan je informatie zien van passagiers en de listing joinen.
<img width="688" height="506" alt="image" src="https://github.com/user-attachments/assets/a9f32355-f8c1-435e-ad95-b969615ca7ed" />


### Reviews pagina
De reviews pagina was best wel straigth forward, alleen moest ik ervoor zorgen dat er een duidelijk verschil was tussen de "reviewer" en "reviewee", hier had ik nog niet super erg over na gedacht van te voren, maar dit is uiteindelijk gelukt door de userid van de session te pakken voor de reviewer, en de userid uit de url voor de reviewee. Hierna is het simpelweg gewoon data sturen naar de database, om deze later op het profiel te laten zien. Ook heb ik hier een gemiddeldeReview bij geintegreerd, waardoor er een gemiddeld aantal sterren tevoorschijn komt.

<img width="1029" height="452" alt="image" src="https://github.com/user-attachments/assets/84cee159-427f-4534-8e7c-031bb0ae1c1a" />


### Middleware
Om ervoor te zorgen dat de username linksboven op elke pagina te zien is, een kleine toevoeging, maar wel fijn voor UX. Hiervoor heb ik de wiki van express gebruikt om het te laten werken.
<img width="575" height="298" alt="image" src="https://github.com/user-attachments/assets/6e24c42a-da31-47cd-997e-2c37f849fd20" />

## 4. Evalueren

Tijdens het project heb ik constant geëvalueerd en vergeleken of het product voldeed aan de gestelde randvoorwaarden en gebruikersbehoeften.

### voldoet het prototype aan de randvoorwaarden?

Het prototype voldoet aan de belangrijkste randvoorwaarden die we vooraf hadden opgesteld. Gebruikers kunnen:

* Een account aanmaken en inloggen
* Listings (ritten) aanmaken en joinen
* Reviews plaatsen en bekijken
* Navigeren tussen concerten, listings en profielen

Daarnaast sluit het product ook goed aan op de behoeften van onze persona’s:

* Passagiers kunnen eenvoudig een concert selecteren en beschikbare ritten bekijken en vergelijken
* Bestuurders kunnen relatief eenvoudig een rit aanmaken en zien wie er meegaat


Daarnaast heb ik ook de app vaak zelf getest, in het proces en aan het einde van het proces. 
Ik heb alsof ik een van de persona's getest, hierdoor kon ik goed zien wat er nog toegevoegd en verbeterd moest worden. Hierdoor ben ik op functies zoals reviews gekomen.
Ik heb ook informeel bij vrienden en familie getest om te kijken hoe mensen zonder enige ervaring binnen onze app de app intuïtief zouden gebruiken.
Dit heeft mij enorm geholpen met de functies uitbreiden & verbeteren.

Als volgende iteratie zou ik denk ik sowieso beginnen bij profielfoto's toevoegen. Deze wilde ik toevoegen, maar was ik helaas niet aan toegekomen. Ik zou ook kijken wat voor meer filters we kunnen toevoegen om het nog specifieker te maken waarvoor je zoekt. Ook zou ik een iets meer aandacht aan de branding en stijl van de app geven, want ik vind hem nu nog best wel kaal op sommige plekken. Het is heel functioneel. UX verbeteringen zoals feedback als je op een knop klikt, of iets aanmaakt zoals een listing zou ook mooi zijn.

## 5. Samen ontwerpen

Ik denk dat voor dit project de samenwerking van alle 4 de kanten beter kon, voornamelijk de communicatie. We waren allemaal vaak wel bezig met het project, maar voor mij hing er niet echt een samenwerkende sfeer, en werd er tijdens de lessen ook niet super veel gepraat, tenzij het echt nodig was. Hierdoor waren er ook vaker merges en pull requests die fout gingen, waardoor anderen weer hun stukje code moesten debuggen. Het debuggen is natuurlijk wel een onderdeel van samenwerken, maar vaak was het door te communiceren te vermijden. Ik merkte dat ik en David vaak wel vaker afspraken maakte, omdat onze functies iets dichter bij elkaar lagen & omdat we elkaar sowieso vaker spreken naast school. Bij nader inzien hadden we deze afspraken misschien ook beter gewoon in de groepsapp moeten sturen.

Ook hadden we een iets duidelijkere taakverdeling vanaf dag 1 moeten maken. Er was een taakverdeling aanwezig, maar deze was zo minimalistisch, dat ik soms ergens voor moest invallen omdat die functie eigenlijk helemaal niet besproken was wie die ging doen. (denk aan de review & listings functie) We hadden eigenlijk elke pagina langs moeten gaan & moeten zeggen wie die functie gaat uitwerken. 
Ook hadden we de DR & Wiki terwijl we aan het werk waren bij moeten houden. 

## Korte individuele feedback:
### **Freddy**:
Tip: Probeer meer te communiceren waar je mee bezig bent, of je hulp nodig hebt, want dit kon ik vaak niet helemaal aflezen. Ook iets meer initiatief/enthousiasme te tonen om een andere functie te maken.

Top: Kwam in de conceptfase met veel iteraties van alles. verschillende logo's, fonts, kleuren en vroeg hier ook heel goed onze mening om zodat het een communale beslissing is.
### **David:**
Tip: Iets meer intiatief tonen om nog verdere functionalietiten uit te werken.

Top: Werkte goed en snel aan de API, en nam een functie aan als je aan hem vroeg om te helpen.
### **Toria:**
Tip: Iets meer aangeven of je iets van ons nodig hebt, of dat we door moeten werken. Voor mijn gevoel zijn filters iets wat best wel laat in het proces gemaakt kan worden, omdat best wat al op zijn plek moet staan om het goed te kunnen laten werken. En ook meer communiceren waar je mee bezig bent enz.

Top: Deed haar deel altijd wel gewoon goed en reageerde vaak best snel als dat nodig was

Dit zijn tips/tops die ik mezelf zou geven.
### **Geis:**
Tip: Beter communiceren of je hulp nodig hebt, of aangeven dat iemand een functionaliteit moet overnemen & vaker terugkoppelen bij het team.

Top: Ik probeerde meer initiatief te tonen tijdens het project.

## 6. Professioneel en georganiseerd ontwerpen
Ik denk dat dit voor ons nog een aandachtspuntje is. Ik heb geprobeerd om dingen met GitHub Issues aan te geven wat er nog moet gebeuren/wat er fout gaat, en in elke Pull Request aangegeven wat er is veranderd, maar hier was uiteindelijk niet super veel mee gedaan.
We werkte wel allemaal in een losse branche, dus dat was wel fijn. Dan liep je elkaar niet zo erg in de weg tijdens de pulls.
<img width="1260" height="385" alt="image" src="https://github.com/user-attachments/assets/431a11a2-9399-46b5-9e07-ed3a15994882" />


## 7. Vakkundig en onderzoekend ontwerpen

Toen we bezig waren met het maken van de web-app hebben we vooral rekening gehouden met technieken zoals:
* CamelCase
* Een consistente structuur
* security (wachtwoorden encrypten)
* WCAG-richtlijnen (tot hoeverre dat kon)

We hebben ook rekening gehouden met:
* Gebruiksvriendelijkheid
* Visuele hiërarchie
* Een duidelijke structuur

## Conclusie
In dit project heb ik me enorm ontwikkeld in de back end. Ik heb voornamelijk leren werken met:
* MongoDB/Mongoose
* front- en back end goed samen laten werken
* ejs & nodejs

