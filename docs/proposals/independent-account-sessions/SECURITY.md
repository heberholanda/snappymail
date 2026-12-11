# Security requirements: independent account sessions

Scope: the design in [PLAN.md](PLAN.md) compared with upstream `master` (`0e1f526`). This is a **read-only design review**: code was read, nothing was run or changed.

## 1. Verdict

The design is sound in principle, and better than today in three areas, **provided the requirements in section 2 are met**:

- **Authentication strength: better.** Each account goes through the normal login pipeline, so its own 2FA applies natively (today, adding an account does not run the login hooks).
- **Credentials at rest: better.** No account's password is stored under another account's key.
- **Data isolation: better.** Each account has its own folder, address book, key store and encryption key.
- **Cookie theft: about equal.** A holder of the session cookies already reaches every linked account through the server today.
- **Logout and request binding: needs to be stricter than today.** Logout, request tokens and session lifetime were built for a single session per browser. With several sessions per browser they must be stricter; sections 2 and 3 list what is required.

## What is deliberately not published here

The review also contains observations about the *current* behaviour of the project, with file and line references. Those are not published in this public proposal: the project asks for security reports to be sent privately (see the repository `SECURITY.md`). They are being handled outside this pull request.

## 2. Mandatory design requirements

1. The server resolves the account from an explicit per-request session identifier, validated against that session's cookie and server entry. The active pointer is used only for top-level page loads.
2. Each session has a random id and a random CSRF token created at successful login, stored server-side, never derived from the e-mail or `APP_SALT`, and never logged.
3. The session entry is created only after `filter.account`, IMAP login and all `login.success` hooks succeed.
4. "Add session" reuses the login path end to end: hooks, captcha, delay, auth logging.
5. Logout requires the session id and token, deletes the server entry, revokes that session's remember-me record, clears only its cookies and fires a `logout` hook.
6. One invalid session never clears the others.
7. Sessions have idle and absolute lifetimes enforced on read, not only by the daily garbage collection.
8. A hard cap on sessions per browser (for example 5 to 8); one cookie per session; `Set-Cookie` stays within header limits.
9. Cookies keep HttpOnly, Secure and SameSite=Strict. The mode refuses to enable with `cookie_samesite=None`.
10. Remember-me is per session and still needs its server-side record; restoring several sessions is bounded by the cap.
11. With the option on, all additional-account endpoints and `GetAccounts` are inert. No stored password is ever promoted to a session.
12. Switching validates the target session server-side and returns fresh application data with that session's token. It never accepts an e-mail that is not an open session.
13. Audit log lines for session create, switch, logout and expiry carry the IP, the account and a non-secret session fingerprint.
14. Plugins that write additional accounts or key data keyed by the browser session token are blocked or adapted before the option can be enabled.

## 3. Security test checklist

- Stale tab A after a switch to B: JSON action, upload, raw download, proxy and logout never act on B.
- Logout of A, then replay of A's saved cookies: rejected; B unaffected.
- Right password with missing or wrong 2FA code on add-session: no session, no cookie, no server entry, one auth-failure log line.
- Add-session with an address denied by `filter.account`: rejected.
- Switch to an address that is not an open session, or to a legacy additional account: rejected.
- Forged pointer to another user's session id without its cookie: rejected.
- Tamper with one session cookie: only that session is dropped.
- Pre-set session cookie before login: the id is regenerated.
- Cross-site POST to logout and to switch without a token: rejected.
- One session more than the cap: refused, existing ones intact.
- Remember-me for A and B: logging out A leaves B restorable; A's remember-me cookie replayed afterwards fails.
- 2FA enable, disable or show-secret in A never touches B's storage.
- A's contacts, PGP keys, S/MIME, identities, settings and files are unreachable from B.
- Option on with a legacy list: unread-count and import return false and do not decrypt anything.
- Option off again: orphan session cookies are ignored and cleared.
- Password change in A: A's other sessions behave as specified; B is unaffected.
- Brute force through add-session triggers the same fail2ban lines and delay as the login page.

## 4. Not verified

- Web-server header limits and browser cookie-count limits; the 8 KB figure is general knowledge, not taken from this code.
- Whether the non-SQLite PDO address book and `sqlite_global` scope rows strictly by e-mail (only the constructor was read).
- `plugins/nextcloud`, `login-oidc` beyond its header and `FilterAppData`, and `login-external`, `login-cpanel`, `login-http` beyond their `LoginProcess` calls.
- Enforcement of `Sec-Fetch-*` headers (only the `secfetch_allow` config key was seen).
- `RecTimeDirRemove`, `KeyPathHelper`, `verifyCacheByKey`, and the Sieve and attachment-temp paths.
- Front-end behaviour beyond the cited lines, in particular whether any request path bypasses `rl.fetch` and therefore the token.
- The working tree was on `master` without local changes, but it was not diffed against upstream.
