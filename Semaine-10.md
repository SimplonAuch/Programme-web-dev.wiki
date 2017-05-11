## Lundi

Le 8 mai, c'est férié bande de veinards ! Reposez-vous ;)

## Mardi

Défit intégration page d'enregistrement Facebook :
 - Vous êtes libres d'employer les méthodes que vous voulez pour être efficaces sur l'intégeration html/css.
 - En revanche, le formulaire doit être réalisé en pur html (balise <form>).
 - Lors de l'enregistrement, une page propre, en HTML, doit récapituler les informations utilisateur.
 - Une page d'erreur devrait être prévue pour afficher les erreurs de saisie (champs vides, etc).
 - Utilisez NodeJS côté serveur pour récupérer les paramètres utilisateurs et générer les pages de retour (récapitulatif ou message d'erreur).

L'objectif est de mieux appréhender les échanges entre client et serveur. Vous pourriez aussi être mis en difficulté au moment de générer la page de retour en HTML (côté serveur, avec NodeJS). Peut-être que l'emploi de NodeFS pourrait vous être utile... ou pas, c'est vous qui voyez... Réfléchissez et échangez vos idées !


## Mercredi

Prise de note des besoins client : un professionnel vient nous voir avec un besoin spécifique. Prenez des notes et faites une restitution. Elle sera envoyée au client pour validation de sa part !


## Jeudi

revues de presse : Material Design, HapiJS, Express, Sails

Améliorations du formulaire Facebook :
 - intégrez Hapi au projet
 - Si le formulaire est mal rempli, le serveur renvoie l'utilisateur sur la page d'accueil :
   - les champs sont pré-remplis avec les données qu'il a précédemment rempli
   - un message d'erreur explicite est affiché sous chacun des champs qui sont en erreur
   - quelques erreurs possibles : 
      - champ obligatoire non rempli
      - champ tel/email mal orthographié
      - présence d'un nmobre dans le champ nom ou prénom
      - longueur des champs nom/prénom obligatoirement supérieure à 2 caractères
Pour la validation utiliser obligatoirement cette librairie [Validator js](https://github.com/chriso/validator.js/)

