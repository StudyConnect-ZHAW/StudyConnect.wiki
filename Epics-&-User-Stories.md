# Epic 1: Kontoverwaltung

**Ziel:** Sichere Registrierung und Anmeldung für Studierende der ZHAW sowie Verwaltung der Benutzerprofile.

MVP: ✅

## User Story 1.1

**Als** Student möchte ich mich mit meinem ZHAW Microsoft-Konto anmelden,  
**damit** ich mich sicher authentifizieren und auf die Plattform zugreifen kann.

**Akzeptanzkriterien:**
- Anmeldung über ZHAW Microsoft Login (SSO) möglich.
- Nur verifizierte ZHAW-Studenten erhalten Zugang.
- Fehlerhafte Logins führen zu einer verständlichen Fehlermeldung.
- Der Login-Prozess ist verschlüsselt (HTTPS, OAuth 2.0).

MVP: ✅

## User Story 1.2

**Als** neuer Benutzer möchte ich ein Konto auf StudyConnect anlegen und mit meinem Microsoft-Konto verlinken,  
**damit** ich auf die Plattform zugreifen und einen neuen Nutzername wählen kann.

**Akzeptanzkriterien:**
- Registrierung für neue Benutzer mittels Microsoft Login ist möglich.
- Nur ZHAW Studenten können sich registrieren.
- Nutzername und Passwort können bei der Registrierung gesetzt werden.
  - Nutzername muss einzigartig sein.
  - Passwort muss gewisse Sicherheitsrichtlinien erfüllen.

MVP: ✅

## User Story 1.3

**Als** Student möchte ich mein Profil verwalten können,  
**damit** ich meine Modulpräferenzen und Verfügbarkeiten angeben kann.

**Akzeptanzkriterien:**
- Nutzer können ihre persönliche Daten bearbeiten: Name, Profilbild, Modulpräferenzen, Verfügbarkeit.
- Nutzer können bei Gefährdung (compromised password) ihr Passwort ändern.
- Änderungen werden sofort übernommen und in der Datenbank gespeichert.

MVP: ✅

## User Story 1.4

**Als** Benutzer möchte ich auf der Login-Seite die Möglichkeit haben, mein Passwort zurückzusetzen, falls ich es vergessen habe,
**damit** ich wieder Zugriff auf mein Konto habe.

**Akzeptanzkriterien:**
- Auf der Login-Seite befindet sich ein "Passwort vergessen?"-Link unterhalb des Passwortfeldes.
- Nach Klick wird der Benutzer aufgefordert, seine E-Mail-Adresse einzugeben.
- Der Benutzer erhält eine E-Mail mit einem Reset-Link, der zeitlich begrenzt gültig ist.
- Der Benutzer kann über den Link ein neues Passwort setzen, das den Passwortrichtlinien entspricht.
- Nach erfolgreicher Änderung erhält der Benutzer eine Bestätigungsnachricht.
- Bei einer ungültigen E-Mail-Adresse erscheint eine Fehlermeldung.

MVP: ❌

# Epic 2: Forum für Wissensaustausch und Gruppenfindung

**Ziel:** Forum-artige Plattform, in der Beiträge (Posts) erstellt, kommentiert und gefiltert werden können.

MVP: ✅

## User Story 2.1

**Als** Student möchte ich einen Beitrag im Forum erstellen können,  
**damit** ich Fragen stellen oder nach Mitstudierenden suchen kann.

**Akzeptanzkriterien:**
- Beitrag mit Titel, Beschreibung, Modul und optionalen Tags erstellen.
- Beitrag wird im Feed-View für alle Nutzer sichtbar.
- Beiträge können nach Erstellung bearbeitet oder gelöscht werden.

MVP: ✅

## User Story 2.2

**Als** Student möchte ich auf Forum-Beiträge antworten können,  
**damit** ich anderen helfen oder mich an Diskussionen beteiligen kann.

**Akzeptanzkriterien:**
- Antworten werden im Post-Detail-View unterhalb des Beitrags angezeigt.
- Im Feed-View wird die Anzahl der Antworten als Zahl dargestellt.
- Antworten können editiert und gelöscht werden.

MVP: ✅

## User Story 2.3

**Als** Student möchte ich Beiträge nach Modul oder Thema filtern können,  
**damit** ich relevante Diskussionen schneller finde.

**Akzeptanzkriterien:**
- Filter im Feed-View verfügbar:
    - Modul-Filter
    - Tags-Filter
    - Textsuche (Keyword/“contains string”)
    - Zeitraum-Filter (heute, letzte Woche, benutzerdefiniert)
- Nach Auswahl der Filter erscheint ein „Filter anwenden“-Button, um die Ansicht zu aktualisieren.

MVP: ✅

## User Story 2.4

**Als** Student möchte ich Beiträge und Kommentare mit Upvote oder Downvote bewerten können,  
**damit** gute und interessante Beiträge höher im Feed erscheinen oder hilfreiche Kommentare besser sichtbar sind.

**Akzeptanzkriterien:**
- Jeder Beitrag und Kommentar verfügt über Upvote- und Downvote-Buttons.
- Ein Benutzer kann pro Beitrag oder Kommentar genau eine Stimme abgeben (Upvote oder Downvote).
- Eine bereits abgegebene Stimme kann rückgängig gemacht oder geändert werden.
- Die aktuelle Gesamtbewertung (Score = Upvotes - Downvotes) wird sichtbar angezeigt.
- Beiträge oder Kommentare mit höherem Score werden im Feed höher priorisiert (z.B. Sortierung nach Relevanz).
- Die Stimmen sind anonym, d.h. es wird nicht angezeigt, wer welche Stimme gegeben hat

MVP: ❌

# Epic 3: Kalender- und Terminverwaltung

# Epic 4: Gruppenmanagement

# Epic 5: Chat- und Nachrichtensystem

# Epic 6: Externe Benachrichtigung

# Epic 7: Raumreservierungssystem

# Epic 8: Konfigurierbarkeit der Plattform

