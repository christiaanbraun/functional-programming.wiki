<div align="center" display="block">
<img src="resources/fetch.jpeg" alt="A dog fetching a way too big stick" width="500px" >
</div>

De Fetch API biedt de mogelijkheid om delen van de HTTP pipeline, dingen als requests en responses, te bereiken en te manipuleren. Daarnaast geeft het toegang tot de globale `fetch()` method die gemakkelijk, logische manier biedt om async recourses the fetchen (Using Fetch - Web APIs | MDN, 2021).

Het gebruik is vrij simpel, in het volgende stukje code is te zien hoe een basic fetch request eruit ziet.

```
 fetch(/data.json)
    .then((response) => response.json())
    .then((data) => console.log(data))
```

De response van de fetch is niet meteen JSON, maar laat de hele HTTP response zien. Om de JSON uit de response te krijgen gebruik je simpelweg de `.json()` method.
