Het `Promise` object geeft de status van een asynch operation weer. Dit kan een van de volgende statussen zijn:

- pending: de initiele status, niet afgerond ook niet afgewezen
- fulfilled: succes, de operation is geslaagd
- rejected: fail, er gaat ergens iets mis

De `Promise` laat async methodes waardes terugsturen als ware het een sync methode. In plaats van dat er meteen een waarde uitkomt, geeft de `Promise` de belofte dat er ooit een waarde uit zal komen (MDN, 2021d). Met de promise kan je dus gebruik maken van chaining zoals je kunt zien in de afbeelding hieronder.

<img src="./resources/promises.png" alt="An overview of how promises work"><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise"><p>Foto van: MDN Web Docs</p></a>

#### Wat kan promise voor jou betekenen?

In mijn geval zou ik dus een promise aan kunnen maken met daarin het een request om de data op te halen. Vervolgens zou je chaining kunnen gebruiken om de opgehaald data te transformeren en op te schonen. Ik kies echter niet voor deze methode omdat `fetch()` al deze voordelen al meebrengt zonder dat ik een promise aan hoef te maken.
