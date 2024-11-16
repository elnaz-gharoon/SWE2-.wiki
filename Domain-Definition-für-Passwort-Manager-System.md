Die Domain-Definition beschreibt die zentralen Konzepte und Objekte, die für das Passwort-Management-System relevant sind. Diese Objekte repräsentieren die Kerndaten und deren Beziehungen zueinander.

## Entities

Entities sind die zentralen, eindeutig identifizierbaren Objekte im System. Sie besitzen eine ID, die ihre Identität im Laufe der Zeit beibehält.

**User**

Beschreibung: Repräsentiert einen Benutzer des Systems, der sich mit einem Master-Passwort authentifiziert.

**Attribute:**

Id (Eindeutige Benutzerkennung)

MasterPassword (Verschlüsseltes Master-Passwort des Benutzers)

**Group**

Beschreibung: Repräsentiert eine Gruppe, in der Accounts organisiert werden.

**Attribute:**

GroupName (Name der Gruppe, z. B. „Arbeit“ oder „Privat“)

UserID (Referenz auf den Benutzer, dem die Gruppe gehört)

Accounts (Liste von Accounts innerhalb der Gruppe)

**Account**

Beschreibung: Repräsentiert einen gespeicherten Account mit zugehörigen Login-Daten.

**Attribute:**

Identifier (Eindeutige Bezeichnung für den Account, z. B. Website-Name)

LoginName (Benutzername oder E-Mail-Adresse des Accounts)

Password (Verschlüsseltes Passwort des Accounts)

**Settings**

Beschreibung: Repräsentiert die individuellen Einstellungen eines Benutzers.

**Attribute:**

UserID (Referenz auf den Benutzer, für den die Einstellungen gelten)

PasswordGeneratorCriteria (Kriterien zur Generierung von Passwörtern, siehe Value Objects)

ClipboardTimeoutSetting (Dauer, wie lange kopierte Daten in der Zwischenablage bleiben)

MainGroupSetting (Gruppe, die beim Einloggen standardmäßig geöffnet wird)

## Value Objects

Value Objects sind Objekte, die durch ihre Attribute definiert sind. Sie haben keine eigene Identität und werden oft zur Kapselung von Konzepten genutzt.

PasswordGeneratorCriteria

Beschreibung: Definiert die Kriterien zur Erstellung von sicheren Passwörtern.

**Attribute:**

IncludeLowerCase (Ob Kleinbuchstaben enthalten sein sollen)

IncludeUppercase (Ob Großbuchstaben enthalten sein sollen)

IncludeNumeric (Ob Zahlen enthalten sein sollen)

IncludeSpecial (Ob Sonderzeichen enthalten sein sollen)

IncludeBrackets (Ob Klammern enthalten sein sollen)

IncludeSpaces (Ob Leerzeichen enthalten sein sollen)

MinimumLength (Minimale Länge des generierten Passworts)

MaximumLength (Maximale Länge des generierten Passworts)

ClipboardTimeoutSetting

Beschreibung: Bestimmt, wie lange kopierte Daten (z. B. LoginName oder Passwort) in der Zwischenablage verbleiben.

**Attribute:**

TimeoutDuration (Zeitspanne in Sekunden)

MainGroupSetting

Beschreibung: Gibt an, welche Gruppe beim Einloggen standardmäßig geöffnet werden soll.

**Attribute:**

MainGroupIdentifier (Eindeutige Kennung der Hauptgruppe)