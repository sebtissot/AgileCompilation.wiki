`dans cette page, je vais decrire les quelques mechanismes et interraction que vous pouvez mettre en place de l'idée à la mise en production en m'inspirant du model décrit dans mon entreprise il y a quelques annéees`

# Boucle et Feedback reste le principal principe
## Petite minute théoriques
### Lorsqu'on travail sur quelques choses, il y a 3 grands domaines
* Ce qu'on sait (des mesures, des faits, des choses deja faites, ...)
* Ce qu'on sait ne pas savoir (les risques, les choses incertaines : l'utilisateur va t il reagir comme ci ? si les volumes font X10, comment vont réagir les perf ?
* Ce qu'on ne sait pas qu'on ne sait pas (ah ah ! ben la on a interet a experimenter si on veux reduire ce champs)

## Description du model et des etapes
### 2 grands volets avec un pivot entre les deux
#### Identifier, prioriser les idées, les sujets

#### "Cadre l'idée" ... reflechir, exprimer, challenger les premiers éléments qui constituent le Lean Canvas:
* Quel problem cherche t on a resoudre ?
* Qui a le probleme ? Dans cette section, on essaye d'identifier des segments d'utilisateurs pour connaitre les gens a interroger [voir les persona](./Frameworks-et-Techniques#persona)
#### Definir l'impact attendus
* Quels elements nous permettrons de dire que c'est un succés

_`cela semble difficile de dissocier ces 3 premiers points. Dans une approche lean, il va de soit qu'il ne faut pas passer des semaines sur ces etapes`_

#### Definir les options qui peuvent nous permettre de repondre au probleme, ou dans un premier temps apprendre sur le sujet, les problemes, les utilisateurs
voici quelques techniques qui vont nous aider ici:
* [IMPACT MAPPING]()
* [STORY MAPPING]()

#### Def of Ready
* Clarifier les attendus et critères d'acceptances
* avoir des User Story qui répondent au mieux au **I.N.VE.S.T.** 
* Discussion - Behavior Driven Developpement

#### Dev / CI / CD
* Développer avec des pratiques de Crafstmanship (prendre soin de son code, TDD, Pair prog)
* Integration continue
* Déploiement automatique jusqu'à l'environnement que l’équipe aura défini.

#### Mesurer l'impact
* Usage (monitorer les fonctions utilisées, les parcours, les rebonds, et peut-etre plus dur mesurer les gains utilisateurs)
* Key Metrics (Funel : [AARRR]())

### Prise de decision sur la suite de l'idée
de manière simplifiée on peut diviser en 3 décisions:
1. Continuer et developper une nouvelle feature dans la direction de la vision produit initiale
2. Pivoter et revoir les options possibles (cad changer la vision du produit grace aux enseignements tirés)
3. Stopper l'initiative
