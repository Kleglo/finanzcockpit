# Finanzcockpit

Ein persönliches Finanzcockpit nach dem **4-Konten-Modell** – als Web-App, die sich auf Handy und Computer installieren lässt.

1. **Hauptkonto** – Durchlauferkonto für Gehalt und Fixkosten
2. **Taschengeldkonto** – Alltag & Lifestyle, mit klarem Monats- und Wochenbudget
3. **Tagesgeldkonto** – Notgroschen und kurzfristige Sparziele
4. **Sparkonto / Depot** – langfristiger Vermögensaufbau (z. B. ETF-Sparplan)

## Was das Cockpit kann

- Geführte Eingabe in 9 Schritten: Profil, Einnahmen, Fixkosten, Mobilität, Alltag, Jährliches, Vermögen & Schulden, Sparziele, Check
- Fixkosten nach Bereichen; bei jedem Posten „für wen“ (ich, Partner:in, gemeinsam, Kinder)
- Versicherungen nach Art mit Check: Lücken (Haftpflicht, BU, Risikoleben), Doppelungen im Paar-Haushalt, oft verzichtbare Policen
- Auto-Rechner: Sprit aus Verbrauch, Strecke und Literpreis plus alle gern vergessenen Kosten (Inspektion, Reifen, Reparaturen, TÜV, Rücklage fürs nächste Auto)
- Richtwerte für Lebensmittel & Co. passend zur Haushaltsgröße
- Jährliche Ausgaben (Urlaub, Geschenke, Zahnarzt …) werden als Rücklagen eingeplant
- Abschluss-Check: Gehen die Zahlen auf? Wo versickert Geld?
- Passt sich an die Lebenssituation an: alleinstehend, Paar, verheiratet, Kinder, Unterhalt
- Auswertung: Finanz-Score, Ist vs. Empfehlung (50/30/20), Taschengeld-Check, Notgroschen-Ziel, Auto-Vollkosten, Fixkosten nach Person
- Konkrete Daueraufträge für die vier Konten inkl. Rücklagen-Unterkonto
- Schulden-Fahrplan: wann ist welcher Kredit weg und wie viel Geld wird dann frei
- Roadmap in Phasen und eine Aufgabenliste zum Abhaken
- ETF-Rechner für den langfristigen Vermögensaufbau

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
