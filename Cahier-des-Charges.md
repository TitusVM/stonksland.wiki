**Cahier des Charges**

Le but est de créer une application de représentation des monnaies du monde. Cette application se présentera sous la forme d’une liste des monnaies du monde, une carte du monde et une fenêtre d’infos sur la monnaie particulière ainsi qu’une illustration des pièces et billets. Qt sera utilisé pour la partie graphique, C++ pour le code.

Dans un premier temps il faudra trouver les données nécessaires (liste de monnaies et pays associés) et les afficher de manière convenable sur Qt. Une fois réussi, il sera question de représenter le pays de la monnaie sélectionnée sur la carte. Une représentation visuelle (le pays s’illumine en rouge e.g.) sera nécessaire. Et finalement il sera question d’une fenêtre (ou partie supplémentaire de la fenêtre initiale) qui servira d’afficher les détails de la monnaie (symbole, code ISO etc…). Ainsi on pourra ajouter une représentation visuelle (sous la forme d’animation ou simplement une image) des monnaies en circulation (billets et pièces).

**Objectifs principaux :**
* Liste des monnaies (représentation sur Qt)
* Pays associés (représentation sur Qt)
* Interactivité liste de monnaies (cliquer sur une monnaie fait quelque chose ergo affiche le-s pays plus les infos pratiques)

**Objectifs secondaires :**
* Carte du monde avec frontières de pays (peu importe si les régions ou continents ont la même monnaie)
* Le-s pays est-sont illuminé-s sur la carte
* Recherche inverse (cliquer sur un pays sur la carte pour en trouver la monnaie associée)

**Nice-to-have :**
* Interactivité carte (zoom, déplacement, dézoom)
* Photo des monnaies en circulation<sup>1</sup>

**Las Vegas :**
* Animation de la monnaie dans la partie infos pratiques<sup>1</sup>

**Changement d'idées et ajouts bonus**

<sup>1</sup>    Après avoir terminé toutes les itérations avec énormément d'avance, basiquement ça nous a prit la moitié du temps prévu, nous nous sommes mis d'accord sur le fait que personne ne voulait aller chercher des images pour plus d'une centaine de monnaies différentes. Nous avons donc abandonné délibérément ces deux tâches pour en réaliser des nouvelles.

**Nouvelles tâches (itération bonus) :**
* Récupération du taux d'échange de la monnaie sélectionnée en euro via l'api exchanceratesapi.io
* Convertisseur de monnaies (monnaies choisissables via des listes déroulantes)
* Affichage d'un graphique avec la fluctuation du taux d'échange de l'euro vers la monnaie choisie)
* Nouvelle fenêtre avec un marché d'actions via l'api api.marketstack.com

**Remarques :**
* Chaque itération est considérée comme indépendante et peut possiblement être un livrable pour la fin du projet.
* Le projet ne fonctionne pas sous Qt 6, nous utilisons le widget QWebEngineView qui existe sous Qt 6 mais qui ne fonctionne pas ou du moins ne nous permettait pas de faire ce que nous voulions avec la map. Il faut utiliser la version 5.15.1 de Qt.