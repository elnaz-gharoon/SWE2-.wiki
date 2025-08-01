

#  SOLID Prinzip:
Eine Klasse sollte nur eine Aufgabe haben
Eine Unterklasse muss immer als Ersatz für die Basisklasse funktionieren
Abhängigkeiten sollen auf Abstraktionen basieren, nicht auf konkreten Klassen
Umsetzung der SOLID-Prinzipien im Projekt
Bei der Entwicklung des Projekts habe ich darauf geachtet, die fünf SOLID-Prinzipien aus der objektorientierten Softwareentwicklung einzuhalten. Diese Prinzipien helfen dabei, den Code übersichtlich, gut wartbar, erweiterbar und testbar zu machen. Im Folgenden erkläre ich, wie diese Prinzipien konkret im Projekt, also vor allem bei den Klassen User, Account und Category, angewendet wurden: weitere Klassen wurden auch angewendet aber wird in diesem Beispiel nicht erwähnt:
________________________________________
## Single Responsibility Principle (SRP) – Eine Klasse, eine Aufgabe-> done
Jede der drei Klassen hat genau eine klar definierte Aufgabe:
* User steht für einen Benutzer mit ID und Benutzernamen.
* Account enthält Informationen wie Name, Login, Passwort und gehört zu einer bestimmten Kategorie.
* Category hilft dabei, Accounts besser zu organisieren.
In diesen Klassen sind nur die Daten enthalten, die zu ihrer Aufgabe passen. Alles, was mit Logik, Validierung oder Sicherheit zu tun hat, ist in andere Teile des Systems ausgelagert, zum Beispiel in sogenannte Services. Damit ist das Prinzip erfüllt.
________________________________________
## Open/Closed Principle (OCP) – Erweiterbar ohne Veränderung-> Done
Die Klassen sind so aufgebaut, dass man sie leicht erweitern kann, ohne bestehenden Code zu verändern. Zum Beispiel kann man später einfach ein neues Feld wie E-Mail oder createdAt hinzufügen. Auch neue Klassen wie Tag oder SecurityQuestion lassen sich gut integrieren, ohne dass man die alten Klassen anfassen muss.
Durch die Trennung in Services und Repositories bleibt das System flexibel und änderungsfreundlich.
________________________________________
## Liskov Substitution Principle (LSP) – Austauschbare Objekte-> done
Zwar sind User, Account und Category keine Ober- und Unterklassen zueinander, aber das Prinzip zeigt sich in der restlichen Projektstruktur: Dort arbeite ich mit Interfaces wie IUserService oder IAccountService, die verschiedenen Implementierungen haben können. Zum Beispiel könnte man später eine spezielle Version eines Accounts einführen, etwa EncryptedAccount, die sich genauso verhält wie ein normaler Account – ohne dass der restliche Code angepasst werden muss.
________________________________________
## Interface Segregation Principle (ISP) – Nur was wirklich gebraucht wird-> done
Im Projekt sind die Klassen so aufgebaut, dass sie nur die Methoden kennen oder nutzen, die sie wirklich brauchen. User, Account und Category müssen sich nicht mit Dingen wie Passwort-Validierung oder Login-Logik beschäftigen. Diese Aufgaben sind in anderen Modulen untergebracht.
Außerdem sind die Interfaces, wie IAccountService oder IUserService, bewusst klein und übersichtlich gehalten – jedes Interface hat nur genau die Funktionen, die für den jeweiligen Bereich nötig sind.
________________________________________
##Dependency Inversion Principle (DIP) – Abhängigkeiten richtig steuern-_A>done
Die Datenklassen (Entities) sind unabhängig von technischen Details wie Datenbankzugriff oder Sicherheitslogik. Statt direkt mit konkreten Klassen zu arbeiten, nutzt das System Abstraktionen – also Interfaces. Diese werden dann zum Beispiel in Controllern über Dependency Injection eingebunden.
Ein gutes Beispiel: Der Controller kennt nur IAccountService, aber nicht die konkrete Umsetzung. Dadurch könnte man den Service später austauschen, ohne dass man den Controller ändern muss.

#  DRY 

### „Wiederhole dich nicht“ – du sollst Redundanz vermeiden, d. h. kein doppelter Code.
Ein weiteres wichtiges Prinzip, das ich im Projekt berücksichtigt habe, ist das sogenannte DRY-Prinzip („Don't Repeat Yourself“). Es bedeutet, dass man Wiederholungen im Code vermeiden sollte. Wenn bestimmte Logik mehrfach gebraucht wird, sollte sie einmal sauber implementiert und dann wiederverwendet werden. Das macht den Code übersichtlicher, leichter wartbar und verhindert unnötige Fehler.
So wurde das DRY-Prinzip im Projekt umgesetzt:


## 1. PasswordGeneratorService Klasse
Die Passwort-Generierung ist ein gutes Beispiel: Statt die Logik zur Erzeugung sicherer Passwörter (mit Groß- und Kleinbuchstaben, Zahlen, Sonderzeichen usw.) an mehreren Stellen zu kopieren, gibt es eine zentrale Methode:
_`public String generatePassword(int length, boolean includeSymbols, boolean includeNumbers, boolean includeUppercase)`_
Diese Methode kann überall dort aufgerufen werden, wo ein Passwort gebraucht wird – zum Beispiel beim Erstellen eines neuen Accounts. Für häufige Standardfälle gibt es sogar eine überladene Variante mit weniger Parametern. So bleibt der Code klar und flexibel, ohne doppelte Logik.

## 2. AccountService Klasse
Auch beim Umgang mit Accounts wurde auf Wiederverwendbarkeit geachtet. Der AccountService enthält alle wichtigen Funktionen wie:
* Account erstellen
* Account suchen (nach ID oder Login)
* Account aktualisieren
* Account löschen
Statt diese Vorgänge direkt in verschiedenen Teilen der Anwendung zu wiederholen, gibt es eine zentrale Stelle, die sich darum kümmert. Dadurch bleibt alles übersichtlich und konsistent.

## 3. UserServiceImpl Klasse
Ähnlich wie beim AccountService kümmert sich der UserServiceImpl um alle Benutzer-bezogenen Aufgaben:
* Benutzer registrieren
* Benutzer finden (per ID oder Username)
* Benutzer löschen
Zum Beispiel ist die Registrierung (registerNewUser) so umgesetzt, dass alle Prüfungen (wie: gibt es den Nutzer schon? neue UUID generieren?) an einer einzigen Stelle passieren. Das verhindert Fehler und sorgt dafür, dass alles einheitlich abläuft.

## Fazit
Im gesamten Projekt wurde bewusst darauf geachtet, Code-Wiederholungen zu vermeiden. Wiederkehrende Aufgaben sind in zentrale Services ausgelagert, Methoden werden wo möglich überladen, und durch die Arbeit mit Interfaces lässt sich vieles mehrfach nutzen.
Das spart nicht nur Zeit beim Entwickeln, sondern macht den Code auch stabiler und einfacher zu pflegen.

# JUNIT -Test 
Ich habe Unit Tests für alle Service- und Repository-Klassen geschrieben (PasswordGenerator, SecureString, User, Account, Category). Die Anwendung folgt dem Prinzip der Testbarkeit. Für zentrale Klassen wurden Unit Tests mit JUnit 5, Mockito und AssertJ entwickelt. Beispielhaft für 3 Klassen:
* PasswordGeneratorServiceTest: testet verschiedene Szenarien zur Passwortgenerierung (Länge, Zeichenarten etc.).
* SecureStringServiceTest: überprüft Base64-Kodierung/Dekodierung sowie Fehlerfälle bei ungültigen Eingaben.
* UserServiceImpTest: testet Methoden zum Finden und Löschen von Nutzern unter Verwendung von Mock-Repositories.
Diese Tests decken positive wie negative Pfade ab und zeigen, dass die Klassen unabhängig, modular und gut testbar strukturiert sind.

# Domain Driven Design (DDD)

In meinem Projekt habe ich Domain Driven Design (DDD) angewendet, um die fachlichen Bereiche – also Passwortverwaltung und Benutzerkonten – klar voneinander zu trennen und sauber in der Projektstruktur abzubilden.

## Zentrale Domäne: Passwort-Management und Benutzerverwaltung

Im Mittelpunkt des Projekts steht die sichere Verwaltung von Nutzerkonten. Dazu gehören Funktionen wie das Erstellen und Verwalten von Accounts, das Speichern von Benutzerinformationen sowie die Generierung sicherer Passwörter.

## So wurde die Domäne in Code abgebildet

Die Struktur des Projekts orientiert sich klar an den Prinzipien von DDD. Die wichtigsten Bereiche sind:

* Entities (Paket: com.elnaz.Application.Data.Entities)
Hier befinden sich die zentralen Klassen wie User und Account. Sie bilden die wichtigsten Geschäftsobjekte der Anwendung ab. Jedes Objekt besitzt eine eindeutige ID (UUID) und Felder wie username, login oder role. Diese Klassen beschreiben, was in der Domäne existiert.

* Repositories (Paket: com.elnaz.Application.Data.Repositories)
Für den Datenzugriff gibt es zu jeder Entity ein eigenes Repository-Interface – z. B. UserRepository oder AccountRepository. Diese Repositories kapseln den Zugriff auf die Datenbank (mittels Spring Data JPA) und stellen typische Methoden wie findById(), save() oder deleteById() bereit.

* Services (Paket: com.elnaz.Application.Services.Implementations)
Die eigentliche Geschäftslogik liegt in den Serviceklassen. Hier ein paar Beispiele:

UserServiceImp: Kümmert sich um die Registrierung, das Finden und Löschen von Benutzern.

AccountService: Verwaltet das Erstellen, Ändern und Abrufen von Accounts.

PasswordGeneratorService: Zuständig für das Erzeugen sicherer Passwörter.

DDD-Konzepte konkret umgesetzt

### Entities:
User und Account sind klassische DDD-Entities – also Objekte mit einer festen Identität, die sich im Laufe der Zeit verändern können.

### Aggregate Roots:
Jeder User und Account ist als eigene "Wurzel" eines Aggregats modelliert. Änderungen an diesen Objekten laufen kontrolliert über die jeweilige Serviceklasse.

### Services:
Logik, die sich nicht direkt einem bestimmten Entity zuordnen lässt (wie z. B. das Generieren von Passwörtern), ist als eigenständiger Service umgesetzt – ganz im Sinne von DDD.

### Repositories:
Die Repositories verbinden die fachliche Ebene mit der technischen Infrastruktur (z. B. Datenbank). Dadurch kann der Speichermechanismus bei Bedarf ausgetauscht werden, ohne dass sich die Domänenlogik ändern muss.

### Fazit

Durch die klare Trennung zwischen Entities, Services und Repositories bleibt die Struktur des Projekts übersichtlich und fachlich nachvollziehbar. DDD hat mir geholfen, die eigentlichen Anforderungen der Domäne „Passwort- und Benutzerverwaltung“ sauber im Code abzubilden – und gleichzeitig flexibel und erweiterbar zu bleiben.


# Refactoring – Verbesserungen während der Entwicklung

Während der Entwicklung habe ich an mehreren Stellen Refactorings durchgeführt, um die Codequalität zu verbessern und Prinzipien wie Clean Code und das Single Responsibility Principle besser umzusetzen.

* Beispiel 1: Klarere Aufgabentrennung im UserServiceImp

Anfangs war der UserServiceImp für zu viele Dinge gleichzeitig zuständig – unter anderem für die Registrierung, Validierung, Passwort-Erzeugung und Löschung von Benutzern. Das machte die Klasse zu umfangreich und schwer testbar.

Deshalb habe ich die Logik zur Passworterzeugung in eine eigene Klasse ausgelagert: den PasswordGeneratorService. Dieser kümmert sich nun ausschließlich um das Generieren sicherer Passwörter.

Vorteil: Die Klassen sind jetzt übersichtlicher, besser wartbar und gezielter testbar.

* Beispiel 2: Wiederholungen im Code reduziert

Im AccountService war das Zuweisen einer UUID an neue Accounts an mehreren Stellen doppelt vorhanden. Ich habe diesen Code in eine gemeinsame Methode ausgelagert. Dadurch wurde Redundanz vermieden und die Lesbarkeit verbessert.

* Beispiel 3: Unterstützung durch IDE und Tools

Ich habe beim Refactoring auch gezielt Tools genutzt – vor allem IntelliJ IDEA und das Plugin SonarLint. Damit konnten automatisch Vorschläge zur Verbesserung gemacht werden, zum Beispiel:

* Methoden ausgelagert (Extract Method)

* alte Schleifen durch moderne for-each-Schleifen ersetzt

* unnötig komplizierte Bedingungen vereinfacht

* ungenutzte Variablen erkannt

* mögliche NullPointerExceptions vermieden

Also, Diese kleinen Verbesserungen haben geholfen, den Code Schritt für Schritt sauberer und stabiler zu machen.

# Verwendete Entwurfsmuster

Während der Umsetzung des Projekts habe ich gezielt einige bekannte Entwurfsmuster eingesetzt, um die Architektur übersichtlich zu halten und die Wiederverwendbarkeit zu verbessern.

* Strategy Pattern im PasswordGeneratorService
Für die Passwortgenerierung habe ich das Strategy Pattern angewendet. Die Idee dahinter: Unterschiedliche Anforderungen (z. B. mit oder ohne Sonderzeichen, Zahlen oder Großbuchstaben) lassen sich flexibel über Strategien abbilden. So bleibt die Logik überschaubar und kann bei Bedarf leicht erweitert oder angepasst werden.

* Repository Pattern
Durch die Verwendung von Spring Data JPA werden Repositories automatisch als Schnittstelle zwischen Anwendung und Datenbank genutzt. UserRepository und AccountRepository kapseln den Zugriff auf die Datenbank und bieten eine klare API für CRUD-Operationen. Damit wird die eigentliche Geschäftslogik vom Datenzugriff sauber getrennt.

* Service Layer Pattern
Die zentrale Geschäftslogik des Systems liegt in Services wie UserServiceImp oder AccountService. Diese Schicht sorgt dafür, dass Controller nicht mit zu viel Logik überladen werden und dass Datenzugriff und Businesslogik voneinander getrennt bleiben. Änderungen an der Logik können so erfolgen, ohne die restliche Anwendung zu beeinflussen.

* Dependency Injection (DI)
Die lose Kopplung zwischen den Komponenten wurde mit Hilfe von Spring automatisch über Dependency Injection realisiert. Statt Objekte manuell zu erstellen, werden benötigte Abhängigkeiten (wie Repositories oder Services) automatisch injiziert. Das macht den Code flexibler, testbarer und besser wartbar.




