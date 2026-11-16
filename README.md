# LoginDock - One-Click Login Pages

English | [中文](languages/README_zh.md) | [Español](languages/README_es.md) | [Deutsch](languages/README_de.md) | [日本語](languages/README_ja.md) | [Français](languages/README_fr.md)

A bookmark manager for login pages. Save any sign-in page with one click, open it later, and the account field comes back with the username you saved; **your browser's own password manager** supplies the password. LoginDock never sees, stores or transmits your passwords.

## Highlights

- **One-click save** — capture the current login page (title, icon, URL) into your entry list, from the popup, the right-click menu or `Alt+Shift+D`.
- **Open & fill** — opening an entry writes the username it remembered into the account field and focuses it, so your browser's saved-password dropdown also appears; single-account sites usually autofill the password on load. Password fields are never written to.
- **Omnibox quick open** — type `ld` + space in the address bar, then a site name.
- **Reuse open tabs** — optional: opening an entry reloads its already-open tab instead of creating a new one.
- **Export / import** — back up entries as JSON and restore them on any browser (free).
- **Pro: auto-select account** — simulated mouse & keyboard pick your account from the native dropdown (Chrome/Edge; the debugger permission is declared at install). Readback calibration verifies the picked username and retries the next position if the dropdown order moved.
- **Pro: human-verification click** — one best-effort click on "I'm not a robot" style checkboxes. Image CAPTCHAs are never solved.
- **Pro: cross-device sync** — entries stay in step across devices through your browser account's sync storage. Entries only — never passwords.
- **You always click Sign in** — LoginDock never submits the login form for you.
- **Account memory** — remembers the username, per entry: read from the page when you save it, learned when you pick an account later, and written back the next time you open the entry.

## Free vs Pro

| | Free | Pro |
|---|---|---|
| Saved entries | 5 | Unlimited |
| Open + browser-native autofill | ✅ | ✅ |
| Omnibox, right-click save, reuse tab | ✅ | ✅ |
| JSON export & import | ✅ | ✅ |
| Auto-select account (with readback calibration) | — | ✅ |
| Human-verification checkbox click | — | ✅ |
| Cross-device entry sync | — | ✅ |

One license key activates on two browsers. Removing the license frees the slot. Validation is throttled (~every 2 hours) and works offline with a cached license; a failed check never locks you out.

## How it works

1. Open a login page and click **Save current login page** in the popup (or right-click → save, or `Alt+Shift+D`).
2. Later, click the entry. The first time you open an entry on a site, LoginDock asks for access to that site only; the page then opens and the login field is focused.
3. LoginDock fills the username it remembered into the account field, and the browser's password manager offers your saved accounts (or fills the password automatically).
4. With Pro auto-select enabled, LoginDock picks the account at the position you configured (edit entry → account position), reads the filled username back, and tries the next position if it does not match the remembered account.
5. Review the filled fields and click **Sign in** yourself.

## Privacy

- Passwords stay in the browser's password manager. LoginDock writes back only the **username** it remembers and reports whether the password field ended up filled — it never reads, stores or types a password.
- Entries and settings live in `chrome.storage.local`. No analytics, no telemetry.
- Entry icons are loaded from the site you saved, so the list renders in colour. That request goes to that site, not to us.
- Optional Pro sync uploads **entries only** (title, URL, icon, remembered username) through your browser account's sync storage — the same channel Chrome/Edge use for bookmarks. Passwords never enter storage, so they never sync. Turning sync off deletes the synced copy.
- Network requests happen only for license activation/validation against `api.annmax1983.com`.

## Permissions

| Permission | Why |
|---|---|
| `storage` | Save entries, settings and license state locally; Pro sync uses the browser's sync storage |
| `contextMenus` | The right-click "Save this login page" action |
| `scripting` + `activeTab` | Inject the assist script into the page you are saving, and into a page you opened from an entry |
| Page access **per site** (optional) | Asked for one origin at a time, the first time you open an entry on that site — LoginDock never gets blanket access to every website |
| `debugger` | Pro auto-select / verification click need real input events, and only the browser's debugger interface delivers them. Declared at install; attached to one tab only while a pick runs and dropped right after, with a short "debugging" banner meantime. Chrome/Edge only. |

There is no declarative content script: nothing runs on a page until you save one of its URLs or open an entry that points there.

## Supported browsers

Chrome and Edge (Manifest V3, Chrome 116+). Firefox support is planned; the debugger-backed features are Chromium-only by design.

## Development

```bash
npm install        # dev-only: terser
npm test           # node --test (logic + message-layer mocks)
npm run build      # minify + zip → publish/logindock-v{version}.zip
npm run icons      # regenerate icons/*.png (and assets/icon-master.png)
```

Load the repository root as an unpacked extension (`chrome://extensions` → Developer mode) to try it.

## Links

- Website: https://annmax1983.com
- License & pricing: https://annmax1983.com/checkout?plugin=logindock