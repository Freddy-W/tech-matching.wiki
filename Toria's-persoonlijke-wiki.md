# Intro
Mijn functie was het filteren. Bij ons moesten de concerten gefilterd worden op de homepagina en ook de lijst met aangeboden auto's. Daarnaast heb ik ook geholpen met de header en de footer partials.

## Oriënteren en begrijpen
In de eerste fase van het project hebben we veel uitleg gekregen over wat we uiteindelijk moeten gaan maken en voorbeelden en uitleg van code met oefenopdrachten. 

We hebben 3 ideeën bedacht, namelijk:

1. Een carpool-app waar mensen die naar een concert willen met andere mensen kunnen matchen om samen naar dat concert te rijden.
2. Een website waar reizigers kunnen matchen met andere reizigers gebaseerd op de stad waar ze heen gaan. Ze kunnen matchen op de stad zelf, maar ook op activiteiten in die stad die ze leuk vinden. 
3. Mensen kunnen foto’s uploaden op een app, waardoor ze daarna kunnen matchen met andere fotograven, die dezelfde soort foto’s maken, zoals carspotting of natuurfoto’s.

We gingen zoeken naar verschillende API's en we konden de beste vinden voor de carpool naar de concerten. Die sprak ons het ook meest aan en daarom zijn we daar voor gegaan.

Daarnaast hebben we persona's gemaakt. Die zijn hieronder te zien.
[[https://github.com/Freddy-W/tech-matching/blob/main/static/images/persona.png|alt=Afbeelding van onze vier persona's]]

Onze persona’s hebben allerlei verschillende redenen waarom ze gebruik willen maken van onze website. De een heeft geen rijbewijs maar wil graag naar het concert en niet met het ov. De ander is eenzaam en wil graag een concert buddy. Of ze willen liever niet veel betalen en door mee te rijden of anderen mee te laten rijden kan je de kosten splitten.

## Conceptualiseren & verbeelden
Vervolgens hebben we ons concept verder uitgewerkt. Dat concept is terug te lezen op de algemene wiki. Ook hebben we een eerste schets gemaakt aan de hand van de job stories en persona's:
[[https://github.com/Freddy-W/tech-matching/blob/main/static/images/eersteschets.png|alt=Afbeelding van onze eerste schermen]]
Dit was onze eerste schets. Daarin hebben we de basis van onze schermen laten zien. Na het maken van de eerste schets/wireframes hebben we een nieuwe versie gemaakt:
[[https://github.com/Freddy-W/tech-matching/blob/main/static/images/tweedeschets.png|alt=Afbeelding van tweede versie schermen]]
Dit was onze tweede versie van de schermen en hebben we kleur toegevoegd. Bij deze schermen vonden we dat het een beetje te veel blauw was, dus hebben we in onze uiteindelijke versie wat meer groen toegevoegd. Dat is hieronder te zien.
[[https://github.com/Freddy-W/tech-matching/blob/main/static/images/derdeschets.png|alt=Afbeelding van onze definitieve schermen]]
Dankzij deze schermen konden we goed verder met het programmeren van onze website.

## Prototypen & uitwerken
Nadat we de schermen gemaakt hebben ben ik verder gegaan met het coderen. Ik deed met name het filtergedeelte. Dus het filteren van de concerten op de homepagina en het filteren van de buddy's, waarbij je mee kan rijden.

Hier is wat javascript van het filteren op de buddypagina:
<img width="505" height="482" alt="image" src="https://github.com/user-attachments/assets/cf545ba9-cbcc-4c9b-bcf0-7bf57fb0eebe" />
Met deze eventlisteners en functies kan je het menu open en dicht doen. Dat werkt ook zo op de homepagina. Dus als je op de filterbutton klikt dan gaat het menu open. En als je dan op de annuleerbutton drukt, sluit je het menu zonder filters toe te passen. En als je op de zoek button drukt passen de filters wel toe. 

<img width="813" height="650" alt="image" src="https://github.com/user-attachments/assets/c74a45c9-1260-489d-a9d6-909ad7f4b0ee" />
Hier pas ik de filters toe. Daarbij heb ik gebruik gemaakt van een aantal websites, die heb ik er in Visual Studio Code bijgezet. En de codepen met de oefenopdracht van list.js. 

!search || search.length < 2 || artist.includes(search); zorgt ervoor dat het leeg mag zijn, minder dan twee letters mag hebben, of de volledige naam mag zijn. Voor de plaats geld hetzelfde.

geselecteerd.length === 0 || geselecteerd.includes(genre); Als er niks geselecteerd is dan mag alles, anders telt alleen het geselecteerde.

<img width="869" height="180" alt="image" src="https://github.com/user-attachments/assets/87b2cc59-0a4f-4173-baa7-4fe11026c78c" />
Deze functie zorgt ervoor dat als er niks over blijft na het filteren je dat te zien krijgt. 

<img width="499" height="581" alt="image" src="https://github.com/user-attachments/assets/636d63b3-bae6-4981-bb37-a4c5f1922fb4" />
Voor het filteren op de buddy pagina werkte het vrijwel hetzelfde. Je filtert nog steeds op plaats en op brandstof. En op naam van de gebruiker.

## Evalueren
Het prototype voldoet aan de belangrijkste voorwaarden die we hadden opgesteld. Onze gebruikers kunnen namelijk:

Een account aanmaken en inloggen.
Ritten aanmaken en joinen.
Reviews plaatsen en bekijken.
Navigeren tussen de verschillende pagina's.
Filteren op de concerten en buddy's.

Het product sluit ook aan op de behoeften van onze persona’s:

De gebruikers die geen auto hebben kunnen gemakkelijk een concert selecteren en daarna beschikbare ritten bekijken en vergelijken. En de gebruikers die juist een auto aan willen bieden kunnen dat ook gemakkelijk doen en zien wie er mee gaat.

## Samen ontwerpen
Dit onderdeel vond ik minder goed gaan. We waren bijna elke les niet compleet en konden daardoor minder goed met elkaar wat en hoe we het gingen doen. Wel reageerden degene die er niet waren op de vragen van anderen en zeiden meestal vantevoren dat ze er niet zouden zijn. Aangezien je soms moest wachten voordat je verder kon met je eigen functie is dat wel vervelend. Ik deed zelf het filteren en dat kon ik pas goed laten werken als de API gekoppeld was en de lijst er was.

Daarnaast werd er aan het begin niet goed genoeg rekening gehouden met dat als je iets aanpast, het kan dat een andere functie niet werkt. Dat is denk ik bij iedereen wel eens gebeurd en ook door iedereen gedaan. Dichter naar het einde ging het wel beter gelukkig, en werd er vaak gezegd als ze iets gemercht hadden en gevraagd of het nog werkte. Dat vond ik wel erg fijn en hadden we eigenlijk al eerder moeten doen.

## Individuele feedback
Frederique
Tip: Probeer eerder om hulp te vragen, nu was je telkens lang bezig en kwam je er niet helemaal goed uit. En door dan sneller om hulp te vragen kan je ook sneller door met het volgende en blijft het leuker. Vaak als ik vroeg of het lukte zei je nee, maar wilde je niet om hulp vragen.

Top: Je nam veel initiatief bij de concepten. Je was heel vaak aanwezig bij de lessen en hield ons op de hoogte als we er niet waren en wat belangrijks hadden gemist. Dat vond ik heel erg fijn.

Geis
Tip: Houd ons iets meer op de hoogte waar je mee bezig bent, zodat jij niet alles hoeft te doen. En probeer eerst te vragen of het lukt en niet zomaar iemand anders functie over neemt.


Top: Werkt hard en bereidt om extra taken op je te nemen. Hielp veel mee als iemand een vraag had en reageerde snel.

David
Tip: Minder uitstellen, vaak als we wat vroegen zei je ik doe het zo en dan was het de volgende les nog niet gedaan, maar naarmate het einde in zicht kwam ging het wel sneller.

Top: Functies goed uitgewerkt.

Mezelf
Tip:
Ik had misschien eerder kunnen vragen of ik nog ergens mee kon helpen, in plaats van afwachten. 

Top:
Ik heb mijn functie op tijd afgekregen en ben blij met het eindresultaat.

## Professioneel en georganiseerd ontwerpen
We hebben niet echt een projectplanning gemaakt, maar dat was achteraf wel handig geweest. Want naast de verdeelde functies waren nog een aantal overige pagina's die we beter hadden kunnen verdelen. En we hadden beter de wiki en het proces bij moeten houden, maar dat hebben we niet goed genoeg gedaan.

## Onderzoekend en vakkundig ontwerpen
Wij hebben dankzij onze schermen in figma redelijk consistent kunnen ontwerpen. Daardoor was de achtergrond kleur hetzelfde, net als uiteraard de header en footer en tekstkleur. Ook hebben we een wiki opgesteld met de richtlijnen van het coderen. Belangrijkste dingen daarvan waren het gebruik maken van camelCase en ;. Ik heb geprobeerd goede altteksten te schrijven. 

De volgende keer met zo'n project wil ik beter letten op de WCAG-richtlijnen.

## Conclusie
In de loop van het project vond ik de samenwerking steeds beter gaan. En eigenlijk hadden we daar in het begin beter op moeten evalueren en beter bespreken, want dan hadden we het vanaf begin af aan al beter kunnen doen.