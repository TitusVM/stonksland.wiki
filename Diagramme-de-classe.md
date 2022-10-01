```mermaid
classDiagram

class Api{
#QString key
+dl() QString
+dl(QDate) QString
+extractRates(QString) QMap<QString,double>
}

class Cache {
#QString dir
#QMap<QString,QString> cache
+contains(QString) bool
+get(QString) QString
+add(QString,QString) void
}

class Country{
#String name
#Currency currency
+getName() QString
+getCurrency() Currency
}

class Currency{
#String name
#String symbol
#String iso
+getName() QString
+getSymbol() QString
+getISO() QString
+operator==(Currency const&) bool
}

class CurrencyExchanger {
-QLabel *valueUnit
-QLineEdit *resultConv
-QComboBox *comboListA
-QComboBox *comboListB
-QLineEdit *valueConv
-QMap<QString, double> rates
+compute(QString, QString) void
#convert(int) void
#convert(QString) void
}
<<QWidget>> CurrencyExchanger

class ExchangeRate {
-QGridLayout *layout
-QLabel *exchangeRate
-QLabel *title
-QMap<QString, double> rates
+updateRate(QString) void
}
<<QWidget>> ExchangeRate

class GetInfo{
#vector<Country> countries
#vector<Currency> currencies
+findCountries(Currency) vector<Country>
+findCountry(QString) Country
+findCurrency(Country) Currency
+findCurrency(QString) Currency
}

class Graph{
+display(QString,QLineSeries*) void
}
<<QChartView>> Graph

class infosMonnaie{
-QLineEdit *country;
-QLineEdit *currency;
-QLineEdit *symbol;
-QLineEdit *ISO;
-QLabel *countryFlagLabel
-ExchangeRate *exchRate
-Graph *graph
-Cache cacheCurrent
-Cache cacheHistorical
-Api api
+setInfos(QString, QString, QString, QString) void
}
<<QWidget>> infosMonnaie

class List{
+List(vector<Currency>)
}
<<QListWidget>> List

class Map{
#Maprender *mapRender
+highlight(QString) void 
+reset() void
}
<<QWidget>> Map

class MapRender{
#resizeEvent(QResizeEvent*) void override
+countryClickedJs(QString) void 
+connectedJs() void
}
<<QWebEngineView>> MapRender

class StockMarket {
-QJsonDocument *json_list
-QNetworkRequest *request
-QByteArray *reply_data
-QString *marketIndex
+compute(QString,QString) void
#slotNewManagar(QNetworkReply*) void
}
<<Graph>> StockMarket

class StonksLand{
#GetInfo *infos
}
<<QWidget>> StonksLand

GetInfo *-- Country
GetInfo *-- Currency
Map *-- MapRender
StonksLand *-- GetInfo
StonksLand *-- infosMonnaie
StonksLand *-- Map
StonksLand *-- List
StockMarket *-- Cache
infosMonnaie *-- Cache
infosMonnaie *-- CurrencyExchanger
infosMonnaie *-- Graph
infosMonnaie *-- ExchangeRate
infosMonnaie *-- StockMarket
StockMarket <|-- Graph
infosMonnaie *-- Api
```