# Inhoud

# Over deze opdracht

Voor deze opdracht gaan we met de data uit een API, een single page web maken, gebasseerd op een user story. Het is de bedoeling dat je een keuze maak van een user story en daarmee de opdracht gaat maken.

# User stories

De user stories waaruit we kunnen kiezen zijn:

1. As a student Digital Design, I want to look at inspiring web design quotes, to get some fresh energy when I'm down while working on crazy deadlines.
   [FDND Web Design Quotes API](https://github.com/cmda-minor-web/web-app-from-scratch-2223/blob/main/course/fdnd-quotes.md)
2. As an art lover, I want to be able to search and view art from the Rijksmuseum at home, so that I can still enjoy art during a lockdown
   [Rijksmuseum - RijksData API](https://github.com/cmda-minor-web/web-app-from-scratch-2223/blob/main/course/rijksmuseum.md)
3. As a frisbee player, I want to be able to save and pass on the scores of a match, so I know where and when we have to play the next game.
   [Frisbee Tournament - Leaguevine API](https://github.com/cmda-minor-web/web-app-from-scratch-2223/blob/main/course/frisbee-tournament.md)
4. As a foodie, I want to be able to easily search and view information about a product while shopping,
   so that I can make a good choice whether it fits my diet.
   [Healthy Food Checker - Open Food Facts API](https://github.com/cmda-minor-web/web-app-from-scratch-2223/blob/main/course/healthy-food-checker.md)
5. As a patient, I want to be able to make a reliable diagnosis at home, so that I can better estimate whether I should make an appointment with the doctor.
   [EndlessMedical API](https://github.com/cmda-minor-web/web-app-from-scratch-2223/blob/main/course/endless-medical.md)
   [Printify API](https://github.com/cmda-minor-web/web-app-from-scratch-2223/blob/main/course/t-shirt-maker.md)~~
6. As a children's book author, I want to experiment with innovative Dutch-language voice interaction patterns, so I can tell my stories in an entirely new way.
   [Storytelling - Web Speech API](https://github.com/cmda-minor-web/web-app-from-scratch-2122/blob/main/course/storytelling.md)

## Mijn keuze user story

Allereerst heb ik de eerste user story gekozen, omdat ik deze wel interessant vond om te doen:

- Als student digital design, wil ik inspirerende web design quotes kunnen bekijken, zodat ik weer een beetje energie krijg wanneer ik het even niet meer zie zitten met al die hard-core deadlines die op me afkomen.
  [FDND Web Design Quotes API](https://github.com/cmda-minor-web/web-app-from-scratch-2223/blob/main/course/fdnd-quotes.md)

Vervolgens hebben wij in de les te horen gekregen dat deze bovenstaande API eigenlijk niet helemaal compleet is en dat het misschien beter is om een alternatief te zoeken. Daarom ben ik op zoek gegaan naar een "The Office" API, waarop ik ook mijn user story heb aangepast:

- Als student digital design, die ik een fan is van the tv-show: "The Office", wil ik een klein quizje met grappige quotes van de show kunnen bekijken, zodat ik weer een beetje ontspannen en energie krijg wanneer ik het even niet meer zie zitten met al die hard-core deadlines die op me afkomen.
  [The Office API](https://www.officeapi.dev/)

# Introductie met de API

In dit stukje zal ik specifiek hebben over de HvA quotes API en The Office API.

## API van de Hva

Ik heb even snel de API bekeken die de HvA heeft aangeboden. De link om de informatie te fetchen is: https://quote.api.fdnd.nl/v1/quote. Ik heb een async function in codepen geschreven om te kijken wat de output was van deze API. [Dit](https://codepen.io/rvdegroen/pen/vYzBMPY) is de link naar mijn codepen. Hieronder staat de code die ik heb geschreven:

```

// Variables
const myApi = "https://quote.api.fdnd.nl/v1/quote";

// fetch all quotes
const getQuote = async (api) => {
  const response = await fetch(api);
  const data = await response.json();
  console.log(data);
};

getQuote(myApi);


```

De output die ik hiervan krijg ziet er als volgt uit in de console:

[[/images/apiintro.png]]

Alhoewel de API wel voor mij werkte, kreeg ik in de les te horen op dinsdag 14/02/2023, dat de API niet compleet is en dat het misschien beter is om een alternatief te zoeken, dus dat zal ik hieronder toelichten.

## The Office API

The Office is 1 van mijn favoriete shows, dus ik wilde hiervoor een web API zoeken. Ik heb toen [The Office API](https://www.officeapi.dev/) gevonden. Vervolgens ben ik begonnen om de data te fetchen om te testen of deze API ook daadwerkelijk werkt.

De code die ik heb gebruikt om deze API te fetchen is als volgt:

```

// Variables
const myApi = "https://www.officeapi.dev/api/quotes/random";

// fetch all quotes
getQuote = async (api) => {
  const response = await fetch(api);
  const data = await response.json();
  console.log(data);
};

getQuote(myApi);

```

Met de bovenstaande code fetch ik een random qoute van de show. Het is me gelukt om deze data te fetchen.

### API endpoints

De API heeft verschillende endpoints, zoals:

1. https://officeapi.dev/api/episodes
2. https://officeapi.dev/api/characters
3. https://officeapi.dev/api/crew
4. https://officeapi.dev/api/quotes
5. https://officeapi.dev/api/quotes/:id
6. https://officeapi.dev/api/quotes/random

De relevante endpoints die ik ga gebruiken zijn:

1. https://officeapi.dev/api/quotes/random = om een random quote te genereren en weten welke character erbij hoort die deze quote heeft uitgesproken.
2. https://officeapi.dev/api/characters = om te weten welke characters in deze API zitten, dus welke quotes relevant zijn voor de quotes. Ik heb deze data nodig om te weten voor welke characters ik een afbeeldingen moet "uitknippen" en in een json bestand moet plaatsen.

### The office afbeeldingen

Ik heb een json file gemaakt, waarin ik heb gelinkt naar de afbeeldingen van elke character. Eerst wilde ik blije gezichten (als je weet wie welke quote heeft uitgesproken) en verdrietige gezichten (als je niet weet wie welke quote heeft uitgesproken) gebruiken, maar ik ben van dit idee afgestapt, want dit is een "would have" als je denkt aan de MoSCoW en dus geen prioriteit. Ik wilde niet te lang bezig zijn met iets dat zo'n lage prioriteit heeft.

Ik heb de characters' gezichten met figma uitgeknipt en als PNG geëxporteerd, zodat ik een alfakanaal heb in mijn afbeelding waardoor de achtergrond transparant wordt. De afbeeldingen heb ik opgezocht op [google](https://www.google.com/search?q=the+office+characters&rlz=1C1ONGR_nlNL1003NL1003&oq=the+office+characters&aqs=chrome..69i57j0i512l9.2688j1j7&sourceid=chrome&ie=UTF-8).

[[/images/google.png]]

## Ideeën

Ik heb eigenlijk 4 ideeën gehad voor deze opdracht:

1. Een zen garden met een parallax:

Mijn idee was dan ook om een rustige omgeving the ontwerpen, waarin studenten zich ontspannen konden voelen, daarom had ik de "Zen garden" bedacht.

Als je scrolt zie je allerlei animaties, van vliegende vogels met tekst in het midden, waarvoor de pagina bedoelt is.

Onderaan van de pagina zie je dan een heel "toneel" met allerlei illustraties wat voor de ontspannende sfeer bedoelt is, afhankelijk welke quote je te zien krijgt (dit zou random zijn). Als je een andere quote te zien wil krijgen dan kan je op een button helemaal onderaan drukken.

2. The Office quotes

Toen ik bedacht had dat ik de "Office" API wilde gebruiken, had ik bedacht dat je in het midden van de pagina een stapel met papier hebt en vervolgens als je op een papier klikt, dat deze wordt versnipperd.

[[/images/scehtsidee1.png]]

3. The Office quotes quiz

Dit idee is een toevoeging op mijn tweede idee, waarbij ik ook in het midden een stapel papier heb, maar die pas wordt versnipperd als je raadt wie deze quote heeft gezegd. Onderaan de pagina staan "stikcy notes" met de gezichten van elke character erop, waaruit je kan kiezen.

[[/images/scehtsidee2.png]]

4. The Office quotes met quiz en gamification

Dit idee gaat een stuk verder dan idee 3, waarbij ik ook een quiz wilde maken, maar ook een gamification element erbij toevoeg, door punten te tellen en als je dan een aantal quotes goed heb geraden, dat je confetti te zijn krijg.

Doordat ik eerst had bedacht dat ik dit idee wilde kiezen, was ik ook begonnen met het maken van mijn schets met alle states erin (niet volledig af).

[[/images/scehtsidee3.png]]

Ik ga nu verklappen dat ik dit idee niet heb gekozen, omdat ik niet zeker wist of ik dit in 3 weken kon maken met alle microinteracties die ik heb geschetst (vliegend opgevouwen papier vliegtuigje dat in de punten vliegt als je er een punt erbij hebt, de papieren die blijven bladeren in de loading state, papieren die door de midden zijn gescheurd bij de error state en het versnipperen van de papieren als je een antwoord goed hebt).

## Gekozen idee

Ik heb uiteindelijk voor mijn derde idee gekozen, omdat ik dit een leuk en speels idee vond om quotes te laten zien en het niet TE complex wilde maken voor mezelf. Ik merk namelijk vaak aan mezelf dat ik vaak een complex idee wil uitwerken en dan breng ik vaak mezelf alleen mar in de problemen. Ik heb wel mijn user story moeten aanpassen van:

"Als student digital design, wil ik inspirerende web design quotes kunnen bekijken, zodat ik weer een beetje energie krijg wanneer ik het even niet meer zie zitten met al die hard-core deadlines die op me afkomen."

naar

"Als student digital design, die ik een fan is van the tv-show: "The Office", wil ik een klein quizje met grappige quotes van de show kunnen bekijken, zodat ik weer een beetje ontspannen en energie krijg wanneer ik het even niet meer zie zitten met al die hard-core deadlines die op me afkomen."

# User Interface

Allereerst ben ik alleen met een ui begonnen om te schetsen van alleen de blank state, om een beetje een idee te krijgen hoe ik mijn web app vorm wilde geven:

[[/images/scehtsidee2.png]]

# Breakdownschets

Vervolgens heb ik een breakdown schets gemaakt van mijn UI, om de HTML, CSS en JS in kaart te brengen.

[[/images/breakdown.png]]

# Wireflow & states

Tenslotte heb ik de wireflow geschets, waarin de userflow te zien is, waar alle output te zien is en waar alle microinteracties te zien zijn. Ik heb ook alle states erbij geschreven:

[[/images/wireflow.png]]

# Eerste Prototype - week 2

Aan het eind van week 2 heb ik ervoor gezorgd, dat ik een random quote kon fetchen op de pagina. Ik laat verder ook op de pagina zien wie deze quote heeft gezegd. Als je voor nu op het witte vlak klikt, dat een papiertje moet voorstellen, dan krijg je een nieuwe quote te zien.

Verder heb ik mij niet bezig gehouden met styling, waardoor het er niet goed uit ziet, maar dat komt nog.

Een screenshot van mijn eerste prototype:

[[/images/prototype1.png]]

## Feedback op mijn eerste prototype - week 2

### Feedback van student assistent

Vrijdag 17 februari heb ik een aantal feedback punten gehad van de student assistent Tim met betrekking tot mijn eerste prototype.

- Als ik meer Javascript heb, mijn code opdelen in meerdere bestanden.

- Misschien kan ik de classes uit mijn lists halen voor de character namen en een andere oplossing zoeken om het de tekst anders toe te voegen in Javascript.

- Als ik tijd heb, kijken of ik in mijn Javascript error handling kan toevoegen met try, throw catch etc.

### Feedback van 2 mede-studenten

Ik heb feedback van 2 mede-studenten gekregen als issues:

- Adding script in `<head></head>` tag
- `const` Instead of `let` for constant variables
- Maybe try using a `p` or `heading` instead of `span`
- Add more comments to make my code more understandable
- Too many divs, use maybe `figure`

## Feedback op mijn tweede prototype - week 3

Op mijn tweede prototype had ik niet veel verder gewerkt, omdat ik eigenlijk veel meer achterliep op CSS, waaraan ik ook genoeg tijd aan wilde besteden.

Ik heb verder wel feedback gekregen op mijn prototype namelijk:

- Ik moet goed nadenken over hoe ik hash routing wil toepassen

# Derde prototype

Mijn derde prototype heb ik voornamelijk in de vakantie (week 3.5) gemaakt en een beetje in week 4. In week 4 was ik overigens ziek, waardoor ik sommige minder aan mijn projecten heb kunnen werken dan ik had gewild.

Ik was in de vakantie in een ander bestand begonnen om verder te werken aan mijn opdracht, omdat de feedback van die week ervoor in mijn hoofd bleef hangen. Ik wist dat ik misschien dan een pagina wilde toevoegen van characters, maar ik wist niet hoe ik dit vond passen in mijn design, waardoor ik het heel moeilijk vond om verder aan de opdracht te werken. Daarom had ik besloten om mijn oude werk los te laten (in een zekere zin, want ik wilde mijn oude werk ook niet kwijt) en om in een nieuw bestand te gaan werken, waarbij ik rekening heb gehouden met de hash routing.

Aan het begin van week 4 was ik bijna klaar met de functionaliteiten (de debounce werkte niet goed, die ik later heb gefixed) en was ik nog niet begonnen met de styling. Ik heb namelijk aan mezelf gemerkt dat ik het makkelijker vind om styling toe te passen dan om deze te verwijderen. Het resultaat zag er als volgt uit (met minimale styling):

[[/images/p31.png]]

[[/images/p3.png]]

## Feedback op mijn tweede prototype - week 4

In week 4 heb ik last gehad van griep, waardoor ik minder snel kon werken dan ik had gewild. Ik heb een code review gehad van een mede-student die op de hoogte was dat ik nog niet was toegekomen aan de styling.

De feedback punten die ik heb gekregen zijn:

- It’s clear where I can navigate to and what each page contains before actually navigating to that page
  - Like the quotes and quiz combination
  - In the quiz, I would maybe prefer a different response than an alert
  - Would also like to now what the correct answer was when giving a wrong answer
  - Love that the filtering updates while typing
