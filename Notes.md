# Week 2

# Oprdacht

Met data uit de API een single page web maken, gebasseerd op een user story.

# Kies een user story

User stories die me interessant lijken: 1, 5, 6,

1. quote API
2. score app met complexe API

# Todo

vandaag:

0. in excel mijn user story keuze plaatsen
1. user story kiezen
2. ui schetsen
3. wireflow (userflow, waar alle output zien of microinteractions)
4. breakdown schets
5. start om ui te bouwen

morgen:

4. hoe we states kunnen toepassen (loading, blank, error)

## Nerd session: meerdere linkjes fetchen in 1 function

Handig voor: als je meerdere soorten data wilt fetchen in 1x

- wil op basis van kleur alle pokemons binnen halen.
- tabel die dat genereert
- meerdere API's fetching tegelijk
- met promise all wachten tot al die promises klaar zijn, dan krijg je array met alle responses terug

verschil foreach en map:

- map maakt een nieuwe array aan en kunnen we iets returnen
- foreach doet ie for elke ding in de array

wat je wilt:

- liefst 1 link

Plan:

1. zie link voor de code:

https://codepen.io/robertspier/pen/yLxBpLg?editors=0010

# ui stack

blank (zero)
loading (fb loading state, laten zien/ skeleton screen)
partial (deel laat zien? to do app, niet genoeg pics/ leeg profiel wat er gaat komen)
error
ideal

empty (no likes) (amazon, suggests wat t kan zijn) vs zero (youtube, minder voor jou)

- hoe kom je binnen bij de quotes?

# fetch status

als de json binnen komt kan je textcontent het uitzetten, voor in de function of uit de function dan zet je iets van "loading" aan. denk aan `display.textContent` en dan `display.textContent` > je kan met setTimeOut > langzamer mimicken

error state:
if response.status >= 200 && response.statis <=299) {
return response.json();
} else {
throw Error(response.statusText)
}

kijk gwn op google. (throw catch error)

# To do:

design empty state, loading, error > breakdown
