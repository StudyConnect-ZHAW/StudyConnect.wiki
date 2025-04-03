Diese Seite dokumentiert die Epics und User Stories von StudyConnect, die als Grundlage für die Anforderungsanalyse und Umsetzung dienen.
Sie beschreiben die funktionalen Anforderungen aus Sicht der Benutzer und helfen dem Team, die Entwicklung zielgerichtet und nutzerzentriert zu planen.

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

**Als** Student möchte ich einen Beitrag (Post) im Forum erstellen können,  
**damit** ich Fragen stellen oder nach Mitstudierenden suchen kann.

**Akzeptanzkriterien:**
- Beitrag mit Titel, Beschreibung, zugehöriges Modul und optionalen Tags erstellen.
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

**Ziel:** Übersichtliche Planung und Organisation von Terminen für Einzelpersonen und Gruppen.

MVP: ✅

## User Story 3.1 

**Als** Gruppenmitglied möchte ich den Gruppenkalender einsehen,  
**damit** ich über bevorstehende Treffen informiert bin.

**Akzeptanzkriterien:**
- Gemeinsame Gruppentermine werden im Gruppenkalender angezeigt.
- Nur Gruppenmitglieder haben Zugriff auf den Gruppenkalender.
- Termine enthalten Details wie Titel, Ort, Zeit, Beschreibung.

MVP: ✅

## User Story 3.2

**Als** Student möchte ich eigene Termine in meinem persönlichen Kalender verwalten,  
**damit** ich private Termine unabhängig von Gruppen sehen kann.

**Akzeptanzkriterien:**
- Nutzer können eigene Termine erstellen, bearbeiten und löschen.
- Termine erscheinen nur im persönlichen Kalender des Nutzers.

MVP: ✅

## User Story 3.3

**Als** Gruppenmitglied möchte ich Erinnerungen für anstehende Termine erhalten,  
**damit** ich rechtzeitig zu Gruppenmeetings erscheine.

**Akzeptanzkriterien:**
- Erinnerungen erscheinen als Benachrichtigung auf der Plattform selbst.
- Erinnerungszeiten sind individuell konfigurierbar (z.B. 15 Minuten vorher).

MVP: ✅

## User Story 3.4

**Als** Student möchte ich neue Ereignisse verfassen können,  
**damit** ich sie in meinem Kalender sehe und daran erinnert werde.

**Akzeptanzkriterien:**
- Neues Ereignis im persönlichen oder Gruppenkalender erstellen.
- Titel, Ort, Zeit, Beschreibung und Teilnehmer hinzufügen möglich.

MVP: ✅

## User Story 3.5

**Als** Benutzer möchte ich die Kalenderansicht (persönlich und Gruppe) zwischen Wochen- und Monatsansicht wechseln,  
**damit** ich den für mich besten Überblick habe.

**Akzeptanzkriterien:**
- Umschalten zwischen Wochen- und Monatsansicht möglich.
- Ansichten zeigen alle relevanten Termine an.

MVP: ✅

# Epic 4: Gruppenmanagement

**Ziel:** Studierende können Lerngruppen finden, erstellen und verwalten.

MVP: ✅

## User Story 4.1

**Als** Student möchte ich eine Lerngruppe erstellen können,  
**damit** ich gezielt mit anderen Studierenden lernen kann.

**Akzeptanzkriterien:**
- Gruppe erstellen mit Name, Beschreibung, Modulzuweisung und max. Teilnehmerzahl.
- Gruppenübersicht zeigt öffentliche Gruppen an.
- Gruppen können als öffentlich oder privat markiert werden (optional).

MVP: ✅

## User Story 4.2

**Als** Student möchte ich bestehenden Lerngruppen beitreten oder sie verlassen können,  
**damit** ich mich flexibel organisieren kann.

**Akzeptanzkriterien:**
- Offene Gruppen ermöglichen direkten Beitritt.
- Geschlossene Gruppen müssen eine Anfrage genehmigen.
- Gruppenmitglieder können die Gruppe jederzeit verlassen.

MVP: ✅

## User Story 4.3

**Als** Gruppenleiter möchte ich Mitglieder verwalten können,  
**damit** ich Kontrolle über die Teilnehmer habe.

**Akzeptanzkriterien:**
- Gruppenleiter können Mitglieder entfernen.
- Gruppenleiter können Anfragen genehmigen oder ablehnen (optional).

MVP: ✅

# Epic 5: Chat- und Nachrichtensystem

**Ziel:** Direkte Kommunikation innerhalb der Plattform.

MVP: ❌

## User Story 5.1

**Als** Gruppenmitglied möchte ich im Gruppenchat Nachrichten senden,  
**damit** ich mich mit meiner Gruppe austauschen kann.

**Akzeptanzkriterien:**
- Echtzeit-Kommunikation im Gruppenchat.
- Nachrichten werden chronologisch dargestellt.

MVP: ❌

## User Story 5.2

**Als** Student möchte ich private Nachrichten an andere Studierende senden,  
**damit** ich direkt kommunizieren kann, ohne die Gruppe zu stören.

**Akzeptanzkriterien:**
- 1:1 Chat verfügbar.
- Nachrichten-Status: gesendet/gelesen.
- Anhänge senden.

MVP: ❌

# Epic 6: Externe Benachrichtigung

**Ziel:** Nutzer werden ausserhalb der Plattform über Aktivitäten und Ereignisse informiert.

MVP: ❌

## User Story 6.1

**Als** Gruppenmitglied möchte ich per E-Mail benachrichtigt werden,  
**wenn** ein neuer Termin erstellt oder geändert wurde,  
**damit** ich immer informiert bin.

**Akzeptanzkriterien:**

- E-Mail-Benachrichtigungen sind konfigurierbar.
- Inhalt enthält relevante Infos (z.B. Datum, Uhrzeit, Betreff).

MVP: ❌

## User Story 6.2

**Als** Student möchte ich Push-Benachrichtigungen auf mein Smartphone erhalten,  
**damit** ich auch unterwegs keine wichtigen Infos verpasse.

**Akzeptanzkriterien:**
- Nur bei mobiler App verfügbar.
- Aktivierung/Deaktivierung der Push-Benachrichtigungen durch den User.

MVP: ❌

# Epic 7: Raumreservierungssystem

**Ziel:** Vereinfachte und direkte Buchung von Lernräumen an der ZHAW

MVP: ❌

## User Story 7.1

**Als** Student möchte ich sehen, welche Räume verfügbar oder besetzt sind,  
**damit** ich meinen Lernort flexibel wählen kann.

**Akzeptanzkriterien:**
- Verfügbare Räume werden in einer Liste oder Karte angezeigt.
- Statusanzeige: verfügbar / belegt.
- Filter nach Standort, Kapazität und Ausstattung.

MVP: ❌

## User Story 7.2

**Als** Gruppenleiter möchte ich einen Raum an der ZHAW reservieren,  
**damit** wir einen fixen Ort für unser Treffen haben.

**Akzeptanzkriterien:**
- Reservierungsprozess mit Datum, Uhrzeit, Raumwahl.
- Bestätigung und Integration in Gruppenkalender.
- Stornierung der Reservierung möglich.

MVP: ❌

# Epic 8: Konfigurierbarkeit der Plattform

**Ziel:** Kleine Organisationen oder Schulen können die Plattform für sich einrichten und konfigurieren.

MVP: ❌

## User Story 8.1

**Als** Administrator einer anderen Hochschule möchte ich die Plattform konfigurieren können,  
**damit** sie auf meine Organisation angepasst ist.

**Akzeptanzkriterien:**
- Möglichkeit, eigene Authentifizierungsdienste zu integrieren.
- Konfiguration von Farben, Logos und Branding über Admin-Panel.
- Benutzer- und Rollenkonfiguration über eine intuitive Oberfläche.

MVP: ❌

## User Story 8.2

**Als** Admin möchte ich Benutzer und Rollen verwalten können,  
**damit** ich Zugriff und Berechtigungen zentral steuern kann.

**Akzeptanzkriterien:**
- Benutzerverwaltung: Erstellen, Bearbeiten, Deaktivieren von Accounts.
- Rollen und Rechte zuweisbar (Admin, Moderator, Nutzer).

MVP: ❌