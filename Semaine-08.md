## Lundi 

### Intro à expressJS !
(exercice)[https://github.com/SimplonAuch/Intro-express-js]

## Mardi

### Le jeu de la vie, version client/serveur !

Créer une grille HTML (x par y). Tous les 500ms, un objet est ajouté quelque part sur la grille (position aléatoire). Cet objet peut être :
- un végétal
- une bestiole herbivore
- une bestiole carnivore
- un cailloux de taille 1x1, 2x1, 1X2 ou 2x2

Vous vous en doutez, le vétégal est mangé par l'herbivore, qui est lui-même mangé par le carnivore, et le cailloux écrase tout ! Oui, il tombe du ciel, ne me demandez pas pourquoi ;)

Pour simplifier, les objets sont immobiles, mais quand ils viennent se positionner sur la grille, ils mangent tout ce qui se trouve sur l'ensemble des 8 cases autour d'eux (et qui est comestible pour eux, évidemment !)

Tous les 10 cycles, les végétaux croissent et s'étendent sur la grille.
Les herbivore meurent au bout de 30 cycles et les carnivores meurent au bout de 15 cycles.

Si un herbivore ou un carnivore ne mange pas pendant 10 cycles, il meurt.

Techniquement, vous allez faire appel à des scripts côté serveur pour la génération de la grille, et la création des objets. La vie du monde peut être codée côté client !