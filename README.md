# Buchnesia Startgelder

**👉 App öffnen: https://nicolaiheller-rgb.github.io/buchnesia-startgelder/** (in Microsoft Edge oder Google Chrome, dann „App installieren“)

Startgelder für die Turniere der Buchnesia Nürnberg verwalten: Anmeldungen der Tanzmariechen, Tanzpaare und Gruppen eintragen, abrechnen, was die Mitglieder noch zahlen oder zurückbekommen, und die Überweisungen an die Veranstalter vorbereiten, inklusive GiroCode und PDF.

Die App läuft komplett auf deinem Rechner. Nach dem ersten Öffnen braucht sie kein Internet mehr, und deine Daten (Namen, Beträge, IBANs) verlassen nie deinen Computer. Im Repository liegen **keine** persönlichen Daten.

---

## 1. Installieren (einmalig)

1. Öffne den App-Link in **Microsoft Edge** oder **Google Chrome**.
2. Klick oben in der App auf **„App installieren“**, oder rechts in der Adressleiste auf das Symbol **„App installieren“** (Bildschirm mit Pfeil).
3. Buchnesia Startgelder hat jetzt ein eigenes Fenster und ein Symbol im Startmenü bzw. im Dock.

Updates kommen automatisch, wenn du die App mit Internet öffnest.

## 2. Erster Start: Datenordner wählen

1. Lege einen Ordner an, zum Beispiel `Dokumente\Buchnesia Startgelder`. Liegt er in **OneDrive** oder **iCloud Drive**, hast du die Daten automatisch auf mehreren Computern und gesichert.
2. Klick in der App auf **„Datenordner wählen“**, wähle den Ordner und bestätige **„Dateien bearbeiten“**.
3. Die App legt darin die Datei `startgelder.json` an und speichert jede Änderung sofort dort.

Nach einem Neustart fragt der Browser manchmal noch einmal nach dem Zugriff. Dann oben auf **„Zugriff erlauben – tippen“** klicken.

**Daten aus der Claude-Version übernehmen:** Dort auf **„Daten sichern“** klicken, dann hier **„Sicherung laden …“** und die Datei auswählen.

## 3. Bedienung

- **Hälften:** Oben zwischen *Hälfte 1*, *Hälfte 2* wechseln, mit **＋** eine neue Hälfte anlegen. Mitglieder und Gruppen werden übernommen.
- **Anmeldungen:** Ins Feld tippen trägt den Standard ein (Tanzmariechen 1 Start, Tanzpaar ½ Start). Gedrückt halten oder Rechtsklick für ½, 1½ oder 2 Starts. Mit **Geplant / Tatsächlich** zwischen Plan und echter Anmeldung wechseln. Abmeldungen sind rot gestrichelt, Nachmeldungen grün.
- **Mitglieder:** Gezahlten Betrag eintragen, die App zeigt, was offen ist oder zurückgeht. Guthaben aus der vorigen Hälfte wird verrechnet (Schalter oben). **PDF** erstellt eine Abrechnung für die Familie, mit GiroCode für das Vereinskonto.
- **Überweisungen:** Pro Turnier Betrag, IBAN, Verwendungszweck und GiroCode zum Scannen mit der Banking-App.
- **Saison:** Stand jeder Person über alle Hälften.
- **PDF exportieren:** Anmeldungen, Abrechnung, Überweisungen, Saisonübersicht oder eine Seite pro Mitglied.
- **Vereinskonto:** Auf die graue Zeile unter „Startgelder“ tippen und Kontoinhaber und IBAN eintragen.

## 4. Sichern

Oben auf den Speicher-Hinweis (z. B. „Gespeichert in …“) tippen:

- **Sicherung speichern** lädt eine Kopie aller Daten als `.json` herunter.
- **Sicherung laden …** stellt eine Sicherung wieder her.

Ohne Datenordner (z. B. am iPhone oder in Safari) speichert die App nur im Browser. Dann regelmäßig sichern.

---

## Für Entwickler

Reine statische Seite ohne Build-Schritt: `index.html` enthält Oberfläche und Logik, `sw.js` macht die App offline-fähig, `vendor/` enthält jsPDF, jspdf-autotable und qrcode-generator (MIT). Bei Änderungen an Dateien in `sw.js` die `VERSION` erhöhen.

Lokal testen:

```bash
python3 -m http.server 8000
```

Veröffentlicht wird automatisch per GitHub Actions (`.github/workflows/pages.yml`) bei jedem Push auf `main`. Einmalig in den Repository-Einstellungen unter **Settings → Pages → Source** „GitHub Actions“ wählen.

`startgelder.json` und Sicherungen stehen in `.gitignore`: persönliche Daten gehören nie ins Repository.
