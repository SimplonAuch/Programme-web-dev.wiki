# Sommaire :

- [commentaires](#user-content-commentaires)
- [variables / tableaux](#user-content-variables)
- [boucles / conditions](#user-content-boucles-et-conditions)
- [fonctions](#user-content-fonctions)
- [jQuery](#user-content-jquery)
- [doc en ligne](#user-content-doc-en-ligne)


# Commentaires

```javascript
/*
	Ceci est n bloc de texte en commentaire
	qui peut contenir plusieurs lignes. C'est
	bien pratique quand on est bavard ou qu'on
	a pas mal de choses à expliquer !
*/

// Un commentaire sur une ligne
```


# Variables

## initialisation

```javascript
var var1 = 5;

var var2 = "du texte";

var var3 = true;
var var4 = false;

var var5 = ['valeur 1', 3, 'valeur 2', true];
```

## opérations

```javascript
var1 = var1 + 1;		// var1 vaut maintenant 6, une addition
var1++;					// var1 vaut maintenant 7, une autre addition

var2 = var2 + " encore";	// var2 vaut maintenant "du texte encore", c'est une concaténation

var3 = ! var3;				// var3 vaut maintenant false;

var5.push('tralala');		// var5 vaut maintenant ['valeur 1', 3, 'valeur 2', true, 'tralala']

var6 = var5.pop();			// var5 va à nouveau valoir sa valeur initiale : ['valeur 1', 3, 'valeur 2', true];
						// var6 vaut 'tralala'

console.log( var5[1] );		// la console va afficher 3
```


## Un peu plus sur les tableaux
```
var colonne1 = [0,1,2,3];
var colonne2 = ['a','b','c','d'];

var deuxDimensions = [ colonne1, colonne2 ];
```
La variable deuxDimensions peut être représentée comme ceci :

|deuxDimensions[0]|deuxDimensions[1]|
|:-:|:-:|
|0|a|
|1|b|
|2|c|
|3|d|

```
console.log( deuxDimensions[0][3] ); // va afficher 3
console.log( deuxDimensions[1][3] ); // va afficher 'd'
console.log( deuxDimensions[0][0] ); // va afficher 0
console.log( deuxDimensions[1][1] ); // va afficher 'b'
console.log( deuxDimensions[0] ); // va afficher [0,1,2,3] !
```

## Important :
 
affectation avec un seul "=";



# boucles et conditions

Le cas général, la syntaxe est de la forme suivante :
```javascript
MOTCLE ( paramètres et/ou conditions ) {
	// Le code entre accolades est exécuté en
	// cas de vérification des conditions
}
```

## Important :
 
comparaison avec deux "==";


## la condition IF

```javascript
if ( var1 == 5 ) {
	// var1 vallant 7, ce bloc
	// de code ne sera pas exécuté

}

else if ( var1 == 6 ) {
	// ce bloc de code ne sera pas exécuté non-plus

}

else {
	console.log('Ce code est exécuté : var1 vaut 7 !');
}
```

## la boucle FOR

```javascript
// On utilise un compteur, généralement nommé 'i'

for (  var i=0   ;    i<10      ;   i++    ) {
	// Ce bloc de code est exécuté 10 fois
	console.log( i );
}
```



# Les fonctions


## fonction sans paramètre, ni valeur de retour

La fonction n'est PAS exécutée au moment où on l'écrit, mais seulement lorsqu'elle est appelée.
```javascript
// La fonction est définie maitnenant, mais n'est pas exécutée ici
function afficher_var2() {
	console.log( 'hello !' );
}

afficher_var2();	// La fonction est exécutée maintenant
console.log( var1 );
console.log( var3 );

// Ce code va afficher 'hello', puis var1, et enfin var3
```


## fonction avec paramètre(s), sans valeur de retour

```javascript
function multiplier( param1, param2 ) {
	console.log( param1 * param2 );
}

multiplier( var1, var5[1] );		// la console va afficher le résultat de 7*3, donc 21
```


## fonction avec paramètre(s) ET valeur de retour

```javascript
function diviser( param1, param2 ) {
	return param1 / param2;
	// Ici, rien en sera jamasi exécuté
}

var resultat = diviser( var5[1], var1 );	// Le résultat n'est plus affiché dans la console, 
						// mais récupéré de cette manière

console.log( resultat );			// Dans ma console, je vais avoir le résultat de 3 / 7
```









