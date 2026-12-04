# Finanzcockpit

Ein persönliches Finanzcockpit nach dem **4-Konten-Modell** – als Web-App, die sich auf Handy und Computer installieren lässt.

1. **Hauptkonto** – Durchlauferkonto für Gehalt und Fixkosten
2. **Taschengeldkonto** – Alltag & Lifestyle, mit klarem Monats- und Wochenbudget
3. **Tagesgeldkonto** – Notgroschen und kurzfristige Sparziele
4. **Sparkonto / Depot** – langfristiger Vermögensaufbau (z. B. ETF-Sparplan)

## Was das Cockpit kann

- Schlanke Eingabe in 5 Schritten: Über dich, Einnahmen, Ausgaben, Schulden & Vermögen, Check
- Jede Ausgabe nur mit **Betrag, Kategorie, Intervall** (monatlich, quartalsweise, jährlich) und **für wen** (ich, Partner:in, gemeinsam)
- Typische und gern vergessene Ausgaben als Vorschläge zum Antippen, z. B. Rundfunkbeitrag, Kfz-Steuer, Reifen, TÜV oder Zahnarzt
- Richtwerte für Lebensmittel & Co. passend zur Haushaltsgröße, Spritrechner bei „Tanken“
- Versicherungs-Check: Lücken (Haftpflicht, BU, Risikoleben), Doppelungen im Paar-Haushalt, oft verzichtbare Policen
- Unregelmäßige Ausgaben (Urlaub, Werkstatt, Geschenke …) werden als monatliche Rücklage eingeplant
- Abschluss-Check: Gehen die Zahlen auf? Wo versickert Geld?
- Auswertung in Tabs (am Handy als Leiste unten): Übersicht, Konten, Aufgaben, Ausgaben, Zukunft
- Finanz-Score, Ist vs. Empfehlung (50/30/20), Taschengeld-Check, Notgroschen-Ziel, Auto-Vollkosten, Ausgaben nach Person
- Konkrete Daueraufträge für die vier Konten inkl. Rücklagen-Unterkonto
- Schulden-Fahrplan, Roadmap in Phasen, Aufgabenliste zum Abhaken und ETF-Rechner
- Daten aus älteren Versionen werden automatisch übernommen

## Datenschutz

Alle Eingaben werden **nur lokal auf dem eigenen Gerät** gespeichert (im Browser-Speicher). Es gibt keinen Server, kein Konto, keine Übertragung. Jede Person, die die App öffnet, sieht nur ihre eigenen Daten. Über „⋯ → Daten exportieren“ lässt sich ein Backup erstellen und auf einem anderen Gerät importieren.

## Installieren

**iPhone / iPad (Safari):** Link öffnen → Teilen-Symbol → „Zum Home-Bildschirm“
**Android (Chrome):** Link öffnen → Menü ⋮ → „App installieren“
**Computer (Chrome / Edge):** Link öffnen → Install-Symbol in der Adressleiste

## Veröffentlichen (GitHub Pages)

Der Ordner ist eine statische Seite ohne Build-Schritt. Repository auf GitHub anlegen, Dateien hochladen und unter *Settings → Pages* den Branch `main` (Ordner `/`) auswählen. Nach ein bis zwei Minuten ist die App unter `https://<benutzername>.github.io/<repository>/` erreichbar.

Nach Änderungen an der App in `sw.js` die Versionsnummer (`CACHE`) erhöhen, damit installierte Apps das Update laden.

## Hinweis

Das Cockpit arbeitet mit allgemeinen Faustregeln und ersetzt keine individuelle Finanz-, Steuer-, Rechts- oder Anlageberatung.
