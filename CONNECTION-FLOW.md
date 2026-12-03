# June-X Ultra (`.wdp`) — WhatsApp connection flow

How the runtime boots, authenticates, pairs and reconnects. Every value below is
the behaviour this repository ships with.

## 1. Boot order

| Step | Where | Detail |
|---|---|---|
| env load | `index.js` top | `dotenv` before anything else |
| console | `index.js` top | `chalk` resolved once via `.default` (ESM-safe) |
| doctor / disk checks | `main()` | unchanged `.wdp` startup |
| session dir | `utils/juneAuth.js` | `SESSION_DIR` = `<cwd>/session` |
| prepare session | `main()` → `prepareSession()` | local creds win; server only when needed |
| fixed pause | `main()` | `await delay(3000)` |
| build socket | `connectSocket()` | single socket lifecycle |
| keep-alive server | module load | unchanged `startKeepAliveServer()` |

## 2. Session source policy

`prepareSession()` in `utils/juneAuth.js`:

1. no `SESSION_ID` → `validateSession()`; valid local creds win, nothing else happens
2. `SESSION_ID` set + valid local creds → **local wins, server is never contacted**
3. `SESSION_ID` set + no/invalid local creds → `GET <server>/session/<handle>`
   → `base64 → gunzip → JSON` → `session/creds.json`
4. `await delay(2000)` → re-validate → `await delay(1000)`

`validateSession()` requires `creds.json` to contain `noiseKey`, `signedIdentityKey`
and `signedPreKey`, and to **not** be `registered: false`. An unregistered session
means the whole `session/` directory is deleted before reconnecting.

## 3. Auth state

```js
const { state, saveCreds } = await useMultiFileAuthState(juneAuth.SESSION_DIR)
sock.ev.on('creds.update', onCredsUpdate)   // → saveCreds()
```

Multi-file auth only. No SQLite auth store, no session-server snapshot on the
connect path, no file→SQLite migration, no remote auth mirror.

## 4. Socket configuration

| Option | Value |
|---|---|
| `browser` | `Browsers.macOS('Chrome')` |
| `logger` | `pino({ level: 'silent' })` |
| `auth.keys` | `makeCacheableSignalKeyStore(state.keys, pino({level:'fatal'}).child({level:'fatal'}))` |
| `markOnlineOnConnect` | `!stealthEnabled` |
| `generateHighQualityLinkPreview` | `true` |
| `syncFullHistory` | `false` |
| `defaultQueryTimeoutMs` | `60000` |
| `connectTimeoutMs` | `60000` |
| `keepAliveIntervalMs` | `10000` |
| WA version | `resolveWaWebVersion()` — 3-tier, 6 h TTL, 405 bust |

> Baileys 7 reads `version`. Both `version` and `waVersion` are supplied, so the
> resolved live version is honoured without changing the config shape.

## 5. Pairing code

* `usePairingCode = !process.argv.includes('--qr-code')`
* fires only when `state.creds.registered !== true`
* number sources, in order: `PAIRING_NUMBER` → TTY readline prompt → owner/fallback
  (`263719647303` as the last resort)
* digits stripped, then validated (`awesome-phonenumber`; shape-check fallback)
* invalid number → log `Invalid phone number format` + `process.exit(1)`
* **`setTimeout(..., 3000)`** after socket creation
* `sock.requestPairingCode(number)` → `XXXX-XXXX` → green console banner
* on failure: wipe `./session`, `delay(3000)`, `connectSocket()`, max 3 attempts
* `--mobile` throws `Cannot use pairing code with mobile api`

## 6. QR

`--qr-code` only. `qrcode.toString(qr, { type: 'terminal', small: true })` for every
distinct ref.

## 7. Connection lifecycle

| Event | Behaviour |
|---|---|
| `open` | reset close counter → `June Bot connected successfully!` → `Connected to => <jid>` → greeting |
| `close` 401 / `loggedOut` | **`rmSync('./session', {recursive:true, force:true})`** → `delay(3000)` → `connectSocket()` |
| `close` 405 | drop the cached WA Web version, then back off |
| `close` other | `min(5000 × 1.6^(n-1), 60000)` ms, then `connectSocket()` |
| logs | `DISCONNECT_REASONS` table |

## 8. Console format

`utils/juneAuth.js#printLog()`:

```
[HH:MM:SS] ✅ message      (info 💡 / success ✅ / warning ⚠️ / error ❌ / connection 🔌)
```

with a fixed colour map, emoji map and timezone default (`Africa/Harare`).

## 9. Unchanged runtime (not part of the connection flow)

* message pipeline / command handler / status automations
* `database.js` SQLite store for **bot data** (settings, warnings, notes…)
* dashboard, health endpoint, disk manager, quarantine sweeper
* `checkAndHandleSessionFormat()` (rejects retired `JUNE-MD:~`-style IDs)
* `utils/juneDb/*` modules remain on disk but do not participate in login

## 10. Not on the connect path

`getLoginMethod()` (login menu) · `connectViaSessionServer()` · `downloadSessionData()`
· `restoreSessionFromDB()` · `requestPairingCode()` (replaced) · `renderQr()` (replaced)
· `checkSessionIntegrityAndClean()` · `useSQLiteAuthState()` · `validateSQLiteAuth()`
· `finalizePendingFileMigration()` · remote auth mirror restore.
