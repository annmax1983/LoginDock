# LoginDock - Login-Seiten mit einem Klick

[English](../README.md) | [中文](README_zh.md) | [Español](README_es.md) | Deutsch | [日本語](README_ja.md) | [Français](README_fr.md)

Ein Lesezeichen-Manager für Login-Seiten. Speichern Sie jede Anmeldeseite mit einem Klick und lassen Sie beim Öffnen **den browser-eigenen Passwortmanager** die Zugangsdaten ausfüllen. LoginDock sieht, speichert oder überträgt Ihre Passwörter niemals.

## Highlights

- **Speichern mit einem Klick** —— aktuelle Login-Seite (Titel, Symbol, URL) in die Eintragsliste übernehmen – per Popup, Rechtsklick-Menü oder Alt+Shift+D.
- **Öffnen & ausfüllen** —— beim Öffnen eines Eintrags wird das Benutzername-Feld fokussiert, sodass das Passwort-Dropdown des Browsers erscheint; Seiten mit nur einem Konto füllen meist schon beim Laden automatisch aus.
- **Schnellöffnen über die Adressleiste** —— `ld` + Leertaste in der Adressleiste, dann ein Seitenname.
- **Geöffneten Tab wiederverwenden** —— optional: Beim Öffnen eines Eintrags wird sein vorhandener Tab neu geladen statt ein neuer geöffnet.
- **Export / Import** —— Einträge als JSON sichern und in jedem Browser wiederherstellen (kostenlos).
- **Pro: Konto automatisch wählen** —— simulierte Maus & Tastatur wählen Ihr Konto aus dem nativen Dropdown (Chrome/Edge, Debugger-Berechtigung wird bei der Installation deklariert). Mit Rücklese-Kalibrierung: der gewählte Benutzername wird geprüft; hat sich die Dropdown-Reihenfolge verschoben, wird die nächste Position versucht.
- **Pro: Mensch-Verifizierungs-Klick** —— ein bestmöglicher Klick auf „Ich bin kein Roboter“-Checkboxen. Bild-CAPTCHAs werden nie gelöst.
- **Pro: Geräteübergreifende Synchronisierung** —— Einträge bleiben über den Sync-Speicher Ihres Browserkontos zwischen Geräten gleich. Nur Einträge – nie Passwörter.
- **Anmelden klicken immer Sie** —— LoginDock sendet das Login-Formular niemals für Sie ab.
- **Konto-Gedächtnis** —— merkt sich pro Eintrag den zuletzt ausgefüllten Benutzernamen.

## Kostenlos vs Pro

| | Kostenlos | Pro |
|---|---|---|
| Gespeicherte Einträge | 5 | Unbegrenzt |
| Öffnen + browser-eigenes Ausfüllen | ✅ | ✅ |
| Adressleiste / Rechtsklick / Tab wiederverwenden | ✅ | ✅ |
| JSON-Export & -Import | ✅ | ✅ |
| Konto automatisch wählen (mit Rücklese-Kalibrierung) | — | ✅ |
| Klick auf Verifizierungs-Checkbox | — | ✅ |
| Geräteübergreifende Eintrags-Sync | — | ✅ |

Ein Lizenzschlüssel aktiviert zwei Browser. Das Entfernen der Lizenz gibt den Platz frei. Die Prüfung erfolgt gedrosselt (ca. alle 2 Stunden) und funktioniert offline mit gecachter Lizenz; eine fehlgeschlagene Prüfung sperrt nie Funktionen.

## So funktioniert es

1. Login-Seite öffnen und im Popup **Aktuelle Login-Seite speichern** klicken.
2. Später den Eintrag klicken. LoginDock öffnet die Seite und fokussiert das Login-Feld.
3. Der Passwortmanager des Browsers bietet Ihre gespeicherten Konten an (oder füllt automatisch aus).
4. Mit aktivierter Pro-Autoauswahl wählt LoginDock das Konto an der von Ihnen festgelegten Position (Eintrag bearbeiten → Kontoposition), liest den ausgefüllten Benutzernamen zurück und versucht die nächste Position, falls er nicht zum gemerkten Konto passt.
5. Ausgefüllte Felder prüfen und **Anmelden** selbst klicken.

## Datenschutz

- Passwörter bleiben im Passwortmanager des Browsers. LoginDock liest nur den **Benutzernamen** (für das Konto-Gedächtnis) und ob das Ausfüllen erfolgreich war zurück.
- Einträge und Einstellungen liegen in `chrome.storage.local`. Keine Analyse, keine Telemetrie.
- Die optionale Pro-Sync lädt **nur Einträge** (Titel, URL, Symbol, gemerkter Benutzername) über den Sync-Speicher Ihres Browserkontos hoch – derselbe Kanal, über den Chrome/Edge Lesezeichen synchronisieren. Passwörter gelangen nie in den Speicher und werden daher nie synchronisiert. Beim Ausschalten der Sync wird die Cloud-Kopie gelöscht.
- Netzwerkanfragen nur bei Lizenz-Aktivierung/-Prüfung an `api.annmax1983.com`.

## Berechtigungen

| Berechtigung | Zweck |
|---|---|
| `storage` | Einträge, Einstellungen und Lizenzstatus lokal speichern; Pro-Sync nutzt den Sync-Speicher des Browsers |
| `contextMenus` | Rechtsklick-Aktion „Diese Login-Seite in LoginDock speichern“ |
| `scripting` + `activeTab` | Hilfsskript in die Seite injizieren, die du gerade speicherst, und in die aus einem Eintrag geöffnete |
| Seitenzugriff pro Site (optional) | Wird beim ersten Öffnen eines Eintrags auf dieser Site einzeln angefragt — kein Zugriff auf alle Websites |
| `debugger` | Pro-Autoauswahl/Verifizierungs-Klick brauchen echte Eingabeereignisse, die nur die Debugger-Schnittstelle des Browsers liefert. Bei der Installation deklariert; nur während einer Auswahl an einen Tab gebunden und danach sofort gelöst, in der Zeit erscheint kurz ein „Debugging“-Banner. Nur Chrome/Edge. |

## Unterstützte Browser

Chrome und Edge (Manifest V3, Chrome 116+). Firefox-Unterstützung ist geplant; die debugger-gestützten Funktionen sind bewusst Chromium-only.

## Entwicklung

```bash
npm install        # nur Dev-Abhängigkeit: terser
npm test           # node --test (Logik + Message-Layer-Mocks)
npm run build      # Minify + Zip → publish/logindock-v{version}.zip
```

Repository-Wurzel als entpackte Erweiterung laden (`chrome://extensions` → Entwicklermodus), um sie auszuprobieren.

## Links

- Website: https://annmax1983.com
- Lizenz & Preise: https://annmax1983.com/checkout?plugin=logindock