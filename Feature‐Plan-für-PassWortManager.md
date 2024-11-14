Im Folgenden sind die geplanten Funktionen für PWManager definiert. Diese Liste kann im Verlauf des Projekts angepasst und erweitert werden.
## Allgemeine Funktionen (für alle Benutzer zugänglich)

Hilfe-Text anzeigen: Benutzer können einen Hilfe-Text abrufen, um die Funktionen und die Nutzung der Anwendung besser zu verstehen.
Passwort-Empfehlungen
Zufällige Passwörter generieren: Benutzer können sichere, zufällige Passwörter direkt in der Anwendung erstellen.
Datenbank-Verwaltung:Benutzer können eine neue Datenbank anlegen, um ihre Passwörter zu speichern.
 Benutzer können einen Speicherort für die Datenbankdatei angeben. Falls kein Speicherort angegeben wird, öffnet PWManager automatisch die zuletzt verwendete Datei.

## Funktionen im Zustand "Nicht eingeloggt"

Solange der Benutzer nicht eingeloggt ist, stehen folgende Funktionen zur Verfügung:
Einloggen: Der Benutzer kann sich mit einem Master-Passwort anmelden, um auf die gespeicherten Daten zuzugreifen.
Datenbankdatei verwalten:
Benutzer können eine neue Datenbank erstellen.
Benutzer können angeben, wo die Datei gespeichert werden soll, oder die zuletzt verwendete Datei öffnen lassen.

## Funktionen im Zustand "Eingeloggt"

Nach dem Einloggen stehen dem Benutzer alle Funktionen aus dem Zustand "Nicht eingeloggt" sowie die folgenden zusätzlichen Funktionen zur Verfügung:
Account-Gruppen verwalten:
Benutzer können Gruppen anlegen, um Accounts zu organisieren (z. B. „Arbeit“ und „Privat“).
Benutzer können zwischen verschiedenen Account-Gruppen wechseln.
Benutzer können Gruppen löschen.
Benutzer können eine Liste aller vorhandenen Gruppen anzeigen lassen.
Accounts verwalten:
Accounts können in spezifischen Gruppen gespeichert werden, wobei jede Account-Einheit aus einem Bezeichner, einem Login-Namen und einem Passwort besteht.
Passwörter können vom Benutzer entweder eingegeben oder zufällig generiert werden.
Alle Accounts innerhalb einer Gruppe können aufgelistet werden.
Accounts können anhand des Bezeichners durchsucht werden.

## Zwischenablage-Funktionen:
Benutzer können den Login-Namen oder das Passwort eines Accounts in die Zwischenablage kopieren.
Benutzer können festlegen, wie lange kopierte Informationen in der Zwischenablage verbleiben sollen.

## Account-Management:
Benutzer können bestehende Accounts aktualisieren (zum Beispiel ein neues Passwort setzen).
Benutzer können Accounts löschen.
Datenbank löschen:
Benutzer können ihre gesamte Datenbank löschen. Dadurch wird der technische Benutzer in PWManager „vergessen“ und existiert nicht mehr im System.
Einstellungen:
Benutzer können individuelle Einstellungen ändern, die nur für ihr Konto gelten.
Der Benutzer kann die Kriterien für den Passwort-Generator anpassen.
Der Benutzer kann festlegen, welche Gruppe beim nächsten Login automatisch geöffnet wird.
Abmelden: Der Benutzer kann sich sicher aus der Anwendung abmelden.
Einstellungen

Die Einstellungen betreffen nur den aktuellen Benutzer und umfassen folgende Optionen:
Kriterien für Passwort-Generator anpassen: Der Benutzer kann festlegen, welche Kriterien (z. B. Länge, Sonderzeichen) bei der Erstellung zufälliger Passwörter verwendet werden sollen.
Standard-Gruppe festlegen: Der Benutzer kann auswählen, welche Gruppe beim Einloggen standardmäßig geöffnet werden soll.
Dauer der Zwischenablage-Inhalte: Der Benutzer kann angeben, wie lange kopierte Informationen (z. B. Login-Name oder Passwort) in der Zwischenablage verbleiben sollen.
