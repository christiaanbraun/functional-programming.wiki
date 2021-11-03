Functional Programming is een paradigma waarin er gewerkt wordt met pure functies. In een pure functie is de input als input gedelcareerd en zijn deze niet verborgen. De output is als output gedeclareerd. Een pure functie maakt gebruik van zijn parameters en geeft een waarde terug (Martin, 2021).

#### Een voorbeeld

```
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
