# Sommaire
- [Installation](#installation)
- [Utilisation](#utilisation)
  * [Premier lancement](#premier-lancement)
    + [Execution](#execution)
    + [Infos pratiques](#infos-pratiques)
  * [Lancement réussi](#lancement-réussi)
    + [Fenêtre principale](#fenêtre-principale)
    + [Fonctionnalités fenêtre principale](#fonctionnalités-fenêtre-principale)
      - [0. Carte](#0-carte)
      - [1. Liste de sélection de monnaie](#1-liste-de-sélection-de-monnaie)
      - [2. Case infos particulières](#2-case-infos-particulières)
      - [3. Case taux échange](#3-case-taux-échange)
      - [4. Bloc conversion monnaie](#4-bloc-conversion-monnaie)
      - [5. Le graphe historique](#5-le-graphe-historique)
      - [6. Le bouton activation de la fenêtre marché](#6-le-bouton-activation-de-la-fenêtre-marché)
  * [Fenêtre secondaire](#fenêtre-secondaire)


# Installation
Il y a deux façons d'installer StonksLand:

* Un simple exécutable Windows à télécharger [ici](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/conception-logiciel-intro-donnees/g6/-/releases). Il s'agit d'un fichier `.exe` que l'on pourra exécuter, pourvu que les dépendances (dlls Qt5) doit installées (dans le dossier de l'exe ou dans le path). Pour faciliter l'exécution post-installation, on pourra tout simplement créer un raccourci vers le bureau dans les options click-droit Windows.

* Alternativement, on peut aussi cloner le dépôt [git](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/conception-logiciel-intro-donnees/g6) et compiler utilisant [Qt Creator](https://www.qt.io/download-qt-installer). Pour la compilation, il est nécessaire d'avoir un compilateur Qt5 car en version Qt6.1.0 le widget `QWebEngineView` n'existe pas. Dans la version beta Qt6.2.0, le widget est inclus mais ne fonctionne pas.

# Utilisation

## Premier lancement
### Exécution
Une fois l'exécutable téléchargé ou le code compilée, on peut exécuter l'application en double-cliquant sur le fichier `.exe`. Cela aura comme effet de lancer la première exécution. Pour l'installation via téléchargement direct de l'exécutable, cela génèrera les dossiers et fichiers nécessaires au fonctionnement de l'application. C'est pour cette raison, qu'il est conseillé de garder le `.exe` dans un dosier prévu à cet effet uniquement pour ne pas avoir un surplus de dossiers et fichiers quelque part où ils ne sont pas souhaités.

### Infos pratiques
Au premier lancement l'appli va donc générer les dossiers et fichiers nécessaires. Elle va télécharger automatiquement les taux d'échanges des monnaies et les taux d'échanges historiques. Cela peut, dans certains cas, causer une attente de quelques secondes. Lorsque les informations sont téléchargés ils sont sauvegardés dans un `cache` (un endroit réservé en mémoire secondaire, le disque dur de l'ordinateur) pour rendre les futures requêtes plus rapides. Ceci est aussi très efficace pour réduire le nombre de requêtes réseaux. Le cache peut reconnaître une information obsolète et va donc automatiquement envoyer une nouvelle requête pour les informations plus actuelles.

## Lancement réussi
### Fenêtre principale
Lorsque le programme démarre, on peut voir un écran ressemblant à celui-ci:

![StonksLand](/uploads/716bc0f5865cf35f0dccd481c7cfb304/StonksLand.png)

Ceci est la fenêtre principale de l'application. Elle contient toutes les fonctionnalités. 

### Fonctionnalités fenêtre principale
![StonksLand_explained](/uploads/e60c24db6e32e23f8353e053526b522d/StonksLand_explained.png)

**1.** La liste de sélection d'une monnaie

**2.** L'affichage des informations liés à cette monnaie

**3.** L'affichage du taux d'échange à partir de l'Euro de la monnaie

**4.** Le convertisseur de monnaie

**5.** Le graphe de l'historique du taux d'échange de la monnaie

**6.** Le bouton pour activer la fenêtre de graphes d'actions et marchés importants

#### 0. Carte
La carte sert uniquement dans le cas où on veut connaître les informations sur un pays spécifique. On peut zoomer en utilisant la molette et naviguer la carte en utilisant les flèches ou encore les barres de défilement (en appuyant sur la touche contrôle `Ctrl` et en actionnant la molette de la souris, on peut défiler horizontalement). Une fois le pays sélectionné, ce-dernier s'illumine sur la carte et les détails de sa monnaie principale sont affichés dans la case informations (2. et 3.).

#### 1. Liste de sélection de monnaie
On peut faire défiler la liste grâce à la molette. Lorsque l'on clique sur une monnaie, les informations de cette dernière s'affiche dans la case informations (2. et 3.). Le-s pays qu'utilise-nt cette monnaie particulière sont illuminés sur la carte.

#### 2. Case infos particulières
Cette case est destinée à afficher les informations utiles liées à la monnaie sélectionnée:
* Le-s pays qu'utilise-nt cette monnaie (ainsi que son drapeau s'il se s'agit d'un seul pays)
* Sa devise
* Son symbole **(parfois les symboles sont en écriture droite vers gauche, le symbole est alors à droite de la case)**
* Son code ISO
Ces informations sont mis-à-jour lorsqu'une nouvelle monnaie ou un pays sont sélectionnés.

#### 3. Case taux échange
Le taux d'échange avec l'euro est affiché dans la case grise. Il s'agit d'un taux en temps réel et sera mis-à-jour toutes les 24h.

#### 4. Bloc conversion monnaie
Le convertisseur de monnaie est utilisable à tout moment. Sa fonctionnalité est la suivante:
* Choisir la monnaie de la valeur que l'on souhaite convertir dans la liste défilante de gauche 
* Choisir la monnaie vers laquelle on souhaite convertir dans la liste de droite
* Taper la valeur que l'on souhaite convertir dans la case blanche prévue à cet effet
* Le résultat est affiché dans la case grise

**Remarque: Il est possible de rechercher des codes monnaies dans les listes. Ceci est accomplit en ouvrant les listes et en tapant les premières lettres de la monnaie que l'on recherche, au clavier.**

#### 5. Le graphe historique
Ce graphe montre les variations du taux déchange depuis un nombre d'années variant. le nombre d'années varie selon les monnaies dû à leur jeune âge ou encore le manque d'informations publiques. Le taux d'échange est en fonction de l'Euro.

#### 6. Le bouton activation de la fenêtre marché
Ce bouton active une fenêtre secondaire qui est expliquée ci-dessous.

**Attention: l'activation de la fenêtre secondaire peut, en certains cas, prendre plusieurs secondes. Ceci est dû au nombre considérable d'informations qui doivent être téléchargées dynamiquement. Ce temps d'attente peut varier en fonction de la vitesse de la connexion internet de l'ordinateur. Il n'est pas conseillé presser le bouton plusieurs fois, cela ne rendra pas son exécution plus rapide!**

## Fenêtre secondaire
Cette fenêtre est activé par la pression du bouton "Display Live Markets". Elle affiche une sélection de plusieurs marchés de la bourse ainsi que des actions importantes.

![StonksLand_graphs](/uploads/1cb5de125651cd7c0c3deb8a683e7ea3/StonksLand_graphs.png)

Elle n'a pas de fonctionnalités supplémentaires.