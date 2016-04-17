                                      ![equal-IT Logo](http://equal-it.de/pictures/equalIT_Logo.png)
  
# LIV - Lebensmittelinhaltsstoffverifizierer
**Eine Smartphone-App, die Menschen mit Lebensmittelunverträglichkeiten unerwünschte Inhaltsstoffe von Lebensmitteln auf einen Blick erfassen lässt.**  
  
  
## Projektorganisation  

### Projektteam  
Das Team equal-IT besteht aus den nachfolgend genannten Teammitgliedern.  
Die Projektleitung obliegt Frau Martus. 

| Teammitglied     | Slack | mailto  |
|------------------|-------|---------|
| TEAM equal-IT     | [team@slack](https://beuthswtprojekt.slack.com/archives/equal-it)     | team@equal-IT.de   |
| Anne Martus      | [anne@slack](https://beuthswtprojekt.slack.com/messages/@anne_martus)     | anne@equal-IT.de    |
| Anica Vollbrecht | [anica@slack](https://beuthswtprojekt.slack.com/messages/@anica_vollbrecht)     | anica@equal-IT.de   |
| Melanie Maloku   | [melanie@slack](https://beuthswtprojekt.slack.com/messages/@melanie)     | melanie@equal-IT.de |
| Felix Wyrwal     | [felix@slack](https://beuthswtprojekt.slack.com/messages/@felixwyrwal)     | felix@equal-IT.de   |
| Kevin Prause     | [kevin@slack](https://beuthswtprojekt.slack.com/messages/@kevin)     | kevin@equal-IT.de   |

### Projektkommunikation/ Projektmanagement  
Als primäre Kommunikationsmittel während der Projektphase werden die nachfolgenden Tools/ Frameworks festgelegt.  
   
**JIRA**  
Projektmanagement-Tool, welches dem Überblick zu laufenden, ausstehenden sowie fertiggestellten Aufgaben dient. Darüberhinaus können entsprechende Statusberichte nach Bedarf in verschiedenen Formen und mit selektierten Daten ausgegeben werden.    
Das Projekt wird in Sprints organisiert, die vom Team nach erfolgter Aufwandsschätzung festgelegt werden. Die Epics mit zugehörigen Stories entsprechen den Meilensteinen des Projektes.  
_Da das primäre Selbstverständnis von equal-IT Transparenz ist, wird dem Dozenten Prof. Dr. Stefan Edlich ein Zugang eingerichtet und zugesandt, in dem er bei Bedarf grundlegende, inhaltliche und organisatorische Prozesse nachvollziehen kann._  
  
**Slack**  
Messanger zum schnellen Informationsaustausch projektintern, sowie der Kommunikation mit den Dozenten.   

**Skype/ Adobe Connect**  
Chaträume, welche während des Projektes für regelmäßige Teammeetings genutzt werden.

**E-Mail**  
Zum Versenden von 

 

  



## Projektziel
 
Die zu erstellende App soll via scannen des Barcodes eines Lebensmittels, dem Nutzer in Form einer Ampel darstellen, ob es die via Filterkriterien zuvor definierten, auszuschließenden  Inhaltsstoffe enthält oder unbedenklich ist. 
  
Menschen, die aus verschiedenen Gründen bestimmte Inhaltsstoffe in Lebensmitteln nicht zu sich nehmen können oder möchten, müssen beim Einkauf im Supermarkt oft viel Zeit investieren, um die gewünschte Information aus der Liste der Inhaltsstoffe herauszusuchen. Hierbei helfen soll "LIV" - der Lebensmittelinhaltsstoffverifizierer von equal-it.

Produkte, die mit einem (europäischen) Barcode (EAN) versehen sind, können mit einem mobilen Endgerät gescannt werden. Über eine klare Ampel-Anzeige können Nutzerinnen und Nutzer auf einen Blick erkennen, ob das Produkt einen der zuvor angegebenen Inhaltsstoffe enthält. Lästiges Durchlesen der Inhaltsstoffliste entfällt. Bedingung ist, dass das Produkt in der mit der App verknüpften Datenbank mit den entsprechenden Daten hinterlegt ist. 


### Anwendungsfälle/ Grundfunktionen  
  
**_Als_**    Nutzer mit Lebensmittelmittelunverträglichkeit  
**_Möchte ich_**    nicht gewünschte Inhaltsstoffe via Filterbedingungen wie z.B. Laktose auswählen  
**_So dass_**    die Produkte auf diesen Inhaltsstoff hin überprüft werden.

**_Als_**   Nutzer mit Lebensmittelmittelunverträglichkeit  
**_Möchte ich_**    den Barcode des von mir gewählten Produktes einscannen  
**_So dass_**    ein Abgleich zwischen den Filterkriterien und Produktdaten erfolgen kann.  
  
**_Als_**   Nutzer mit Lebensmittelmittelunverträglichkeit  
**_Möchte ich_**    in einer Ampel dargestellt bekommen, ob das Produkt die von mir als unverträglich definierten Inhaltsstoffe enthält  
**_So dass_**    ich anhand dessen entscheiden kann, ob ich dieses Produkt käuflich erwerben/ zu mir nehmen möchte.  
  
  
### Muss-Kriterien

**Filter-Inhaltsstoffe**  
Der Nutzer/ die Nutzerin erhält die Möglichkeit einen Filter für die von ihm/ ihr individuell zu überprüfenden Inhaltsstoffe auszuwählen. Die folgenden Filterkriterien kommen dafür in Frage: 
* **laktosefrei**
* _glutenfrei_  
* _bio_  
* _vegan_  
* _vegetarisch_  
* _diätisch_  
 
Ziel dieses Projektes ist in erster Linie der Abgleich des Kriteriums **laktosefrei**. Alle weiteren werden bei freien Kapazitäten / kostenfreien Webservices hinzugefügt. 
  
**Barcode-Scanner**  
Über die Kamera des Smartphones kann der Barcode des Lebensmittels gescannt werden.

**Ampelvisualisierung**  
Ein Abgleich der Produktdaten über den gescannten Barcode des Produktes mit den zuvor definierten Filterkriterien hat als Ergebnis die folgende visualisierte Anzeige:

| Ampelfarbe | Bedeutung                                                                                  |
|------------|--------------------------------------------------------------------------------------------|
| rot        | Das Produkt enthält einen der zuvor ausgewählten Inhaltsstoffe.                            |
| gelb       | Das Produkt ist noch nicht in der Datenbank enthalten bzw. die Angaben sind unvollständig. |
| grün       | Das Produkt enthält keinen der zuvor ausgewählten Inhaltsstoffe                            |
  
### Wunsch-Kriterien  

* Möglichkeit, nicht in der Datenbank enthaltene Lebensmittel in der/einer OpenSource-Datenbank auf Wiki-Prinzip zu ergänzen  
* Produktinformationen  
 * Fair Trade
 * Herkunftsland
* Nährwertangaben
* Möglichkeit Fehler zu melden


## Lösungsansätze  
  
**API / Programmierstellen**  
[Laktonaut](http://www.laktonaut.de/api-doku.html) stellt eine Programmierschnittstelle (API) zur Verfügung, über die fremde Anwendungen Informationen aus der Lebensmitteldatenbank beziehen können um diese mit einer EAN/ Barcode-Nummer zu vergleichen und auf die Merkmale laktosefrei/ laktosehaltig hin zu überprüfen.

Darüber hinaus gibt es weitere Projekte, welche Produktzusammensetzungen in Datenbanken sammeln und mit der EAN verknüpfen. Beispielsweise aufzuführen sei hier http://opengtindb.org, welches nach dem Wiki-Prinzip Daten sammelt und gegen eine Spende Datenbankzugriff gewährt.  
Inwieweit im Rahmen dieses Projektes weitere Schnittstellen genutzt werden, wird .....
  
**Barcode-Scanner**  
Barcode-Scanner wird über das xy-Plug-In auf xyz-Art implementiert


  
**Gestalten des GUI**  
Wird mit dem Tool xy angestrebt , soll den Gestaltungsgrundsätzen entsprechen sowie  
...... Usabilty...........  
  
**Programmieren der Anwendung**  
xyz
  
  
## Meilensteinplanung  
  
| Epic            	| Story/ Aufgabe                                                                                                                                                                                            	| Ergebnis              	|
|-----------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-----------------------	|
| Analyse         	| Beschreiben des Projektziels,   Recherche technische Umsetzungsmöglichkeiten                                                                                                                              	| Exposé, Konzept   	|
| Design          	| Mock-Up erstellen                                                                                                                                                                                         	| Umzusetzendes GUI     	|
| Implementierung 	|                                                                                                                                                                                                           	| lauffähige App        	|
| Test/ Abnahme   	| Test der lauffähigen Komponente durch unterschiedliche (Test-) Nutzer (auf unterschiedlichen Plattformen), Einreichen zur Abnahme durch die Dozenten, Anpassen eventueller Änderungswünsche 	| Abnahmereifes Produkt 	|
| Dokumentation   	| Überarbeitung der laufenden Doku/ Erstellen der Doku                                                                                                                                                      	| Übergabedokumentation 	|
 
  
  
### Fahrplan / Teilschritte

**Analyse**
 
* Akteure und Anwendungsfälle (Use-Case Diagramm), 

**Definition**

* Requirements (Epics, Beschreibung, Grad der Verbindlichkeit und Priorität)
* funktionale und nicht funktionale Anforderungen
* Datenmodell

**Entwurf**

* Zusammensetzung des Programms, Hierarchie, etc.
* Entwurf der Systemkomponenten
* Benutzeroberfläche (Mock-up)
* Komponentendiagramm, Klassendiagramm, Aktivitätsdiagramm, 

**Implementierung**

* Quelltext
* Systemtest

**Abnahme / Einführung**

* Übergabe der App
* Übergabe der Dokumentation


# Architektur

LIV soll auf Basis einer Microservices-Architektur entwickelt werden.
Diese ist gut skalierbar, gut erweiterbar, lässt sich in unabhängig voneinander arbeitenden Teams umsetzen, ist agil umsetzbar, hat eine gute Testbarkeit und geringere Anforderungen an das Endgerät (Smartphone) und hat einen gut handhabbaren Entwicklungsaufwand, weil die Funktionalitäten isoliert entwickelt werden können.
LIV soll zunächst mit Grundfunktionen ausgestattet werden, die bei Erfolg des Produkts um weitere Funktionen ergänzt werden sollen. Deshalb ist eine flexible und modular erweiterbare Grundstruktur unabdingbar. 

![LIV Architektur](http://equal-it.de/pictures/LIV_Architecture_Ver1.png)


# Technologien

- Eclipse
- CodenameOne
- GitHub
- Visual Paradigm
- Gliffy
- PC (Windows)
- PC (Mac)
- Smartphone (iOS und Windows mobile)