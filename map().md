De `array.map()` method geeft de mogelijk om door ieder item in een array te itereren en de items aan te passen. De method geeft een nieuwe array als resultaat (Quick, 2021). De methode kan als volgt gebruikt worden, maar het kan ook [een stuk ingewikkelder](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map).

```JS
array.map((element) => { ... })
```

### In deze gevallen kan je beter geen map gebruiken:

Omdat map een array aanmaakt is het soms beter om het niet te gebruiken. Wanneer je de gemaakte array niet gaat gebruiken is het beter om `forEach` of `for ... of` te gebruiken (MDN, 2021b).
