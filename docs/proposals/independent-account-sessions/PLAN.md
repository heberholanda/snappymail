# Proposal: independent account sessions (opt-in)

Status: **proposal / study only**. No core code is changed by this pull request.
Scope of this document: what would have to change, in which order, where to stop and decide, and what to watch out for.
Companion documents: [PLUGIN-IMPACT.md](PLUGIN-IMPACT.md), [SECURITY.md](SECURITY.md).

Everything below comes from reading upstream `master` (`0e1f526`). Sizes and effort are **estimates from reading, not measurements**.

## 1. Goal

Treat every signed-in account as its own session:

- each account signs in with its own credentials (password, or password + 2FA code);
- each account signs out on its own, **including the first one**;
- signing out of one account never ends another account's session;
- the account menu looks the same as today (list, one-click switch, "Add account", "Logout").

Non-goals: changing how mail is read, composed or stored on the IMAP side; changing the default behaviour (everything is opt-in, default off).

## 2. How it works today (facts)

| Topic | Today | Where |
|---|---|---|
| Main session | cookie `smaccount` (the `MainAccount`, encrypted with the server key) + a server-side `SESSION` entry | `Actions/UserAuth.php` `getMainAccountFromToken`, `LoginProcess`, `SetAuthToken` |
| Additional accounts | list stored in the main account's `CONFIG` storage; passwords encrypted with the main account's `CryptKey` | `Actions/Accounts.php` `GetAccounts`/`SetAccounts`, `Model/AdditionalAccount.php` |
| Active additional account | cookie `smadditional` | `UserAuth.php` `SetAdditionalAuthToken`, `getAccountFromToken` |
| `CryptKey` | random key sealed with the main account's IMAP password, stored under the main account | `Model/MainAccount.php` |
| Data of an additional account | stored in a sub-folder of the main account | `Providers/Storage/FileStorage.php`, `Providers/Files/FileStorage.php` (`ParentEmail`) |
| Logout | clears `smadditional` and `smaccount`; the "only the additional account" variant was disabled on purpose (issue #241) | `Actions/User.php` `postLogout`, `UserAuth.php` `Logout` |
| CSRF token | derived from the active account's hash (`1-…` main, `2-…` additional) | `Utils.php` `GetConnectionToken` |

Consequence: additional accounts cannot be opened without the main session, because their passwords are sealed with a key that only the main session can unseal. That is why logging out of the main account ends everything. It is also a deliberate security property.

Footprint measured with `grep` on the core: `getMainAccountFromToken` 24 uses in 11 files, `getAccountFromToken` 51 in 17, `AdditionalAccount` 27 in 12, `MainAccount` 76 in 17, `CryptKey` 22 in 7, `ParentEmail` 6 in 5.

## 3. Target model

Each login creates a **full, independent session** that goes through the normal login pipeline (so hooks such as `login.success` and the official `two-factor-auth` plugin run for it).

- The browser holds a **set of sessions** plus an **active pointer**.
- **Add account** = a normal login that adds a session to the set instead of replacing the current one.
- **Switch** = move the active pointer to another open session; the server checks that the session is still valid.
- **Logout** = end only the active session (server-side entry, remember-me data, cookie), then activate another open session, or show the login page when none is left.
- Each account has its own `CryptKey` and its own storage folder. No list of other accounts is stored, and no account's password is encrypted with another account's key.
- Behind a config option, default **off**: `[security] independent_account_sessions` (name to be agreed). With it off, today's behaviour is unchanged.

The menu, the switch and the buttons keep their look. What changes is behind them, plus a few small details (section 6).

## 4. Decisions to take before coding

| # | Question | Options | Leaning |
|---|---|---|---|
| D1 | How are several sessions kept in the browser? | one cookie per session; or one cookie holding a list | one cookie per session (a list can hit the 4 KB cookie limit); measure in the spike |
| D2 | Which account becomes active after a logout? | previous; first in list; most recent | most recent open one |
| D3 | What happens to existing additional accounts when the option is switched on? | ignore; re-login each; migrate | ignore + show them as "re-login needed" (a migration would need passwords that are only available inside the old main session) |
| D4 | Idle auto-logout: all sessions or only the active one? | all; active only | per session, using the account's own activity |
| D5 | Maximum number of simultaneous sessions | fixed (e.g. 5) / configurable | configurable, small default |
| D6 | Should the old additional-accounts feature stay? | keep both modes; remove the old one later | keep both; revisit after a release or two |
| D7 | How do requests identify the account they were made for? (several tabs share cookies) | account hash in the CSRF token (already the case) plus an explicit account id on each request | see SECURITY.md |

## 5. Work plan and checkpoints

Each phase ends with a **checkpoint**: a short list of things that must be true to continue. If a checkpoint fails, stop and reassess instead of pushing on.

### Phase 0 — Align with the maintainer (no code)
- Open an upstream discussion or issue with a one-page summary and ask whether an opt-in "independent sessions" mode would be welcome. Issue #241 shows the maintainer disabled a simpler variant.
- **C0:** the maintainer is not opposed to an opt-in mode, or tells us what shape would be acceptable. If the answer is "no", stop here: the plugin approach remains the fallback.

### Phase 1 — Spike (throwaway branch)
- Prove the mechanics only: two sessions in one browser, switch, per-session logout, cookie size, behaviour of two tabs.
- **C1 (go/no-go):** switching and per-session logout work with no change to the IMAP side; cookie size is acceptable for the chosen D1; list of unexpected core assumptions is written down; estimate re-done with real numbers.

### Phase 2 — Server: session set and auth flow
- Session set storage and validation; active pointer; `LoginProcess` "add" mode; `switchAccount`; per-session `Logout`; remember-me per session; config option.
- Files mostly in `Actions/UserAuth.php`, `Actions/User.php`, `Actions/Accounts.php`, `Utils.php`, `Config/Application.php`.
- **C2:** with the option off, the existing test suite and a manual smoke test behave exactly as before (no diff in cookies and responses); with it on, login/switch/logout pass automated tests; every endpoint resolves the account from the validated session, never from a client-supplied value alone.

### Phase 3 — Storage and per-account data
- Stop redirecting an account's data into the "parent" folder in the new mode; per-account address book, PGP/S-MIME keys, files, remote-contacts password key (`Contacts.php` uses the main `CryptKey`), caches keyed by `Hash()`.
- **C3:** two accounts in one browser cannot see each other's contacts, keys, files, settings or caches (automated test with both orders of login); no code path still calls `getMainAccountFromToken()` in the new mode for per-account data.

### Phase 4 — Front-end
- `View/User/SystemDropDown`, `Stores/User/Account`, `Common/UtilsUser`, `View/Popup/Account` ("Add account" becomes a login form), `Settings/User/Accounts`, `App/User` logout and idle timer, `Model/Account`.
- Every request carries the account it was made for; a page that belongs to account A reacts safely when the active session changed in another tab.
- **C4:** same look as today in the account menu; add/switch/logout from the UI pass browser tests (two tabs, back button, reload); no unexpected visual change with the option off.

### Phase 5 — Plugins and integrations
- Work through [PLUGIN-IMPACT.md](PLUGIN-IMPACT.md): adapt what needs it, verify what does not.
- **C5:** each plugin in the "needs work" list has either been adapted and tested, or is documented as unsupported with the option on (and refuses to load or warns).

### Phase 6 — Migration, upgrade and downgrade
- Switching the option on and off must not lose mail or settings and must not leave readable credentials behind. Decide D3.
- **C6:** documented and tested path in both directions; old stored lists are either still usable (option off) or removed securely.

### Phase 7 — Security hardening and review
- Implement the requirements from [SECURITY.md](SECURITY.md); abuse-case tests; independent review.
- **C7:** every "high" finding closed or accepted in writing; abuse-case suite green.

### Phase 8 — Upstream pull request(s)
- Small commits, one concern each; the smallest useful part first (option + server), then front-end, then docs.
- **C8:** CI green; change log entry; docs for administrators (what the option does, limits, plugin compatibility).

Rough size (estimate, to be replaced after C1): a few hundred lines of PHP in about 10–15 files, a similar amount of JS in about 8 files, plus tests. The risk is concentrated in authentication and storage, not in line count.

## 6. Visible differences for users (small)

- The first account is no longer special: no "main" label and it can be removed like the others (today it cannot).
- The list shows open sessions only, not accounts "remembered" from a previous visit.
- "Add account" needs a full login (password, and the 2FA code when the account has it) every time, because there is no stored list to unseal.

## 7. Points of attention

1. **Several tabs share cookies.** A request from a tab showing account A can reach the server after another tab switched to B. Requests must be bound to the account the page was loaded for.
2. **Cookie size and count.** N sessions means N credentials in the browser; keep the limit explicit.
3. **Logout must be complete:** server-side entry, remember-me data, other tabs, back button, idle timer.
4. **Hooks assume one login per browser.** Plugins using `login.success`, `filter.account`, `imap.after-login` see one event per account; some keep global state.
5. **Storage keyed by "parent".** `ParentEmail()` and `FileStorage` assume a main account; keep the old path for the old mode.
6. **`CryptKey` is per main account.** Anything encrypted with it (remote-contacts passwords, PGP backups, OAuth token bundles in plugins) must follow the account.
7. **Integrations** (Nextcloud, ownCloud) log in and out through `LoginProcess` / `Logout(true)` and must keep working unchanged with the option off.
8. **Performance:** more simultaneous IMAP-authenticated sessions; the unread-count polling already exists per additional account.
9. **Upgrade path:** keep the option default off; never convert data silently.
10. **Backward compatibility of cookies and JSON responses** used by third-party front-ends.

## 8. Test plan (outline)

- Unit/PHP: session set (add, validate, expire, remove), active pointer, per-account storage isolation.
- Browser (Playwright, reusing the approach of the existing plugin tests): login two accounts, switch, logout each (first one included), two tabs, reload, back button, idle timer, add account with wrong password / wrong 2FA code.
- Security abuse cases: see [SECURITY.md](SECURITY.md).
- Regression: option off must be byte-for-byte the old behaviour for the existing flows; run against Nextcloud/ownCloud helper code paths where possible.

## 9. Alternatives considered

- **Keep today's model, only improve logout** (opt-in "log out of the additional account only" + forget list on logout). About 10–15 lines and low risk, but the main account stays special; this is what the companion plugin does today from the front-end.
- **Promote another account to main on logout.** Needs a new session, re-sealing of the list with a new key and migration of the data stored under the old main account; it simulates independence while keeping the dependency. Not recommended.
- **Encrypt the list with the server key instead of the main key.** Removes the dependency but weakens a security property (the administrator could read all linked passwords without the main password). Rejected.

## 10. Exit criteria for this study

This proposal is "done" when the maintainer has answered C0 and the spike (C1) produced real numbers. Until then it is only a plan.
