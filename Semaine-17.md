## Lundi / mardi

Vous allez être initié aux bases de données et au SQL par les apprenants de Narbonne !

## Mercredi

Intro à la Programmation Orientée Objet. Aidez-vous du cours openclassrooms avant de partir sur les exos, ça vous aidera à comprendre des concepts importants. Allez-y par étapes, prenez votre temps et entre-aidez-vous :)

https://github.com/SimplonTlse02/php-rpgmgch

## Jeudi

Présentations de frameworks PHP
- Max : Laravel
- Rafael : Zend
- Greg : CakePHP

suite des exos POO

## Vendredi : développement d'un annuaire

Le besoin est le suivant : Développer un annuaire de contacts dont les contacts pouvent être classés dans un ou plusieurs groupes. Ces groupes peuvent être configurés dans l'application (une zone de liste doit être proposée sur le(s) formulaire(s) d'enregistrement et/ou de modification d'un contact). Il doit être possible d'enregistrer les données suivantes pour chaque contact : nom, prénom, entreprise, date de naissance, adresse, téléphone, groupe(s). Bien évidemment, l'application doit gérer l'ajout, la modification et la suppression de contacts. Elle doit aussi permettre d'afficher tous les contacts, ou les contacts par groupes.

### Contraintes :
* Technos imposées : HTML, PHP, MySQL
* Technos interdites : AJAX, CSS
* Créer une base de données "annuaire" accessible par un utilisateur portant le même nom que la BDD

### Tip :

N'oubliez pas qu'un gros problème est résolu en le scindant en plusieurs petites tâches, faciles à résoudre. Je vous propose de scinder le projet comme suit (mais vous faites comme vous voulez...) :
- Dans un premier temps, créez une page HTML avec un formulaire de saisie de contact, sans vous préoccuper des groupes.
- Créez ensuite une page PHP qui doit récupérer les résultats du formulaire de saisie, et sauvegarde l'enregistrement dans une table MySQL. L'affichage sera un message HTML indiquant le succès ou l'erreur d'enregistrement.
- Créez ensuite une page affichant un tableau de contacts.
- Créez une page d'ajout de groupe (elle peut aussi afficher les groupes déjà existants)
- Créez une page menu.html contenant un bloc HTML affichant le menu (annuaire / ajout contact / ajout groupe)

Pour les plus motivés, vous pouvez réaliser une page qui fasse à la fois l'affichage, l'ajout, la modification et la suppression de contacts (on l'a déjà fait en JS => https://github.com/SimplonAuch/annuairejs).

Pour les plus fénéants, vous pouvez toujours partir de l'annuaire que vous aviez fait en JS (attention, c'est un piège : vous allez galérer !)

