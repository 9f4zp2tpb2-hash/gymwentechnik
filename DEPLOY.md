# Einrichtung der GymWenTechnik-Website

## 1. Dateien hochladen (alle ins Hauptverzeichnis, außer apps-script/ und DEPLOY.md)
Seiten: buehnenplaner (neu, eigenständig/offline), index, ueber, veranstaltungen, veranstaltung (neu), galerie, kontakt, news, suche, gwtchat, impressum, datenschutz, intern, gwtorgatool
Gemeinsam: gwt-shared.css, gwt-shared.js, gwt-global.js, gwt-config.js (neu), firebase-messaging-sw.js (neu), manifest.webmanifest (neu), icon-192.png, icon-512.png (neu)
Außerdem: robots.txt, sitemap.xml
`gwt-theme.js` bleibt unverändert, so wie du ihn schon hast.
`firebase-messaging-sw.js` MUSS direkt im Hauptverzeichnis liegen.

## 2. Firestore-Regeln
`firestore.rules` in der Firebase Console (Firestore → Regeln) einfügen und veröffentlichen.
Neu: Collection `push_tokens` (Geräte für Push) sowie `planner_projects` und `planner_library` (Bühnenplaner).
Ohne diese Regeln zeigt der Bühnenplaner „Verbindung fehlgeschlagen oder keine Berechtigung“.

## 3. Push-Mitteilungen (optional, kostenlos, ohne Blaze-Tarif)
Ohne diesen Schritt läuft die gesamte Website normal. Nur die Push-Karte im Tool zeigt dann „noch nicht eingerichtet“.

### 3a. Web-Push-Schlüssel
Firebase Console → Projekteinstellungen → Cloud Messaging → **Web-Push-Zertifikate** → „Schlüsselpaar generieren“.
Den Schlüssel in `gwt-config.js` bei `vapidKey` eintragen und die Datei hochladen.

### 3b. Dienstkonto-Schlüssel
1. Firebase Console → Projekteinstellungen → **Dienstkonten** → „Neuen privaten Schlüssel generieren“ (lädt eine .json-Datei herunter).
2. Prüfen, dass die „Firebase Cloud Messaging API“ aktiv ist (Google Cloud Console → APIs & Dienste → Aktivierte APIs).
3. Die Datei ist wie ein Passwort: nur in Schritt 3c einfügen, danach löschen.
   (Ist das Erzeugen gesperrt, hat eine Organisationsrichtlinie es verboten. Dann muss ein Admin des Google-Cloud-Projekts es erlauben.)

### 3c. Google Apps Script (kostenlos, ohne Kreditkarte)
Voraussetzung: ein normales Google-Konto (am besten dasselbe, dem das Firebase-Projekt gehört). Bei Schul-Konten (Google Workspace) kann ein Admin Apps Script sperren, dann nimm ein anderes Konto.
1. Auf script.google.com → **Neues Projekt** → oben links Name z. B. „GWT Push“.
2. Den gesamten Inhalt von `apps-script/Code.gs` einfügen (vorhandenen Beispielcode ersetzen) → Speichern.
3. Links **Projekteinstellungen** (Zahnrad) → ganz unten **Skripteigenschaften** → „Skripteigenschaft hinzufügen“ → Name `SERVICE_ACCOUNT`, Wert = kompletter Inhalt der .json-Datei aus 3b → Speichern.
4. Zurück zum Editor, oben die Funktion **setup** wählen → **Ausführen**. Google fragt nach Berechtigungen: „Berechtigungen prüfen“ → Konto wählen → bei „Google hat diese App nicht überprüft“ auf **Erweitert** → „… öffnen (unsicher)“ → Zulassen. Das ist dein eigenes Skript.
5. Optional einmal **checkAndPush** ausführen (merkt sich den Stand; es wird nichts gesendet). Unter „Ausführungen“ siehst du die Läufe und Fehler.
`setup` legt den Zeitplan an: `checkAndPush` läuft ab jetzt alle 15 Minuten.

### 3d. Einschalten
Jedes Mitglied aktiviert Push im Tool unter **Mein Konto → Push-Mitteilungen** (pro Gerät).
iPhone/iPad: erst über Safari „Teilen → Zum Home-Bildschirm“ installieren (iOS 16.4 oder neuer), sonst gibt es kein Push.

### So funktioniert es
- Das Skript prüft alle 15 Minuten Firestore. Neue Veranstaltungen/Proben/News und geänderte Namen oder Daten lösen eine Mitteilung aus.
  Der erste Lauf merkt sich nur den Stand und sendet nichts.
- Mitteilungen kommen deshalb bis zu etwa 15 Minuten nach der Änderung. Neu eingeschaltete Geräte werden beim nächsten Lauf angemeldet.
- Mehr als 5 Änderungen auf einmal werden zu einer Mitteilung zusammengefasst.
- Proben sind nicht öffentlich; Push dazu geht nur an Mitglieder.

### Grenzen der kostenlosen Tarife
- Google Apps Script: kostenlose Konten haben Tageslimits (u. a. 90 Minuten Trigger-Laufzeit und 20.000 externe Abrufe pro Tag). Das Skript braucht pro Lauf wenige Sekunden, also deutlich darunter.
- Der Zeitplan hängt am Google-Konto, das das Skript angelegt hat. Wird das Konto gesperrt oder gelöscht, stoppt Push (die Website läuft weiter).
- Firestore Spark: 50.000 Lesezugriffe pro Tag. Jeder Lauf liest alle Veranstaltungen und News
  (z. B. 150 Dokumente × 96 Läufe ≈ 14.000 pro Tag). Bei sehr vielen Einträgen das Intervall auf `*/30` stellen.
- Firebase Cloud Messaging ist kostenlos.

## 3e. Bühnenplaner
- Pläne und die gemeinsame Bibliothek (Objektvorlagen, Kabeltypen) liegen in Firestore und gelten für alle. Es gibt keine Beispieldaten, die Bibliothek ist anfangs leer.
- Bearbeiten dürfen nur Admins und verwaltende Mitglieder (durch die Firestore-Regeln erzwungen). Alle anderen freigeschalteten Mitglieder sehen die Pläne nur an (Zoomen, Verschieben, Übersicht, Exporte).
- Der Planer nutzt die Anmeldung des Tools. Wer nicht angemeldet ist, sieht einen Hinweis mit Link zum Tool.
- Gleichzeitiges Bearbeiten desselben Plans: der zuletzt gespeicherte Stand gewinnt. Ansichten anderer Mitglieder aktualisieren sich live.
- Der Planer braucht jetzt eine Internetverbindung (nicht mehr offline nutzbar).

## 3f. Inventar (gymwentechnik.de/inventar/)
- Datei `inventar/inventar.html` in den Ordner `inventar/` auf dem Webspace legen und dort später in `index.html` umbenennen (die Seite enthält keine relativen Pfade, das Umbenennen ändert nichts).
- Anmeldung mit den normalen Intern-Konten. Rechte: Admin darf alles bearbeiten, verwaltende Mitglieder dürfen nur den Status setzen (Im Technikraum, Verbaut, Defekt, Anderweitig nicht verfügbar), alle anderen freigeschalteten Mitglieder sehen nur an.
- Ohne die neuen Firestore-Regeln (`inventory_categories`, `inventory_items`) zeigt die Seite „Keine Berechtigung“. Regeln also vorher veröffentlichen.
- Nummern: Kategorien 01–99, Gegenstände 0001–9999, Inventarnummer `KK-GGGG`. Die Nummer ist die Dokument-ID und damit eindeutig. Vergeben wird immer die kleinste freie Nummer. Nur nach dem Löschen wird eine Nummer wieder frei.
- Scanner: Kamerazugriff geht nur über HTTPS und nach Erlaubnis im Browser. Barcode-Typ ist Code 128.

## 4. Testen
- Alle Seiten aufrufen (Menü, Dark/Light-Umschalter, Links).
- Kontaktformular absenden → Vorgangsnummer (V + 6 Ziffern) → im gwtChat anmelden.
- Im Tool einloggen, Registrierung testen (Konto bleibt „pending“, bis ein Admin es freischaltet).
- Bühnenplaner: als Admin Vorlage + Kabeltyp anlegen, Objekt platzieren; als normales Mitglied dasselbe prüfen (nur Ansicht).
- Inventar: als Admin Kategorie und Gegenstände anlegen, Barcode laden; als verwaltendes Mitglied Status ändern; als normales Mitglied nur ansehen.
- Website-Editor: Seite wählen, Text anklicken, ändern, speichern.
- Im Tool eine Veranstaltung anlegen → Karte erscheint auf Startseite und unter Veranstaltungen; `veranstaltung.html?id=…` öffnen.

## Hinweise
- Die Detailseiten der Veranstaltungen stehen nicht in der `sitemap.xml`, weil sie dynamisch sind. Google findet sie über die Links der Veranstaltungsseite.
- Aus dem alten `intern.html` fehlen im neuen Tool noch der wöchentliche Freischalt-Code und die automatische Abmeldung bei Inaktivität.
- `contact_messages` ist laut Firestore-Regeln für alle les- und änderbar (bekannte Einschränkung).
