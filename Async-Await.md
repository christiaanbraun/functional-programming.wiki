<div align="right" display="inline">

<img src="./resources/async.png" alt="Feeling like a time wizard whilst using Async" width="200px">

<p style="display:inline;">

Van: [me.me](https://me.me/i/me-after-chaining-4-async-operations-in-a-row-ona-cfcdab6a79524f1fb0da7bceea4d975d)

</p>

</div>

<div align="left" display="inline">

Met `async` en `await` is het ook mogelijk om data op te halen, het lijkt eigenlijk best wel op de manieren die ik hiervoor beschreven heb. Je plaats in een async functie een call naar de gewenste url. Hierna laat je een variabele die call afwachten met await en klaar is kees.

### Voorbeeld van [Joost Faber](https://codepen.io/joostf/pen/VQMpLL)

```JS
 const request = async () => {
    const response = await fetch(url);
    const data = await response.json();

    render(data.data);
  }

  request();
```

</div>
