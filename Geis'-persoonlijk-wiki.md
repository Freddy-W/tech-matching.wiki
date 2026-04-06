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
3. 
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

### Log-in pagina
Voor de log in & registratie pagina was het mijn eerste keer dat ik met MongoDB werkte, hierdoor was het veel dingen proberen en uitvogelen hoe het werkte. Nadat ik de informatie had gepost op de database, en deze ook weer terug kon halen om te checken of een user wel echt bestond, moest ik ook opslaan dat ze ingelogd waren om pagina's zoals de listing aanmaken & joinen werkend te maken. Hiervoor had ik sessions gebruikt. Sessions slaan de informatie van de user 1 dag in de cookies op, zodat ze ingelogd blijven.

### Listings pagina

### User pagina

### Reviews pagina

## 4. Evalueren

Beroepstaken en -activiteiten
Organiseert gestructureerde gebruikerstests en evaluaties met belanghebbenden, verzamelt waardevolle feedback op het product en verwerkt deze op een effectieve manier in het ontwerpproces. Reflecteert kritisch op eigen ontwerpkeuzes.

Bewijslast

    Verslag van gestructureerde evaluatiemethode

## 5. Samen ontwerpen

Ik denk dat voor dit project de samenwerking van alle 4 de kanten beter kon, voornamelijk de communicatie. We waren allemaal vaak wel bezig met het project, maar voor mij hing er niet echt een samenwerkende sfeer, en werd er ook niet super veel gepraat, tenzij het echt nodig was. Hierdoor waren er ook vaker merges die fout gingen, waardoor anderen weer hun stukje code moesten debuggen. Ik merkte dat ik en David vaak wel vaker afspraken maakte, omdat onze functies iets dichter bij elkaar lagen & omdat we elkaar sowieso vaker spreken naast school. Bij nader inzien hadden we deze afspraken misschien ook beter gewoon in de groepsapp moeten sturen. Ook hadden we een iets duidelijkere taakverdeling vanaf dag 1 moeten maken. Er was een taakverdeling aanwezig, maar deze was zo minimalistisch, dat ik soms ergens voor moest invallen omdat die functie eigenlijk helemaal niet besproken was wie die ging doen. (denk aan de review & listing functie) We hadden eigenlijk elke pagina langs moeten gaan & moeten zeggen wie die functie gaat uitwerken. 
Ook hadden we de DR & Wiki bij moeten houden. 

Individuele feedback:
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
Ik denk dat dit voor ons nog een aandachtspuntje is. Ik heb geprobeerd om dingen met GitHub Issues aan te geven wat er nog moet gebeuren/wat er fout gaat, en in elke Pull Request aangegeven wat er is verandered


## 7. Vakkundig en onderzoekend ontwerpen

Toen we bezig waren met het maken van de web-app hebben we vooral rekening gehouden met technieken zoals:
* CamelCase
* Een consistente structuur

We hebben ook rekening gehouden met:
* Gebruiksvriendelijkheid
* Visuele hiërarchie
* Een duidelijke structuur

## Conclusie
In dit project heb ik me enorm ontwikkeld in de back end. Ik heb voornamelijk leren werken met:
* MongoDB/Mongoose
* front- en back end goed samen laten werken
* ejs & node

