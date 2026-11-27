# LoginDock - Multi-Account Login Manager

English | [中文](languages/README_zh.md) | [Español](languages/README_es.md) | [Deutsch](languages/README_de.md) | [日本語](languages/README_ja.md) | [Français](languages/README_fr.md)

A bookmark manager for login pages that understands you have more than one account per site. Save a sign-in page once, keep a profile per account, and open the right one in a click. LoginDock types the account name; **your browser's own password manager** supplies the password. It never sees, stores or transmits passwords.

## Highlights

- **One login, many profiles** — a GitHub entry can hold *Personal*, *Work* and *Client* side by side. Clicking an entry with several profiles asks which one to open; one click later the username is in the field.
- **One-click save** — capture the current login page from the popup, the right-click menu or `Alt+Shift+D`. Saving the same page again while a different account is showing adds that account as a new profile.
- **The popup is about this site only** — it lists the logins saved for the site in the current tab, so a long list never buries the one you need. The totals row at the bottom (*6 logins · 9 account profiles*) opens **All logins**, the page where every entry is searched, renamed and edited.
- **Open & fill** — opening a profile writes its username into the account field and focuses it, so your browser's saved-password dropdown appears too. Password fields are never written to, and the form is never submitted for you.
- **Omnibox quick open** — type `ld` + space in the address bar, then a site or account name.
- **Reuse open tabs** — optional: opening an entry reloads its already-open tab instead of creating a new one.
- **Export / import** — JSON export, and import from JSON, CSV (`url, username, label`), a list of URLs or a bookmarks HTML file.
- **Pro: up to 2,000 logins, 50 profiles each** — far past the free 5 x 1, plus bulk import that ignores the free limits, auto-select of the chosen account in the browser's own password list, one click on the "I'm not a robot" box, and cross-device sync.
- **Pro: cross-device sync** — logins and profiles stay in step through your browser account's sync storage. Names only, never passwords, and deletes propagate instead of coming back.
- **You always click Sign in.**

## Free vs Pro

| | Free | Pro |
|---|---|---|
| Saved logins | 5 | Up to 2,000 |
| Account profiles per login | 1 | Up to 50 |
| Open + browser-native password autofill | ✅ | ✅ |
| Omnibox, right-click save, reuse tab | ✅ | ✅ |
| JSON export | ✅ | ✅ |
| Auto-select the account in the password dropdown | — | ✅ |
| One click on the "I'm not a robot" box | — | ✅ |
| Import | Up to the free limits | Bulk, up to the same ceilings |
| Cross-device sync (logins + profiles) | — | ✅ |

Free is a real tool, not a trial: five logins with one account each stay free, and your data is always exportable. One license key activates on two browsers; removing the license frees the slot. Validation is throttled (~every 2 hours) and works offline from the cached license. Only an explicit rejection from the licence server (401/403) revokes Pro — a network failure or a server error never locks you out of your own data.

## How it works

1. Open a login page and click **Save current login page** (or right-click → save, or `Alt+Shift+D`).
2. Opening an entry is a single click: site access is granted at install, so no permission prompt interrupts it. The page opens and the account field is focused.
3. LoginDock fills the selected profile's username; the browser's password manager offers the matching saved password.
4. Review the fields and click **Sign in** yourself.

## Privacy

- Passwords stay in the browser's password manager. LoginDock writes only the **username** of the profile you chose and reports whether the field was filled. It never reads, stores or types a password. Only for the seconds a Pro auto-select (or the "I'm not a robot" click) takes does it drive the browser through the debugger interface, with real mouse and key events — and never on a password field.
- Logins and settings live in `chrome.storage.local`. No analytics, no telemetry.
- A "revealed password" box (a `type=text` input whose name says `password`) is treated as a password field, never as an account field, so it cannot be captured by mistake.
- URLs are normalised before storage: `user:pass@` credentials, session/token query parameters and anchors are stripped. SPA route fragments such as `#/login` are kept, because that is where the login page lives.
- Optional Pro sync uploads **logins and profiles only** (title, URL, icon, account labels and usernames) through your browser account's sync storage — the same channel Chrome/Edge use for bookmarks. Passwords never enter storage, so they never sync. Turning sync off stops syncing and leaves the cloud copy untouched; **Delete cloud copy** removes it explicitly.
- Network requests happen only for licence activation/validation against `api.annmax1983.com`.

## Permissions

| Permission | Why |
|---|---|
| `storage` | Logins, profiles, settings and licence state locally; Pro sync uses the browser's sync storage |
| `contextMenus` | The right-click "Save this login page" action |
| `scripting` + `activeTab` | Inject the assist script into the page you are saving, and into a page you opened from an entry |
| `debugger` (Pro) | Open the browser's own password list, press real keys and tick the "not a robot" box. Attached only while a pick runs, then detached at once |
| Page access (declared at install) | Granted once at install, so opening an entry never asks; narrow it per site or per extension in `chrome://extensions` whenever you like |

No `tabs` permission, and page access is http(s) only — never `file://` or browser-internal pages. `debugger` is declared, but it attaches only for the seconds a Pro pick takes and detaches immediately after. There is no declarative content script: nothing runs on a page until you save one of its URLs or open an entry that points there.

## Supported browsers

Chrome and Edge (Manifest V3, Chrome 116+), plus a separate Firefox build (140+) on Firefox Add-ons. Both builds use the same entry format, so a JSON export from one imports into the other. The two features that need Chrome’s trusted input — account auto-select and the human-verification click — ship in Chrome/Edge only; on Firefox you pick the account from the browser’s own dropdown.

## Development

```bash
npm install        # dev-only: terser
npm test           # node --test (pure helpers + message-layer mocks)
npm run build      # minify + zip → publish/logindock-v{version}.zip
npm run icons      # regenerate icons/*.png (and assets/icon-master.png)
```

Load the repository root as an unpacked extension (`chrome://extensions` → Developer mode) to try it.

## Storage schema

Entries are stored under `ld_entries` as schema v2:

```js
{
  id, url, title, favicon,
  accounts: [{ id, username, label, slot, added, lastUsed, updatedAt, deletedAt }],
  defaultAccountId, added, updatedAt, lastUsed, deletedAt
}
```

v1 records (`username` + `accountIndex` on the entry) are migrated on first read into a one-profile entry, so an update never loses a remembered name. Deletes are tombstones (`deletedAt`) kept for 90 days so they can propagate through sync instead of being re-uploaded by another device.

## Links

- Website: https://annmax1983.com
- Source: https://gitee.com/annmax1983/LoginDock
- Licence & pricing: https://annmax1983.com/checkout?plugin=logindock
