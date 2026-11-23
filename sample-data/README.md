# Beispieldaten (fiktiv)

Alle Namen, Projekte, Stundensätze und Buchungen sind ausgedacht. Echte
Projektkonfigurationen gehören **nicht** ins Repository – sie liegen nur lokal im
Ordner `projects` neben der App (siehe Haupt-README).

| Datei | Inhalt |
| ----- | ------ |
| `Beispiel-Export_2026-10-31.xlsx` | ProjectForge-ähnlicher Export, 01.01.–30.10.2026, Blatt „Details“ |
| `beispiel-projekt.json` | Passende Projektkonfiguration „Musterkunde GmbH / Lager-App“ |

Enthalten sind u. a.: Feiertage Hessen (ohne Buchungen), Urlaub/Krank mit 8 h/Tag,
ein halber Krankheitstag, ein Urlaubstag an einem Samstag (wird hervorgehoben),
Wochenend-Buchungen (eine davon mit Mult 0), Reisezeit mit Mult 0,5, Key-User-Schulungen
(eigene Regel mit 7 % USt.), Sales- und interne Buchungen sowie eine Person außerhalb
des Projektteams („Jonas Beispiel“, bucht am 01.10. 3 h aufs Projekt → nicht abgerechnet).
„Lena Beispiel“ ist nur im Januar/Februar im Projekt (Einsatzzeitraum) und bucht danach
auf ein anderes Projekt – bis auf 2 h Übergabe am 02.03. (außerhalb des Einsatzzeitraums,
wird abgerechnet und markiert). „Karl Beispiel“ (Geschäftsführung) hat die Rolle „darf
buchen“: 3 h + 2 h „Management“ (keine Abrechnungsregel → nicht abgerechnet) und 4 h
„Delivery (billable)“ am 16.06. (→ 480 € netto). Arbeitsorte: „Home Office“, „Büro“, „Kunde vor Ort“.
Fehlende Buchungen: Erika am 20.10. ohne Buchung, Max am 22.10. nur 2 von 6 h; Erika am 16.09. mit 4 von 7,5 h
(53 %) liegt knapp über der 50-%-Schwelle. Max Mustermann hat ab September eine abweichende
Arbeitszeit von 6 h/Tag.

Für die Prognose: Budget 360.000 € für Januar–Dezember 2026 (Richtwert 30.000 €/Monat;
laut Prognose um 7.494,52 € überzogen, aufgebraucht am 17.12.) und geplante Abwesenheiten
(Erika Urlaub 23.–27.11., Max ½ Tag am 13.11. und Urlaub 21.–31.12.). Urlaubsanspruch 2026:
Erika 30 Tage + 2 Übertrag (Rest 12), Max 28 Tage (Rest 9); Lena ohne Anspruch.
Plan je Monat (Personalplanung): August 27.000 €, September 32.000 €, Oktober 31.000 € und
November 27.000 € (laut Prognose 23.362,30 € → 13 % unter Plan, Hinweis in Insights).

Zum Ausprobieren in der App: `beispiel-projekt.json` in den Projektordner kopieren
und danach die `.xlsx` in das Fenster ziehen.

Export neu erzeugen (Generator: `src-tauri/examples/generate_sample_export.rs`):

```bash
cd src-tauri && cargo run --example generate_sample_export
```
