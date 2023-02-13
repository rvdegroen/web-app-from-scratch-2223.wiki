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

Ik heb even snel de API bekeken. De link om de informatie te fetchen is: https://quote.api.fdnd.nl/v1/quote. Ik heb een async function in codepen geschreven om te kijken wat de output was van deze API. [Dit](https://codepen.io/rvdegroen/pen/vYzBMPY) is de link naar mijn codepen. Hieronder staat de code die ik heb geschreven:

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

De API werkt en hiermee is mijn "API test" compleet.

# Schetsen

Voor deze opdracht heb ik een aantal schetsen gemaakt.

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
