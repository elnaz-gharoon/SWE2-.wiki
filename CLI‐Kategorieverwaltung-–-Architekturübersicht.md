![image](https://github.com/user-attachments/assets/a7ab53a5-f64b-4162-9832-da1aa135c610)

Dieses UML-Diagramm zeigt die Hauptkomponenten der CLI-basierten Kategorieverwaltungsanwendung sowie deren Zusammenspiel:

* User (Akteur): Der Benutzer startet die Anwendung und interagiert über die Konsole.

* MainApplication: Einstiegspunkt des Programms – startet den CLI-Prozess.

* CLIRunner: Verwaltet den Ablauf der Kommandozeileninteraktion.

* CommandParser: Interpretiert Benutzereingaben und leitet Kommandos weiter.

* DI (Dependency Injection): Vermittelt benötigte Services oder Controller (z. B. CategoryController).

* CategoryController: Steuerungsschicht, die Benutzereingaben verarbeitet und Geschäftslogik ausführt.

* Category (Domänenentität): Repräsentiert eine Kategorie in der Datenbank.


,,,,,,,,,,,,,,,,,,,,,,,,
Die Beziehungen im Diagramm beschreiben, wie die Komponenten zusammenarbeiten, z. B.:

*  Die Anwendung wird vom Benutzer gestartet.

*  CLIRunner wird initialisiert.

* Kommandos werden geparst und an den Controller weitergegeben.

* Der Controller verwaltet Kategorien mithilfe der Category-Entität.

