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

De volgende user story vond ik interessant om te kiezen (user story 1):

- Als student digital design, wil ik inspirerende web design quotes kunnen bekijken, zodat ik weer een beetje energie krijg wanneer ik het even niet meer zie zitten met al die hard-core deadlines die op me afkomen.
  [FDND Web Design Quotes API](https://github.com/cmda-minor-web/web-app-from-scratch-2223/blob/main/course/fdnd-quotes.md)

# Introductie met de API

In dit stukje zal ik specifiek hebben over verschillende API's.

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

The Office is 1 van mijn favoriete shows, dus ik wilde hiervoor een API zoeken. Ik heb er toen eentje gevonden, waarvan ik de data niet kon fetchen. Eerst heb ik het in codepen geprobeerd, waarvan ik niks erug kreeg.

[/images/fetch2.png]]

Daarna heb ik het in mijn werkmap geprobeerd, waar ik de error kon zien. In de netwerk tab kreeg ik een status code van 301 terug. Ik heb elk voorbeeld linkje ook gebruikt om de data te kunnen fetchen, maar hij deed het jammer genoeg gewoon niet.

[/images/fetch1.png]]

De code die ik heb gebruikt om deze API te fetchen is als volgt, maar werkt dus niet:

```

// Variables
const myApi = "https://officeapi.dev/api/characters/5e93b4a43af44260882e33b0";

// fetch all quotes
 getQuote = async (api) => {
  const response = await fetch(api);
  const data = await response.json();
  console.log(data);
};

getQuote(myApi);

//fetch("https://officeapi.dev/api/quotes/random")
//  .then((response) => response.json())
//  .then((data) => console.log(data))
//  .catch((error) => console.error(error));


```

##

# Schetsen en ideeën

In dit stukje zal ik specifiek hebben over mijn schetsen en ideeën.

## Zen garden met parallax

Voor deze eerste paar schetsen had ik in gedachten dat ik dit zou maken met de API van school. De user story was: Als student digital design, wil ik inspirerende web design quotes kunnen bekijken, zodat ik weer een beetje energie krijg wanneer ik het even niet meer zie zitten met al die hard-core deadlines die op me afkomen.

Mijn idee was dan ook om een rustige omgeving the ontwerpen, waarin studenten zich ontspannen konden voelen, daarom had ik de "Zen garden" bedacht.

[[/images/api1.png]]

### Microinteracties

Helemaal bovenaan de pagina staan allerlei kleine interacties, zoals het stoppen van de muziek, het spelen van de muziek, het volgend nummer kiezen, het vorige nummer kiezen en je gelikte quotes laten zien die ik wilde opslaan in de local storage, zodat ik geen database hoef te gebruiken. Allereerst staat het muziek uit, voor studenten die bijvoorbeeld geen oortjes hebben, maar tegenwoordig hebben veel studenten dit wel en wilde ik van het zintuig horen gebruik maken om bij te dragen bij de ontspannende sfeer.

[[/images/api2.png]]

### Parallax

Vervolgens als je scrolt zie je allerlei animaties, van vliegende vogels met tekst in het midden, waarvoor de pagina bedoelt is.

[[/images/api2.png]]

Onderaan van de pagina zie je een heel "toneel" met allerlei illustraties wat voor de ontspannende sfeer bedoelt is, afhankelijk welke quote je te zien krijgt (dit zou random zijn). Als je een andere quote te zien wil krijgen dan kan je op een button helemaal onderaan drukken.

[[/images/api3.png]]

## User Interface

Allereerst ben ik alleen met een ui begonnen om te schetsen

## Wireflow

Vervolgens heb ik de wireflow geschets, waarin de userflow te zien is, waar alle output te zien is en waar alle microinteracties te zien zijn.

## Breakdown

Tenslotte heb ik een breakdown schets gemaakt van mijn UI, om de HTML, CSS en JS in kaart te brengen.

# States

Elke applicatie heeft verschillende states, zo ook deze. De states die ik ga toepassen zijn:

1. error state
2. blank state
3. zero state
4. loading state

# Bouwen

In dit gedeelte ben ik vooral bezig met het bouwen van de single page.
