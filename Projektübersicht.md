 Willkommen im GitHub-Wiki für das Passwort-Management-System, ein Projekt, das im Rahmen der Vorlesung Software Engineering 2 entwickelt wurde. Dieses Java-basierte Programm bietet eine sichere und benutzerfreundliche Lösung für das Speichern, Verwalten und Abrufen von Passwörtern. Unser Ziel ist es, Anwendern zu ermöglichen, komplexe Passwörter sicher und effizient zu verwalten, ohne sie manuell notieren oder sich merken zu müssen.


## Ziel des Projekts

 Die Hauptziele dieses Projekts sind:
 * Sichere Speicherung: Passwörter werden verschlüsselt gespeichert, um unbefugten Zugriff zu verhindern.
 * Einfache Verwaltung: Benutzer können Passwörter hinzufügen, löschen, aktualisieren und organisieren.
 * Benutzerfreundlichkeit: Eine intuitive Benutzeroberfläche macht die Verwaltung einfach und zugänglich.
 * Sicherheit: Verwendung von Best Practices zur Passwortverschlüsselung und -verwaltung, um die Sicherheit der gespeicherten Daten zu gewährleisten.

## Technologie-Stack

Programmiersprache: Java
Datenbank:  H2-Datenbank im Datei-Modus (./mydb) zur lokalen Speicherung der verschlüsselten Passwörter
Build-Tool: Maven oder Gradle (je nach Projektanforderungen)
GUI: JavaFX für eine benutzerfreundliche, grafische Oberfläche. (Nach Projektanforderungen)

## Installation und Nutzung

Repository klonen: Lade das Repository auf dein lokales System herunter.
Abhängigkeiten installieren: Stelle sicher, dass alle notwendigen Abhängigkeiten mithilfe des Build-Tools installiert sind.
Starten: Führe die Anwendung über die IDE oder die Kommandozeile aus.


## Klassenspezifische Erklärungen:

Die Klasse **AccountService** wird als Service bezeichnet und ist dafür verantwortlich, alle Operationen im Zusammenhang mit Accounts zu verwalten. Dies umfasst das Erstellen, Abrufen, Aktualisieren und Löschen von Accounts.


Die Klasse **PasswordGeneratorService** generiert zufällige Passwörter basierend auf den angegebenen Kriterien (z. B. Länge, Verwendung von Symbolen, Zahlen und Großbuchstaben).

Die Klasse **SecureStringService** dient der sicheren Codierung und Decodierung von Zeichenketten mithilfe von Base64. Sie stellt Methoden bereit, um sensible Informationen (z. B. Passwörter oder Tokens) in einer kodierten Form zu speichern und bei Bedarf wieder lesbar zu machen.

Die Klasse AppConfig ist eine Spring-Konfigurationsklasse, die mit @Configuration annotiert ist. Sie stellt Beans bereit, die von Spring verwaltet werden und ermöglicht so eine manuelle Konfiguration von Abhängigkeiten anstelle von automatischer Dependency Injection.

Die Klasse Account stellt die Account-Entität dar, die in der Datenbank gespeichert wird. Sie enthält grundlegende Informationen eines Benutzerkontos, darunter:

id → Eindeutige Identifikationsnummer (UUID)
name → Name des Kontoinhabers
login → Benutzername für die Anmeldung


