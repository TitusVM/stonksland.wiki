# Sommaire
- [Informations pratiques](#informations-pratiques)
  * [Version de Qt](#version-de-qt)
  * [APIs](#apis)
    + [Les taux échanges case 3](#les-taux-échanges-case-3)
    + [Le graphe historique des taux 5](#le-graphe-historique-des-taux-5)
  * [Cache](#cache)
  * [CSV](#csv)
  * [getInfo()](#getinfo--)
  * [Les widgets importants](#les-widgets-importants)
    + [Infos monnaies](#infos-monnaies)
  * [Les graphs](#les-graphs)
    + [Le graphe du taux échange](#le-graphe-du-taux-échange)
    + [La fenêtre secondaire](#la-fenêtre-secondaire)

# Informations pratiques
## Version de Qt
L'application est codée et compilée avec [Qt](https://www.qt.io/download-qt-installer). On a utilisé `Qt5` dû au non-fonctionnement de `QWebEngineView` dans les releases `Qt6.1` et la beta `Qt6.2.0`. `QWebEngineView` est nécessaire pour afficher le `svg` de la carte du monde. Pour passer à une version plus récente de Qt que `Qt5`, la reprogrammation de la carte et de son interactivité serait incontournable.

## APIs
StonksLand utilise deux API pour ses fonctions en temps réels (se référer au wiki utilisateurs points [3.](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/conception-logiciel-intro-donnees/g6/-/wikis/Documentation-pour-utilisateur#3-case-taux-%C3%A9change), [5.](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/conception-logiciel-intro-donnees/g6/-/wikis/Documentation-pour-utilisateur#5-le-graphe-historique) et [Fenêtre secondaire](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/conception-logiciel-intro-donnees/g6/-/wikis/Documentation-pour-utilisateur#fen%C3%AAtre-secondaire)).

### Les taux échanges case [3](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/conception-logiciel-intro-donnees/g6/-/wikis/Documentation-pour-utilisateur#3-case-taux-%C3%A9change)

Dans la classe `Api` on fait deux requêtes séparées. La première est pour cette case, la deuxième pour le graphe [5.](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/conception-logiciel-intro-donnees/g6/-/wikis/Documentation-pour-utilisateur#5-le-graphe-historique). On regarde la première requête ici.

```c++
QString Api::dl() {
  QEventLoop loop;
  QNetworkAccessManager *manager = new QNetworkAccessManager();
  QObject::connect(manager, &QNetworkAccessManager::finished, &loop, &QEventLoop::quit);
  QNetworkRequest request;
  request.setUrl(QUrl("http://api.exchangeratesapi.io/v1/latest?access_key=" + key + "&base=EUR"));
  QNetworkReply* reply = manager->get(request);
  loop.exec();
  QString answer = reply->readAll();
  return answer;
}
```

Lors de la construction d'un élément Api (sans paramètres), un requête réseau est envoyée. Celle-là contient le lien de l'API ainsi que les paramètres:

* `http://api.exchangeratesapi.io/v1/latest?access_key=`
* `key` est la variable qui contient la clé API (qui est nécessaire pour faire des requêtes)
  * Pour obtenir une clé API se référer à sa [documentation](https://exchangeratesapi.io/documentation/)
* `&base=EUR` donne l'information à l'API que l'on recherche les taux avec comme base d'échange l'Euro
  * On a choisi l'Euro car cela paraissait le plus pertinent, pour recevoir une liste plus grande de taux d'échanges interactif, il aurait fallu payer un abonnement à l'API

Une fois la clé vérifiée, l'API renvoie une réponse sous forme de `json`. Elle est lue par la commande `readAll()`, son contenu est mis dans une chaîne de caractères, `answer` et est retournée. Une vérification de la réponse est aussi implémentée mais ne peut pas être exécutée ici car les données ne sont pas encore sous forme de json pour Qt. Qt les considère encore comme packets réseau et ne peut donc pas les lire de manière usuelle. On verra la vérification du `json` ultérieurement.

La classe `Api` a été implémentée pour faciliter les requêtes réseaux. Au début de la conception, les requêtes étaient faites de manière directe dans le code des widgets qui en avait besoin. Lors du premier release la décision été prise, de rendre cela plus simple et efficace avec cette classe.

Le `QEventLoop` a pour but de faire attendre la méthode `Api` jusqu'à ce que l'intégralité de la réponse est arrivée. `QNetworkAccessManager` émet le signal `finished()` lors de sa termination et poursuivit l'exécution.

### Le graphe historique des taux [5](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/conception-logiciel-intro-donnees/g6/-/wikis/Documentation-pour-utilisateur#5-le-graphe-historique)

En ce qui concerne le graphe historique, on a implémenté une méthode différente de la classe `Api`. Cette méthode ne diffère que peu de celle ci-dessus. La différence est dans le paramètre donné `QDate date` qui sert à spécifier la date du taux d'échange recherché:

```c++
QString Api::dl(QDate date) {
  QEventLoop loop;
  QNetworkAccessManager *manager = new QNetworkAccessManager();
  QObject::connect(manager, &QNetworkAccessManager::finished, &loop, &QEventLoop::quit);
  QNetworkRequest request;
  request.setUrl(QUrl("http://api.exchangeratesapi.io/v1/" 
  + date.toString("yyyy-MM-dd") + "?access_key=" 
  + key + "&base=EUR"));
  QNetworkReply* reply = manager->get(request);
  loop.exec();
  QString answer = reply->readAll();
  return answer;
}
```
L'élément à noter ici est:
* Le changement de l'`url` de la requête, on cherche à recevoir les quotas historiques d'une monnaie particulière et non pas les taux d'échange actuels
  * `date.toString("yyyy-MM-dd")` dans le lien permet de spécifier la date du taux d'échange que l'on cherche à recevoir
  * Pour en savoir plus se référer à la [documentation](https://exchangeratesapi.io/documentation/) de l'API

**Remarque:** Pour tous les éléments graph ayant besoin des APIs la méthode `extractRates(QString json)` de la classe `Api` est utilisée. Elle  sert à extraire les données importantes de la réponse. Ces-dernières sont retournés sous forme de `QMap<QString, double>` (un graphe (x;y) en quelque sorte):

```c++

QMap<QString, double> Api::extractRates(QString json) {
  QJsonDocument jdoc = QJsonDocument::fromJson(json.toUtf8());
  QMap<QString, double> rates;
  QJsonObject jobjRates = jdoc["rates"].toObject();
  QJsonObject::iterator it = jobjRates.begin();
  for (; it != jobjRates.end(); ++it) {
    rates.insert(it.key(), it->toDouble());
  }

  return rates;
}
```

## Cache
La classe `cache` permet d'éviter de devoir faire des requêtes réseau à chaque fois que le programme a besoin de données spécifiques. En effet, elle sauvegarde les données sur la mémoire secondaire. Ceci est évidemment moins efficace que de les lire depuis la mémoire principal mais a comme considérable avantage de demander moins de ressources réseau.

Le cache est construit grâce aux méthodes suivantes: 
* `Cache::add(QString name, QString content)`, on ajoute au cache
* `QString Cache::get(QString name)`, on récupère la donnée de nom `name`
* `Cache::contains(QString name)`, on teste si la donnée est dans le cache ou pas

Les données du cache sont accessibles en mémoire secondaire pendant **24h**. Une fois le temps écoulé, à la prochaine exécution de l'application, les données sont remplacées par des nouvelles.

## CSV
Les bases de données `.csv`, par exemple la liste des pays avec leur monnaie correspondante, sont lus grâce à la classe `csv`. cette classe a été très légèrement modifié depuis l'exemple donné [ici](https://stackoverflow.com/questions/1120140/how-can-i-read-and-parse-csv-files-in-c). Typiquement, les `string` sont remplacés par des `QString` etc... Appart cela, le code et l'essentiel restent les mêmes.

Il y a dans cette classe une méthode en particulier:
* `readCSV()`, elle permet de lire un fichier `file` ligne par ligne pour en faire un tableau sous forme de: `std::vector<std::vector<std::string>>` (vecteur de vecteurs de chaînes de caractères)
  * Pour plus de précisions voir le [post stackoverflow](https://stackoverflow.com/questions/1120140/how-can-i-read-and-parse-csv-files-in-c)

## getInfo()
La classe `GetInfo` permet de sortir des données de manière formatée d'un fichier. Elle utilise les fonctionnalités de la classe `csv` pour lire le fichier donné en paramètre et en construit un tableau.

Ses méthodes permettent de trouver un ou plusieurs pays dans son tableau ou encore trouver une monnaie. Ces méthodes sont respectivement: 
* `GetInfo::findCountry(QString name)`, trouver un pays à partir d'un nom de pays (click de souris sur la carte typiquement)
* `GetInfo::findCountries(Currency currency)`, trouver un pays à partir d'une monnaie (sélection d'une monnaie dans la liste prévue à cet effet)
* `GetInfo::getCurrencyList()`, permet de retourner toutes les monnaies pour la création de la liste en début d'execution du programme

## Les widgets importants
La fenêtre principale est divisée en 3 parties:
* La partie liste de monnaies, un simple widget `QListWidget` auquel on ajoute les monnaies lus à partir du `csv`
* La partie carte, qui n'est en fait qu'un `svg` à base de javascript pour retourner le nom de pays lors d'un évènement souris
* La partie infos monnaie, qui représente l'intégralité du bas de la fenêtre principale ainsi que la fenêtre secondaire

Nous ne verrons que la dernière de ces trois parties car c'est la seule qui contient un semblant de difficulté.

### Infos monnaies
Le constructeur de la classe `infosMonnaie()` construit en effet plusieurs choses:
* Les quatre label des infos monnaies
* Les quatre zones de texte pour les infos détaillées de la monnaie
* Le drapeau du pays quand ce dernier est affichable
* Le taux d'échange en EUR et son titre
* Le convertisseur `CurrencyExchanger` voir [ici](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/conception-logiciel-intro-donnees/g6/-/blob/master/StonksLand/currencyexchanger.cpp)
* Le graphe de l'EUR vers la monnaie sélectionnée dans la liste voir [ici](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/conception-logiciel-intro-donnees/g6/-/blob/master/StonksLand/graph.cc), on verra les spécifications des graphs ci-dessous
* Le bouton activant l'affichage de la fenêtre secondaire

## Les graphs
On a construit une classe `graph` relativement trivial. Il est potentiellement pertinent de noter que cette dernière construit tous les graphs de l'application.

### Le graphe du taux échange
Ce petit graphe appartenant au widget `infosMonnaie` est un objet `graph`. 

### La fenêtre secondaire
Simplement une fenêtre avec 8 objets `graph`.