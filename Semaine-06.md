## Lundi

On continue les exercices du jeu de la vie et du puissance 4 en groupes de 3

Le jeu de la vie est plus simple à coder avec des objets. On ne l'a pas vu encore, voici ce que ça pourrait donner :
- [Le jeu](https://simplonauch.github.io/game-of-life/)
- [Le code source](https://github.com/SimplonAuch/game-of-life)

Un exemple de puissance 4 fonctionnel :
- [Le jeu](https://simplonauch.github.io/Puissance-4/)
- [Le code source](https://github.com/SimplonAuch/Puissance-4)


## Mardi

### Le jeu du morpion

Créer un morpion qui se joue à deux. Le jeux doit repérer quand un joueur gagne !
- Chacun code individuellement durant deux heures.
- Au bout de deux heures, on échange avec le code du voisin de droite ;)

Pour les plus motivés, il est possible de modifier le programme pour jouer contre un ordinateur (la fonction à réaliser est très semblable à celle qui repère le gagnant !)

## Mercredi

Matin :
- On termine les morpions vite fait
- On apprend AJAX et les API (application sur placement-Victor)

Après-midi :
- Lister les communes du Gers par ordre alphabétique, en utilisant l'API cp-ville.com
- Afficher la météo, avec l'API openweathermap.org

## Jeudi

On fabrique un blog !

- Une page Admin, qui contient un formulaire permettant d'ajouter un article 
  - (titre + texte + date de rédaction)
- Une page Blog, qui permet d'afficher la liste des articles
- Intégration du framework CSS de votre choix
- Les articles sont enregistrés dans l'API json-db :
  - $.ajax().done()
  - adresse de l'API : http://192.168.1.50/json-db/


## Vendredi

- Ajouter la possibilité de supprimer les articles
- Ajouter la possibilité de modifier les articles
- Prévoyez que l'API peut planter (vérifiez que l'API renvoie bien 'ok' !)
- Améliorer la présentation en intégrant markdown
  - npm install markdown
  - [documentation](https://github.com/evilstreak/markdown-js)
