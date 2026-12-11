# Plugin impact report

How this was made: a static search of the 67 plugins in upstream `master` (`0e1f526`) for the core APIs and hooks that the "independent sessions" proposal would touch (`getMainAccountFromToken`, `getAccountFromToken`, `MainAccount`, `AdditionalAccount`, `CryptKey`, `GetAccounts`/`SetAccounts`, `LoginProcess`, `SetAuthToken`, `Logout`, cookies, and login/account hooks). Nothing was run. A plugin that does not appear here simply did not match; it was not audited line by line.

Reminder of what changes in the new mode (see [PLAN.md](PLAN.md)): every account is a full session with its own login, its own `CryptKey` and its own storage; there is no stored list of additional accounts and no "main" account that the others depend on. With the option off nothing changes for anyone.

Legend: **High** = depends on the main/additional model and would need real changes or must be declared unsupported with the option on. **Medium** = works in principle but touches login, keys or tokens and needs adaptation or at least tests. **Low** = reads the active account only; expected to keep working if `getAccountFromToken()` keeps returning the active session's account.

## High

| Plugin | Why (evidence) | Likely action |
|---|---|---|
| `login-o365` | Stores OAuth token bundles under the **main** account's `CONFIG`, encrypted with the main `CryptKey`; creates additional accounts with `LoginProcess(..., false)` and `asTokenArray($main)`; uses cookies | Rework: tokens per account and per session; "add account" becomes a normal login |
| `login-oidc` | `getMainAccountFromToken` in ~6 places; switches off the `AdditionalAccounts` capability; `filter.account`; `LoginProcess` for main and additional; remember-me | Rework or document as "additional accounts handled by the plugin" |
| `ldap-mail-accounts` | Its whole purpose is to fill the additional-accounts list (`GetAccounts`/`SetAccounts`, builds `AdditionalAccount`) | Unsupported with the option on (no list exists), or redesign as "suggested accounts" |
| `smtp-use-from-adr-account` | Sends as another account by walking the main account's additional list | Rework against the session set |
| `login-gmail` | Encrypts tokens with the main `CryptKey`; `MainAccount` checks; `LoginProcess`; cookies | Adapt: per-session keys |
| `login-oauth2` | `MainAccount` checks, notes on re-sealing the `CryptKey`, `filter.account`, `imap.after-login` | Adapt and test key re-sealing per session |
| `demo-account` | Own storage keyed by `MainAccount`; hooks `json.before-accountsetup` and `json.after-accountsandidentities`; cookies | Adapt or mark unsupported |
| `nextcloud` (plugin) and the Nextcloud / ownCloud **integrations** (`integrations/*/lib/Util/SnappyMailHelper.php`, `Application.php`) | `LoginProcess`, `Logout(true)`, `SetSignMeToken`, `MainAccount` checks | Must behave exactly as before with the option off; decide what "logout" means for them with it on |

## Medium

| Plugin | Why (evidence) | Likely action |
|---|---|---|
| `two-factor-auth` (official) | Hook `login.success` and code typed against `MainAccount`; settings read with `getMainAccountFromToken()`; data stored per account | **Positive effect:** each account logs in through the normal pipeline, so its own 2FA applies natively. Verify the settings screen and enrollment act on the *active* session's account |
| `change-password` | `SetAuthToken` and `resealCryptKey` for a `MainAccount` | Test that re-sealing applies to the active session only |
| `login-external`, `login-cpanel`, `login-http`, `login-remote`, `proxy-auth` | Call `LoginProcess` themselves (SSO-style entry points) | Decide per entry point: replace the current session or add one; avoid creating duplicate sessions on every request |
| `recaptcha` | Hooks `json.before-login` / `json.after-login` | "Add account" now goes through login: decide whether the check applies |
| `custom-login-mapping` | Comment says it runs at `DoLogin`, `ServiceSso`, `DoAccountSetup` | Check that it runs for each added account |
| `multi-account-2fa` (companion plugin, PR #2206) | Exists to give additional accounts their own 2FA | **Becomes unnecessary** in the new mode (the official 2FA plugin does it); keep it for the old mode and make it step aside |

## Low

- Plugins that call `getAccountFromToken()` for the active account only: `avatars`, `conversation`, `haveibeenpwned`, `imap-contacts-suggestions`, `kolab`, `mailbox-detect`, `send-later`, `snooze`, `virustotal`. Per-account data they keep (for example `send-later`, `snooze`, `kolab`) should be checked for isolation between sessions.
- Plugins that only hook `login.credentials`, `imap.before-login`, `smtp.before-login` and similar, for example `ldap-login-mapping`, `login-override`, `login-virtuser`, `login-autoconfig`, `proxy-mapping`, `auto-domain-grab`, `override-smtp-credentials`, `login-proxyauth-example`, `search-filters`, `example`. In the new mode these hooks run once per account login, which is what they already expect; not enumerated one by one.

## No impact expected

Everything else (themes, composer and UI plugins, caches, address-book suggestions that do not use accounts, `change-password-*` drivers, `view-ics`, `wysiwyg-example`, …) did not match any of the searched APIs.

## Numbers

- High: 8 entries (7 plugins + the integrations). Medium: 6 rows (about 11 plugins). Low: 9 plugins plus the login-hook group. Rest: no match.
- Front-end: no plugin in `plugins/` touches the account menu, `AccountUserStore` or the logout button, apart from the companion `multi-account-2fa`.

## Limits of this report

- Static search only; a plugin can reach the same behaviour through other calls.
- Third-party plugins that are not in this repository were not looked at.
- The plan is to repeat this check with real tests at Phase 5.
