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

## Vendredi

Présentation de Symfony par Jordy

### Développement d'un annuaire

Le besoin est le suivant : Développer un annuaire de contacts dont les contacts pouvent être classés dans un ou plusieurs groupes. Ces groupes peuvent être configurés dans l'application (une zone de liste doit être proposée sur le(s) formulaire(s) d'enregistrement et/ou de modification d'un contact). Il doit être possible d'enregistrer les données suivantes pour chaque contact : nom, prénom, entreprise, date de naissance, adresse, téléphone, groupe(s). Bien évidemment, l'application doit gérer l'ajout, la modification et la suppression de contacts. Elle doit aussi permettre d'afficher tous les contacts, ou les contacts par groupes.

### Contraintes :
* Technos imposées : HTML, PHP, MySQL
* Technos interdites : AJAX, CSS
* Créer une base de données "annuaire" accessible par un utilisateur portant le même nom que la BDD

### Tip :

N'oubliez pas qu'un gros problème est résolu en le scindant en plusieurs petites tâches, faciles à résoudre. Je vous propose de scinder le projet comme suit (mais vous faites comme vous voulez...) :
- Créez d'abord une page formulaire de saisie de contact en HTML, sans vous préoccuper dans un premier temps des groupes. Créez aussi une page destination en PHP, qui enregistre le contact dans une table, et affiche un résultat positif ou un message d'erreur.
- Quand c'est fait, faite la même chose avec les groupes : une page HTML qui propose un formulaire pour ajouter un nouveau groupe. Une seconde page PHP permet d'enregistrer le groupe et d'afficher un message de succès ou d'erreur.
- Créez ensuite une page qui affiche l'annuaire, et une autre page qui affiche la liste des groupes.
- Adaptez maintenant vos codes pour que la saisie du contact permette aussi d'enregistrer le ou les groupes.
- Créez ensuite une page de modification de contact (réfléchissez à exploiter le code précédemment fait...).
- Créez une page pour supprimer un contact.
- Refactorisez votre code pour que l'affichage de l'annuaire permette aussi d'éduter les contacts (ajout/modification/suppression)

### Nouvelles notions :

- Diagramme de séquence
- modèle entité/association