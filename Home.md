# VirusViz; [Visit the webapp now!](https://information-design-eight.vercel.app/)
Discover customizable visualizations of virus classifications. This web app is designed to help you explore how viruses are systematically categorized within the tree of life.
Powered by the [Naturalis API](https://bioportal.naturalis.nl/nl/api).

## Proces
Helaas ben ik de eerste twee weken van dit project ziek geweest. Tijdens de vakantie heb ik geprobeerd om alles bij te werken en in te halen.
### Stap 1
Kies een onderwerp en bijbehorende API. Dit was in eerste instantie de Spotify API. Helaas kwam ik er achter na wat onderzoek te doen, dat deze niet de informatie kon bieden waar ik naar opzoek was. Daarnaast ben ik ook tegen wat problemen aangelopen tijdens het fetchen van data, waardoor ik ben overgestapt naar een ander concept. Ik merkte dat de Spotify API werkt met tokens en authorization en ik kreeg dit helaas niet aan de praat. Achteraf is dit toch niet zo ernstig, omdat de API mij niet kon voorzien in mijn benodigde data.

De Naturalis API is een stuk eenvoudiger in gebruik. Met een simpele fetch functie kan iedereen gebruik maken van de API endpoints. Het heeft mij wel wat tijd gekost om overweg te kunnen met alle verschillende endpoints. Daarnaast ook met alle benamingen die er in de biologie worden gebruikt, want dat is iets waar ik voorheen maar weinig kennis van had.

### Stap 2
Opzetten van een Svelte project en het gebruiken van d3. Het is voor mij niet geheel nieuw om te werken met verschillende componenten. Tijdens de tech track hebben ik al ervaring opgedaan met een zelfde concept. Svelte gaat alleen wel iets verder en daar moest ik wel even aan wennen. Ik merk zelf dat het werken met components voor mij soms wat verwarrend kan zijn, omdat sommige dingen door elkaar kunnen gaan. Als je langer werkt met Svelte, besef je vanzelf dat dit een heel prettig concept is. Het is een stuk makkelijker en efficiënter. Ook d3 is iets waar je niet direct mee overweg kunt. Gelukkig kregen wij vanuit school natuurlijk ondersteuning en uitleg over d3. Ook is er zat documentatie en informatie te vinden.

### Stap 3
Experimenteren met d3; ik begon met het maken van een clustertree visualisatie. Dit is de meest voor de hand liggende visualisatie als je het hebt over classificaties. Hier heb ik ook gewerkt aan vloeiende lijnen die de verschillende nodes met elkaar verbinden. Als je vervolgens meer dan 3000 virussen wilt visualiseren, kom je erachter dat deze vorm niet geschikt is. De vloeiende lijnen maken het zeer onoverzichtelijk met grote hoeveelheden data. Hier kwam ik erachter dat het beter was om verder te zoeken naar een andere visualisatie die de data beter zou presenteren.

### Stap 4
Experimenteren met de Forced Simulation visualisatie van d3. Ik ben geland op deze visualisatie, omdat hij duidelijk, interactief en anders is. Het heeft mij enige tijd gekost om te begrijpen hoe deze visualisatie wordt opgebouwd en hoe de bewegende elementen functioneren. Uiteindelijk was ook deze visualisatie met alle beschikbare data totaal onbruikbaar omdat hij zo onoverzichtelijk was. Ik heb toen nagedacht hoe ik dit het beste kan oplossen. De oplossing; het interactief maken van de data, zodat de gebruiker zelf kan kiezen welke data er te zien is in de visualisatie.

### Stap 5
Het maken van de checkbox was een goed concept, waar ik het ook goed over heb gehad met onze docent. In eerste instantie worden alle orders getoond die worden opgehaald uit de API. Als er een order wordt aangevinkt, komen de bijbehorende families als checkboxes. Per keuze wordt de data getoond die aansluit op de gekozen orders en families. Het koste mij enige tijd om de juiste logica te maken, waarbij families uitgingen als de overkoepelende order werd uitgezet, de huidige selectie juist te tonen en uberhaupt de functionaliteit van de checkboxes te realiseren.

### Stap 6
Het werken aan de frontend was de volgende stap. Ik heb gewerkt aan de front-end van de 'Taxonomy Analysis' pagina, het werken in componenten voor bijvoorbeeld de header. Daarnaast heb ik belangrijke onderdelen ook opgedeeld in componenten om het overzichtelijk te houden. Ook de homepagina heb ik toen even goed opgeknapt. Hierdoor werd de webapp al een stuk prettiger om te gebruiken, duidelijker maar ook visueel beter.

### Stap 7
Ik baalde ervan dat ik nu de cluster tree achter liet, omdat alle code al gereed was. Uiteindelijk heb ik deze alsnog op een losse pagina toegevoegd. Daarnaast heb ik voor de orders een button toegevoegd, zodat de gebruiker gemakkelijker door de gehele cluster tree kan navigeren. Ook hebben we tijdens de les onze webapp gedeployd op Vercel. Dit ging niet zonder tegenwerking, maar dankzij de hulp van Ali en het downloaden van een Svelte adapter, is het toch gelukt.

## Onderzoek
### Curves met d3
Tijdens de development van deze webapp heb ik onderzoek gedaan naar de link generators in de d3 library. Ik heb deze gebruikt tijdens het maken van de cluster tree. D3 beschikt over een link generator die in staat is om verschillende links te leggen tussen verschillende data punten. De links zijn gericht van een data punt naar een target. Het is mogelijk om een link generator te maken die geen gebruik maakt van de d3 library. Hierdoor is het duidelijk wat er gebeurd, maar de d3 functions zijn wel efficiënter tijdens coderen. Vanuit de d3 library worden er 3 verschillende types van links geboden. De vertical link generator; deze biedt een verticale hiërarchie, dit is eigenlijk de 'horizontale line generator' maar dan een kwartslag gedraaid. De laatst genoemde generator is namelijk horizontaal. Tot slot is er een radiale link generator die gebruikt wordt om radiale visualisaties te maken. Een beroemd voorbeeld tijdens deze minor is de visualisatie van Brianne, die zij ook met en voor Naturalis heeft gemaakt. De basis van een link generator voor d3 werkt als volgt; je declareert een source. De source is het punt waar de link begint. Daarnaast declareer je ook een target. Dit is het punt waar de link naar toe moet gaan. Vervolgens kan je met d3 functies toevoegen waardoor er een link wordt gemaakt. De voor gemaakte link generators zijn niet in alle gevallen voldoende. Bij veel data kan een cluster tree onduidelijk en soms onleesbaar worden door de lijnen. Bij mijn clustertree was dit ook het geval, omdat ik een grote hoeveelheid data kwijt wilde. Dit probleem zou opgelost kunnen worden door een stepped curve te gebruiken. Dit zit helaas niet in de library voor link generators, alleen bij line generators. Daarom heb ik besloten om de link generator anders te programmeren zonder voor gemaakte functies van d3. Hierbij tekenen we met code handmatige een svg lijn van punt a naar punt b met een step ertussen. Het is dus altijd belangrijk om zelf te onderzoeken welke functies kunnen worden gebruikt vanuit een library, maar soms zul je zelf een oplossing moeten maken.

### Design rationale
D3 biedt de mogelijkheid om tussen verschillende data punten een link te maken met een link generator. Er zijn 3 types voor de links; vertical, horizontal en radial. Deze zijn respectievelijk te gebruiken voor bijvoorbeeld; bedrijfshiërarchie, stamboom en radiale stamboom zoals die van Brianne. In mijn geval waren deze line generators niet voldoende, dus teken ik nu met code een svg line van punt naar punt, om zo een trede in deze lijn te krijgen.


## Bronnen
https://svelte.dev/docs/svelte/overview
https://developer.mozilla.org/en-US/
https://css-tricks.com/
https://d3js.org/d3-force/simulation
