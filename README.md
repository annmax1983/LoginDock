# LoginDock - One-Click Login Pages

English | [中文](languages/README_zh.md) | [Español](languages/README_es.md) | [Deutsch](languages/README_de.md) | [日本語](languages/README_ja.md) | [Français](languages/README_fr.md)

A bookmark manager for login pages. Save any sign-in page with one click, open it later, and let **your browser's own password manager** fill the credentials. LoginDock never sees, stores or transmits your passwords.

## Highlights

- **One-click save** — capture the current login page (title, icon, URL) into your entry list, from the popup, the right-click menu or `Alt+Shift+D`.
- **Open & fill** — opening an entry focuses the username field so the browser's saved-password dropdown appears; single-account sites usually autofill on load.
- **Omnibox quick open** — type `ld` + space in the address bar, then a site name.
- **Reuse open tabs** — optional: opening an entry reloads its already-open tab instead of creating a new one.
- **Export / import** — back up entries as JSON and restore them on any browser (free).
- **Pro: auto-select account** — simulated mouse & keyboard pick your account from the native dropdown (Chrome/Edge, optional debugger permission). Readback calibration verifies the picked username and retries the next position if the dropdown order moved.
- **Pro: human-verification click** — one best-effort click on "I'm not a robot" style checkboxes. Image CAPTCHAs are never solved.
- **Pro: cross-device sync** — entries stay in step across devices through your browser account's sync storage. Entries only — never passwords.
- **You always click Sign in** — LoginDock never submits the login form for you.
- **Account memory** — remembers which username was filled last, per entry.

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
3. The browser's password manager offers your saved accounts (or fills them automatically).
4. With Pro auto-select enabled, LoginDock picks the account at the position you configured (edit entry → account position), reads the filled username back, and tries the next position if it does not match the remembered account.
5. Review the filled fields and click **Sign in** yourself.

## Privacy

- Passwords stay in the browser's password manager. LoginDock only reads back the **username** (to remember your last account) and whether filling succeeded.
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
| `debugger` (optional) | Pro auto-select / verification click need real input events; requested only when you enable those features. A short "debugging" banner appears while it runs. Chrome/Edge only. |

There is no declarative content script: nothing runs on a page until you save one of its URLs or open an entry that points there.

## Supported browsers

Chrome and Edge (Manifest V3, Chrome 116+). Firefox support is planned; the optional debugger features are Chromium-only by design.

## Development

```bash
npm install        # dev-only: terser
npm test           # node --test (logic + message-layer mocks)
npm run build      # minify + zip → publish/logindock-v{version}.zip
```

Load the repository root as an unpacked extension (`chrome://extensions` → Developer mode) to try it.

## Links

- Website: https://annmax1983.com
- License & pricing: https://annmax1983.com/checkout?plugin=logindock