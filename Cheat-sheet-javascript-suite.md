# Les variables

Rappel : une variable possède trois caractéristiques :
- un nom
- une valeur
- un type

Une variable peut être de différents types :
- inexistant (la variable n'existe pas/plus) : undefined
- un nombre entier ou à virgules : number
- une chaîne de caractères : string
- vrai ou faux : boolean

Mais aussi (on développera ces points plus tard) :
- une fonction : function
- un objet : object


## Les types

Quelques exemples, à tester sur jsfiddle.net :

```javascript
console.log( 10 == '10' );
console.log( 10 === '10' );

console.log( typeof 10 );
console.log( typeof '10' );

console.log( typeof variableInexistante == 'undefined' );
console.log( variableInexistante == null );	// génère une erreur

```



## La portée des variables


```javascript
var variableGlobale = "Une variable globale";

function patate() {
	var variableLocale = "Une variable locale";

	console.log( variableGlobale + " dans la fonction" );
	console.log( variableLocale + " dans la fonction" );
}

patate();
console.log( variableGlobale + " dans le contexte global" );
console.log( variableLocale + " dans le contexte global" );

```


## Les fonctions anonymes

Vous avez déjà vu qu'on déclare une fonctionn de cette manière :

```javascript
function ma_fonction( param1 ) {
	return typeof param1;
}
```

...pour ensuite l'utiliser ainsi :

```javascript
ma_fonction();
var resultat = ma_fonction();

console.log( resultat );
console.log( ma_fonction() );

```

On peut aussi écrire une fonction sans lui donner de nom explicite. Dans ce cas-là, on peut l'utiliser en la stockant dasn une variable, ou en la déclarant en ligne, là où on en a besoin.

```javascript
// On stocke la fonction dans uen variable :

var multiplierParTrois = function( nombre ) {
	return nombre * 3;
}

multiplierParTrois(5);


// Exemple avec map(), qui peut être utilisé sur les tableaux :
// https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Array/map

var tableau = [1,2,10,85,3];

tableau.map(multiplierParTrois);

tableau.map(function( nombre ) {
	return nombre * 3;
});


```

On parle ici de fonction anonyme, puisque la syntax



## Les tableaux associatifs ?




## Les objets


