# LoginDock - Multi-Konto-Login-Verwaltung

[English](../README.md) | [中文](README_zh.md) | [Español](README_es.md) | Deutsch | [日本語](README_ja.md) | [Français](README_fr.md)

Ein Lesezeichen-Manager für Login-Seiten, der weiß, dass eine Seite oft mehr als ein Konto bedeutet. Eine Login-Seite einmal speichern, pro Konto ein Profil behalten und das gewählte mit einem Klick öffnen. Den Benutzernamen tippt LoginDock, **das Passwort liefert der Passwortmanager deines Browsers**. LoginDock sieht, speichert und überträgt keine Passwörter.

## Highlights

- **Ein Login, viele Profile** — ein GitHub-Eintrag hält *Privat*, *Arbeit* und *Kunde* nebeneinander. Bei mehreren Profilen fragt der Klick, welches geöffnet werden soll; ein Klick später steht der Benutzername im Feld.
- **Speichern mit einem Klick** — die aktuelle Login-Seite aus dem Popup, dem Rechtsklick-Menü oder mit `Alt+Shift+D` übernehmen. Wird dieselbe Seite erneut gespeichert, während ein anderes Konto angezeigt wird, entsteht daraus ein neues Profil.
- **Das Popup zeigt nur diese Website** — beim Öffnen erscheinen nur die dort gespeicherten Logins, eine lange Liste verdeckt also nie den gesuchten Eintrag. Die Summenzeile unten (z. B. *6 Logins · 9 Kontoprofile*) öffnet die Seite **Alle Logins**, auf der du suchst, umbenennst und Konten pflegst.
- **Öffnen und ausfüllen** — beim Öffnen eines Profils wird sein Benutzername ins Konto-Feld geschrieben und fokussiert, sodass auch das Dropdown gespeicherter Passwörter erscheint. Passwortfelder werden nie beschrieben, und das Formular wird nie für dich abgeschickt.
- **Adressleisten-Kürzel** — `ld` + Leerzeichen in der Adressleiste, dann ein Seiten- oder Profilname.
- **Geöffnete Tabs wiederverwenden** — optional: ein bereits offener Tab wird neu geladen statt eines neuen.
- **Export / Import** — Export als JSON; Import aus JSON, CSV (`url, username, label`), einer URL-Liste oder einer Lesezeichen-HTML-Datei.
- **Pro: bis zu 2.000 Logins, je 50 Profile** — weit über die 5 × 1 der Free-Version hinaus, dazu ein Massenimport ohne die Free-Grenzen, automatische Auswahl des Kontos in der Passwortliste des Browsers, ein Klick auf „Ich bin kein Roboter“ und geräteübergreifende Sync.
- **Pro: geräteübergreifende Synchronisierung** — Logins und Profile bleiben über den Sync-Speicher deines Browserkontos im Gleichstand. Nur Namen, nie Passwörter, und Löschungen werden übertragen statt zurückzukommen.
- **Anmelden klickst immer du.**

## Free vs Pro

| | Free | Pro |
|---|---|---|
| Gespeicherte Logins | 5 | Bis zu 2.000 |
| Kontoprofile pro Login | 1 | Bis zu 50 |
| Öffnen + natives Passwort-Autofill | ✅ | ✅ |
| Adressleiste, Rechtsklick-Speichern, Tab-Wiederverwendung | ✅ | ✅ |
| JSON-Export | ✅ | ✅ |
| Automatische Kontoauswahl in der Passwortliste | — | ✅ |
| Ein Klick auf „Ich bin kein Roboter“ | — | ✅ |
| Import | Bis zur Free-Grenze | Massenimport, bis zu denselben Grenzen |
| Geräteübergreifende Sync (Logins + Profile) | — | ✅ |

Free ist ein echtes Werkzeug, keine Testversion: fünf Logins mit je einem Konto bleiben kostenlos, und deine Daten sind immer exportierbar. Ein Lizenzschlüssel aktiviert zwei Browser; Entfernen gibt den Platz wieder frei. Die Prüfung ist auf etwa alle zwei Stunden gedrosselt und funktioniert offline aus dem Cache. Nur eine ausdrückliche Ablehnung des Lizenzservers (401/403) entzieht Pro — ein Netzwerk- oder Serverfehler sperrt dich nie aus deinen eigenen Daten aus.

## So funktioniert es

1. Eine Login-Seite öffnen und **Aktuelle Login-Seite speichern** anklicken (oder Rechtsklick → speichern, oder `Alt+Shift+D`).
2. Einen Eintrag öffnen ist ein Klick: Der Website-Zugriff ist bei der Installation erteilt, es kommt also keine Rückfrage dazwischen. Danach öffnet sich die Seite und das Konto-Feld ist fokussiert.
3. LoginDock trägt den Benutzernamen des gewählten Profils ein; der Passwortmanager des Browsers bietet das passende gespeicherte Passwort an.
4. Felder prüfen und selbst auf **Anmelden** klicken.

## Datenschutz

- Passwörter bleiben im Passwortmanager des Browsers. LoginDock schreibt nur den **Benutzernamen** des gewählten Profils und meldet, ob das Feld gefüllt wurde. Es liest, speichert oder tippt kein Passwort und steuert den Browser nur in den Sekunden der Pro-Auswahl über den Debugger — mit echten Maus- und Tastaturereignissen, nie im Passwortfeld.
- Logins und Einstellungen liegen in `chrome.storage.local`. Keine Analyse, keine Telemetrie.
- Ein „aufgedecktes Passwortfeld“ (ein `type=text`-Feld, dessen Name auf `password` hinweist) gilt als Passwortfeld und nie als Konto-Feld — es kann also nicht versehentlich erfasst werden.
- URLs werden vor dem Speichern normalisiert: `user:pass@`-Zugangsdaten, Session-/Token-Parameter und Anker werden entfernt. SPA-Route-Fragmente wie `#/login` bleiben erhalten, weil dort die Login-Seite liegt.
- Die optionale Pro-Sync lädt **nur Logins und Profile** hoch (Titel, URL, Symbol, Konto-Labels und Benutzernamen) — über den Sync-Speicher deines Browserkontos, also denselben Kanal, den Chrome/Edge für Lesezeichen nutzen. Passwörter gelangen nie in den Speicher und werden folglich nie synchronisiert. Sync ausschalten beendet nur die Synchronisierung und lässt die Cloud-Kopie stehen; **Cloud-Kopie löschen** entfernt sie ausdrücklich.
- Netzwerkanfragen gibt es nur zur Lizenzaktivierung und -prüfung gegen `api.annmax1983.com`.

## Berechtigungen

| Berechtigung | Wofür |
|---|---|
| `storage` | Logins, Profile, Einstellungen und Lizenzstatus lokal; die Pro-Sync nutzt den Sync-Speicher des Browsers |
| `contextMenus` | Der Rechtsklick „Diese Login-Seite speichern“ |
| `scripting` + `activeTab` | Hilfsskript in die Seite injizieren, die du speicherst, und in eine Seite, die du aus einem Eintrag geöffnet hast |
| `debugger` (Pro) | Die Passwortliste des Browsers öffnen, echte Tasten drücken und das Roboter-Kästchen anklicken; nur während der Auswahl verbunden, danach sofort getrennt |
| Seitenzugriff (bei Installation erteilt) | Bei der Installation erteilt, damit ein Klick nie nachfragt — jederzeit in `chrome://extensions` pro Website einschränkbar |

Kein `tabs`-Recht; der Seitenzugriff gilt nur für http(s) — nie für `file://` oder browsereigene Seiten. `debugger` ist deklariert, wird aber nur für die Sekunden der Pro-Auswahl verbunden und sofort wieder getrennt. Es gibt auch kein deklaratives Content-Script: Auf einer Seite läuft nichts, bis du eine ihrer URLs speicherst oder einen Eintrag öffnest, der dorthin zeigt.

## Unterstützte Browser

Chrome und Edge (Manifest V3, Chrome 116+), dazu ein eigener Firefox-Build (140+) bei Firefox Add-ons. Beide Builds nutzen dasselbe Eintragsformat, ein JSON-Export lässt sich also in den anderen importieren. Die beiden Funktionen, die Chromes vertrauenswürdige Eingabe brauchen — Konto automatisch auswählen und der Klick auf das Bestätigungsfeld — gibt es nur in Chrome/Edge; in Firefox wählst du das Konto aus dem Dropdown des Browsers.

## Entwicklung

```bash
npm install        # nur Dev-Abhängigkeit: terser
npm test           # node --test (reine Funktionen + Mocks der Nachrichtenebene)
npm run build      # minifizieren + zippen → publish/logindock-v{version}.zip
npm run icons      # icons/*.png neu erzeugen (und assets/icon-master.png)
```

Repository-Wurzel in `chrome://extensions` mit aktiviertem Entwicklermodus als entpackte Erweiterung laden.

## Speicherformat

Einträge liegen unter `ld_entries` im Schema v2:

```js
{
  id, url, title, favicon,
  accounts: [{ id, username, label, slot, added, lastUsed, updatedAt, deletedAt }],
  defaultAccountId, added, updatedAt, lastUsed, deletedAt
}
```

v1-Datensätze (`username` + `accountIndex` am Eintrag) werden beim ersten Lesen in einen Eintrag mit einem Profil migriert, sodass ein Update nie einen gemerkten Namen verliert. Löschungen sind Tombstones (`deletedAt`) mit 90 Tagen Aufbewahrung, damit sie durch die Sync wandern, statt von einem anderen Gerät wieder hochgeladen zu werden.

## Links

- Website: https://annmax1983.com
- Quellcode: https://gitee.com/annmax1983/LoginDock
- Lizenz & Preise: https://annmax1983.com/checkout?plugin=logindock
