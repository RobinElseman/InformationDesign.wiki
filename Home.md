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
Tijdens de development van deze webapp heb ik onderzoek gedaan naar de line generators in de d3 library. Ik heb deze gebruikt tijdens het maken van de cluster tree. D3 beschikt over een line generator die in staat is om verschillende soorten lijnen te maken. In mijn geval gebruik ik dit in de cluster tree om verschillende nodes te verbinden. In basis geef je aan de link generator de locaties door van een punt en vervolgens de punten waarover de lijn moet lopen. Deze gegevens sla je op in een variabele, die je tijdens het genereren van de visualisatie kunt toewijzen. Er zijn verschillende opties beschikbaar, zoals een curve optie. Hierdoor kan je kiezen op welke wijze de lijn van punt naar punt gaat. Op deze link is te zien welke vormen hier van mogelijk zijn [Link naar curves](https://d3js.org/d3-shape/curve). De default instelling is een 'Linear curve', dat is een rechte lijn van locatie 1, naar locatie 2. De 'Curve step' is een lijn die in 'tredes' gaat. Hierin kan gekozen worden waar de trede is (begin, midden of einde). De 'Basis curve' die een vloeiende lijn van punt 1 naar punt 2 maakt. Dit is dus de lijn die ik eerder zelf wilde toepassen, maar wat helaas toepasbaar was in mijn used case. Ook is er een 'Cardinal curve', waarbij er ook vloeiend tussen punten wordt gelinkt, in dit geval is het wel mogelijk om te selecteren in welke mate de curve beweegt, aan de hand van een variabele waarin je deze kracht moet declareren. Vervolgens zijn er ook nog 'Bundle curve' en de 'Monotone x curve' die voor specifiekere gevallen toepasbaar zijn. Ook deze zijn nauwkeurig aanpasbaar. Het is ook altijd nog mogelijk om zelf met svg code een lijn te maken en dit niet door d3 te laten doen. Hierdoor is het soms overzichtelijker, omdat d3 eigen functies gebruikt, waarbij je niet precies kunt zien wat er gebeurd.


## Bronnen
https://svelte.dev/docs/svelte/overview
https://developer.mozilla.org/en-US/
https://css-tricks.com/
https://d3js.org/d3-force/simulation
