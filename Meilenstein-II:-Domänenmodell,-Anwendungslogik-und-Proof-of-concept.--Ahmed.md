**Domänenmodell**


Das Domäinenmodell  von Meilenstein 1 wurde weiterentwickelt, sodass die Anwendungslogik ausgeprägter und deutlich erkennbar ist.

In unserem Szenario haben wir 3 Probleme festgestellt, mit welchen wir uns befassen wollen:

1- Zu wissen, wo jeder Lieferant zu einem Zeitpunkt sich befindet.

2- Planung der Routen für Fahrer.

3- Zu entscheiden, welcher Fahrer neu einkommende Bestellungen übernehmen soll.

Unsere Anwendungslogik hilft diese Probleme zu beseitigen durch folgende Konzepte:

- Jeder Fahrer Übermittelt seinen Progress dem Management, wenn er eine Bestellung liefert.  

- Jede Bestellung hat eine Wartezeit.

- Die Wartezeit wird berechnet durch die Berechnung der Route von dem aktuellen Standort eines Fahrers zu der angegebene Adresse von dem Kunden und dazu wird noch die Wetterlage in Betracht gezogen. 


Im Domäinenmodell wurde es deutlicher gemacht, wie die Entität Wartezeit generiert wird. Nämlich durch die Entitäten Route (Routeberechnung), Wetterlage und Standort der Fahrer. 

Die Entität Management wurde hinzugefügt, um zu verdeutlichen, dass der Fahrer nach jeder gelieferter Bestellung seinen Standort übermittelt, sodass das Management den Überblick hat, wo sich jeder Fahrer zu jedem Zeitpunkt befindet. Damit ist es möglich die Routen zu berechnen wenn eine neue Bestellung einkommt und zu entscheiden ob es eine Änderung vorzunehmen ist. 



Sowohl Die Route Berechnung als auch die Wetteranlage info werden mit Hilfe eines externen Web services generiert. 

Es gibt eine große Auswahl von Map-Services und Wetterservices Anbietern wie:

Maps API Options: Google Maps, Bing Maps, MapQuest, OpenStreetMap, Here WeGo, Apple Maps, Yandex Maps.

Weather API Options: OpenWeatherMap, Weatherbit, AccuWeather, Dark Sky, Weather2020 


Ein Beispiel, wie die Anwendungslogik aussehen könnte:

Erstens wird die Wartezeit jeder Bestellung berechnet wie folgendes und dem Kunden übermittelt.

Angenommen, Eine Pizza braucht 25 Minuten Backzeit, es wird darauf die Dauer der Route addiert. letztendlich wird die aktuelle Wetterlage in Betracht gezogen und gegebenenfalls wird sich die Wartezeit verlängern Falls nötig.     

Es gilt folgendes Ziel wird mit der Routensuche angestrebt 

-Die Fahrzeit soll so gering wie möglich gehalten werden mit der Voraussetzung, das eine maximale Wartezeit X für einen Kunden nicht überschritten wird.


Ein Beispiel für die Routensuche: (Übernommen von "Projektidee Update #1" in Issues Seite)

Wir gehen von einer Stadt mit 4 Straßen N, O, S und W aus, welche die Himmelsrichtungen repräsentieren und 100 Meter 1 Minute entfernt ist.

Beispiel 1:
Fahrer F wird mit 3 Bestellungen für 200m N (A), 300m O (B) und 800m O (C) . Nach Auslieferung der 1 Bestellung und bei 100m O kommt eine Bestellung für 100m W (D) ein. Fahrer A ist zu dem Zeitpunkt am nächsten an der Pizzeria dran. Soll das System dem Fahrer den Befehl geben umzudrehen um die Bestellung anzunehmen?

a) Würde der Fahrer nicht umdrehen und die 2. und 3. Bestellung ausliefern bevor er zurückfährt, würde die Person B 2 Minuten und C 2+5=7 Minuten warten. Danach würde F 800 Meter zurückfahren um die Pizza abzugeben und 100 weitere, um die Pizza abzugeben. Somit hätte D eine Wartezeit von 2+5+8+1=16 Minuten.

b) Würde F zurückfahren, müsste D 1+1=2 Minuten warten, bevor der Fahrer wieder zu seiner Ursprünglichen Route zurückkehrt und nach 1+1+4=6 Minuten die Pizza bei B und nach 1+1+4+5=11 Minuten die letzte Bestellung C erreicht.

Auf den 1. Blick erscheint das zurückfahren die richtige Entscheidung gewesen zu sein. die insgesamte Wartezeit war 19 anstatt 25 Minuten. Jedoch muss man nun beachten, das wobei die Bestellung von D gerade erst angekommen war, B und C bereits auf die Auslieferung von Pizza A warten mussten. Zu dem Zeitpunkt, als die Bestellung von D ankam, hatten B und C bereits 5 Minuten gewartet(200 bis A, 200 zurück und 100 nach O). Dies würde bedeuten, dass die tatsächliche Wartezeiten in Beispiel a) für B=7, C=13 und D=16, während Sie in b) B=11 C=16 D=2 Somit wäre b immernoch die richtige Strategie gewesen, da die höchste Wartezeit in beiden Beispielen 16 Minuten ist und die Gesamtwartezeit 29 und nicht 36 ist.


Bemerkenswert ist, dass es keine "optimalste" Antwort auf die Frage gibt wie man die Route planen kann. Stattdessen kann je nach subjektiver Meinung für jede alternative argumentiert werden. Wir entscheiden uns stattdessen einfach für eine Ansicht, welche wir später noch ändern könnten wenn sich in der Praxis zeigen würde das diese nicht den gewünschten Erfolg mit sich bringt.

Ab welcher Differenz von maximaler Wartezeit und Gesamtwartezeit lohnt sich ein ändern der Route? Dies gilt es zu bestimmen, damit das System dies als Formel benutzt um zu entscheiden ob sich ein Zurückfahren lohnt. 




**Datenstrukturen**

In unserem Software werden wir folgende Datenstrukturen haben:

**Kunde**{

KundeID=123

Vorname=""

Nachname=""

Adresse=""

Handynummer=123

Bestellungen Bestellung []= array von Besttelungen

}

**Bestellung**{

BestellungID=123

KundeID=123

eingekommenUm= //Uhrzeit

PizzaTyp=

Anzahl=123

Adresse=""

Wartezeit=123 //Wird berechnet und hier gespeichert 


}

**Fahrer**{

FahrerID=123

Vorname=""

Nachname=""

Adresse=""

Bestellungen Bestellung []= //array von aktuellen Bestellungen, die der Fahrer zuständig ist zu liefern 

Route= // wird vom externen Web Service generiert  

}


**Proof Of Concept**: 
Externer Web Service OpenWeatherMap

In unserer Anwendungslogik ist es geplant, die Wetterlage in Betracht zu ziehen bei der Berechnung von der Wartezeit jeder Bestellung. Die Wartezeit kann sich darum verlängern falls nötig.

Mit Hilfe von OpenWeatherMap API werden wir aktuelle Info zur Wetterlage holen und in die Berechnung berücksichtigen


Bevor man die API, benutz braucht man einen API Key. Man kann einen Key kostenlos generieren nachdem man sich registriert hat.

Folgende Seite zeigt die Einschränkungen von der kostenlosen Version:
https://openweathermap.org/price


Schwierigkeiten bei der Ausführung:

Die Api lässt sich sehr leicht ansprechen und die Ausführung ging einfach.

Am Anfang gab es allerdings folgende Fehlermeldung wegen den Permissions "npm update check failed".

Nach weiteren Recherchen wurde folgende Kommando als eine Lösung gefunden 

sudo chown -R $USER:$(id -gn $USER) /Users/{username}/.config

Das Kommando dient zur Änderung der Permissions für die Datei .config  

Die Überprüfung der API wurde mit Hilfe von folgendem Tutorial ausgeführt:

https://codeburst.io/build-a-simple-weather-app-with-node-js-in-just-16-lines-of-code-32261690901d 


Javascript file "WeatherAPI.js" befindet sich auf der Code Seite


**Überlegungen zur Aufgabe 2 vom Bewertungsbogen:**


Primärressourcen/Listenressourcen: Kunden, Bestellungen, Fahrer

Subressourcen: Wartezeit, Route(Fahrer)

Rest Schritten:

1- Ressourcen Adressierung  (eindeutiger Identifier):

Beispiel:

-http://pizzagummersbach.com/customer/1234

-http://pizzagummersbach.com/order/1234

2- Verlinken der Entitäten 

Beispiel: 

<order self= http://pizzagummersbach.com/order/1234>
<driver ref= http://pizzagummersbach.com/driver/1234 />
<customer ref= http://pizzagummersbach.com/customer/1234 />
</order>

3- Verwendung der Standard Verben 

Beispiel:

**Customer** 

POST -> URI(/customer) -> erstellt einen neuen customer. Bei Erfolg kriegt man einen 

Location Header welcher den neuen Customer ID ergibt 

GET -> URI(/customer{customerID}) -> Fragt den Status eines Customer mit einem ID {customerID}


PUT -> URI(/customer{customerID}) -> Aktuallisiert den Customer mit ID {customerID}. Daten werden in der vollen Repräsentation vorgestellt 


DELETE -> URI(/customer{customerID}) -> Customer mit ID {customerID} wird gelöscht 


Path vs Query Parameter:

Query Parameter
GET/customer?id=1234 -> damit können wir den Customer mit id = 1234 rausfiltern

Path Parameter
GET/customer/1234 -> damit können wir den Customer mit id = 1234 identifizieren 



4- Repräsentation

GET/customer/1234

Host: pizzagummersbach.com

Accept:customer/json


{"customer":

    {

     "vorname" : "Michael"

     "Nachname" : "Müller"

      ......

     }

}


5- Zustandslose Kommunikation 

Beispiel:

GET/customer/1234

Host: pizzagummersbach.com

Accept: customer/order.json

....

shutdown

update software 

replace software 

startup

...

GET/customer/1234/order/1234

Host: pizzagummersbach.com

Accept: customer/order.json

<order> .... </order>







