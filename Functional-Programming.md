Functional Programming (FP) is een paradigma waarin er gewerkt wordt met pure functies. Deze pure functies zijn zo klein mogelijk en het liefst herbruikbaar. Volgens de FP filosofie gaat deze werkwijze dingen als shared states, mutable data en side effects uit de weg (Arsenault, z.d.). Binnen FP zijn er een aantal key principes:

- Pure functions
- Function composition
- Shared states
- Immutability
- Side effects

### Pure functies

In een pure functie is de input als input gedelcareerd en zijn deze niet verborgen. De output is als output gedeclareerd. Een pure functie maakt gebruik van zijn parameters en geeft een waarde terug (Martin, 2021).

#### Een voorbeeld

```JS
/// Deze functie is puur
Function Pure(a,b)
{
	return a+b;
}

/// Deze functie is niet puur
int z;
function notPure(){
	z = z+10;
}
```

### Function Composition

Composition kan omschreven worden als het combineren van functies. Het maakt gebruik van pipelining om de output van een functie als input van een andere te gebruiken (Rex, 2017). Deze omschrijving totaal niet compleet omdat function composition binnen FP een heel breed begrip is. Het is op dit moment echter 7 uur voordat ik mijn opdracht moet inleveren dus ga ik mijn tijd hier nu niet aan besteden. Voor meer informatie over fucntion composition raad ik [dit](https://x-team.com/blog/functional-programming-composition-associativity/) artikel aan.

### Shared states

Shared state is een variabele of object die in een gedeelde scope of als property van een object tussen verschillende scopes wordt gebruikt. Bij functional programming wordt dit principe vermeden (Wilson, 2021).

### Immutabiity

### Side Effects
