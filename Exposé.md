![equal-IT Logo](https://github.com/equal-it/liv/blob/images/equalIT_Logo.png?raw=true)
  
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
Das Projekt wird in Sprints organisiert, die vom Team nach erfolgter Aufwandsschätzung festgelegt werden.  
Es dient dem Überblick zu laufenden und ausstehenden Arbeiten, sowie fertiggestellten Aufgaben. Die entsprechenden Statusberichte können nach Bedarf in verschiedenen Formen und mit selektierten Daten ausgegeben werden.

**SLACK**  
Messanger zum schnellen Informationsaustausch projektintern, sowie der Kommunikation mit den Dozenten.   
  
**GITHUB**  
Hauptsächlich Code....  
  
**GITHUB WIKI**  
Hier werden die Teilschritte des Projektes fortlaufend dokumentiert.

_Da das primäre Selbstverständnis von equal-IT Transparenz ist, wird den Dozenten Herrn Edlich ein Zugang zum Projektmanagementtool Jira eingerichtet und zugesandt, in dem grundlegende, inhaltliche und organisatorische Prozesse nachvollzogen werden können._  

  



## Projektziel
 
Die zu erstellende App soll via scannen des Barcodes eines Lebensmittels, dem Nutzer in Form einer Ampel darstellen, ob es die via Filterkriterien zuvor definierten, auszuschließenden  Inhaltsstoffe enthält oder unbedenklich ist. 
  
Menschen, die aus verschiedenen Gründen bestimmte Inhaltsstoffe in Lebensmitteln nicht zu sich nehmen können oder möchten, müssen beim Einkauf im Supermarkt oft viel Zeit investieren, um die gewünschte Information aus der Liste der Inhaltsstoffe herauszusuchen. Hierbei helfen soll "LIV" - der Lebensmittelinhaltsstoffverifizierer von equal-it.

Produkte, die mit einem (europäischen) Barcode (EAN) versehen sind, können mit einem mobilen Endgerät gescannt werden. Über eine klare Ampel-Anzeige können Nutzerinnen und Nutzer auf einen Blick erkennen, ob das Produkt einen der zuvor angegebenen Inhaltsstoffe enthält. Lästiges Durchlesen der Inhaltsstoffliste entfällt. Bedingung ist, dass das Produkt in der mit der App verknüpften Datenbank mit den entsprechenden Daten hinterlegt ist. 


### Anwendungsfälle

**_User Stories oder Use Case Diagram oder beides??_**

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
Der Nutzer/ die Nutzerin erhält die Möglichkeit einen Filter für die von ihm/ ihr individuell zu überprüfenden Inhaltsstoffe auszuwählen.  
Folgende Filterkriterien kommen dafür in Frage: 
* **laktosefrei**
* _glutenfrei_  
* _bio_  
* _vegan_  
* _vegetarisch_  
* _diätisch_  
 
(Ziel dieses Projektes ist in erster Linie der Abgleich des Kriteriums **laktosefrei**. Alle weiteren werden bei freien Kapazitäten hinzugefügt)  
  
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

**Webservice/ API/ Barcode**  
Über den/ diverse Webservices werden die Informationen zu blaa  
Webservices liefern Barcode sowie zugehörige Produktdaten (mitunter ausschließlich auf Filterkriterium bezogen)
Die Daten sind nicht im Barcode/der Produktnummer (European Article Number - EAN) enthalten.
Es gibt jedoch Projekte, die Produktzusammensetzungen in Datenbanken sammeln und mit der EAN verknüpfen. Leider gibt es keine OpenSource, aber es gibt ein Projekt (http://opengtindb.org), das nach dem Wiki-Prinzip Daten sammelt und gegen eine Spende Datenbankzugriff gewährt.  
  
**Barcode-Scanner**  
Barcode-Scanner wird über das xy-Plug-In auf xyz-Art implementiert
  
**Gestalten des GUI**  
Wird mit dem Tool xy angestrebt , soll den Gestaltungsgrundsätzen entsprechen sowie  
...... Usabilty...........  
  
**Programmieren der Anwendung**  
xyz
  
**Geplante technische Umsetzung**

|                 |                  |                    |
|-----------------|------------------|--------------------|
| IDE             | Codename One     | Crosscompile IDE   |
| Webservice/ API | www.laktonaut.de | Angaben zu Laktose |
| Barcode-Scanner | xxx              |                    |


## Meilensteinplanung  
  
| Epic               | Story/ Aufgabe                                                                                            | Ergebnis                               |
|--------------------|-----------------------------------------------------------------------------------------------------------|----------------------------------------|
| Analyse/ Recherche | Beschreiben des Projektziels                                                                              | Exposee                                |
|                    | Recherche technische Umsetzungsmöglichkeiten                                                              | IDE Webservice Mock-Up - Tool          |
|                    | Vorentwurf Design                                                                                         |                                        |
|                    | Zusammentragen der Ergebnisse                                                                             | Konzept                                |
|                    |                                                                                                           |                                        |
| Design             | KlickDummy / Wireframe/ MockUp                                                                            | Umzusetzendes GUI                      |
|                    |                                                                                                           |                                        |
| Implementierung    |                                                                                                           | lauffähige App                         |
|                    |                                                                                                           |                                        |
| Test/ Abnahme      | Test der lauffähigen Komponentedurch unterschiedliche (Test-) Nutzer, (auf unterschiedlichen Plattformen) |                                        |
|                    | Einreichen zur Abnahme durch die Dozenten                                                                 | Abnahme/ Anpassungs-/ Änderungswünsche |
|                    | Anpassen eventueller Änderungswünsche                                                                     | Abnahmereifes Produkt                  |
|                    |                                                                                                           |                                        |
| Dokumentation      | Überarbeitung der laufenden Doku/ Erstellen der Doku                                                      | Übergabedokumentation                  |

  
  
  

-------------------

Sollte das Produkt nicht vorhanden sein, hat der Nutzer/die Nutzerin die Möglichkeit, das Produkt in der OpenSource-Datenbank auf Wiki-Prinzip zu ergänzen (_Link_...), verpflichtend ist dies jedoch nicht.

_Bei der erstmaligen Verwendung_ von "LIV" wird der Anwender oder die Anwenderin direkt in die Einstellungen geführt, wo _xx_ Kriterien für die künftige Filterung ausgewählt werden können. Die App ist damit eingerichtet und startklar. Über die Kamera kann der Barcode des Produktes gescannt werden. 

Die Startansicht der App enthält die folgenden Optionen:

* Produkt scannen
* Einstellungen (Inhaltsstoffe einstellen)
* Datenbank ergänzen
* Impressum





# Aufgabenbeschreibung (1 Seite)

# Fahrplan / Teilschritte
 (avo/mma)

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

_Zeitaufwendungen gemeinsam am Freitag, 15.04.2016 definieren_

# Architektur

LIV soll auf Basis einer Microservices-Architektur entwickelt werden.
Diese ist gut skalierbar, gut erweiterbar, lässt sich in unabhängig voneinander arbeitenden Teams umsetzen, ist agil umsetzbar, hat eine gute Testbarkeit und geringere Anforderungen an das Endgerät (Smartphone) und hat einen gut handhabbaren Entwicklungsaufwand, weil die Funktionalitäten isoliert entwickelt werden können.
LIV soll zunächst mit Grundfunktionen ausgestattet werden, die bei Erfolg des Produkts um weitere Funktionen ergänzt werden sollen. Deshalb ist eine flexible und modular erweiterbare Grundstruktur unabdingbar. 

![LIV Architektur](http://equal-it.de/pictures/LIV_Architecture_Ver1.png)


# Technologien

- Eclipse
- CodenameOne
- GitHub
- Jira
- Adobe Connect
- Skype
- Slack
- E-Mail
- Visual Paradigm
- Gliffy
- PC (Windows)
- PC (Mac)
- Smartphone (iOS und Windows mobile)
