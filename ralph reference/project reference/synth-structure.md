# D&D Synth — структура

**Какво е:** дашборд за игралната маса. Големи бутони-сцени (Кръчма, Пътуване, Мистерия,
Бой, Тежък бой, Бос, Победа, Тъга, Лагер); всяка е вързана към Spotify плейлист. Цък → Spotify
пуска плейлиста РАЗБЪРКАНО, от случайна песен, на устройството, което вече свири (телефон,
компютър, колонка). Друга сцена = друг плейлист, веднага. Отгоре: процедурна атмосфера
(дъжд, вятър, огън, напрежение), синтезирана с Web Audio в самия браузър — без аудио файлове.

**Къде живее:** https://kalojandg.github.io/dnd-synth/ (репо `kalojandg/dnd-synth`, публично —
Pages от частно репо е платен). Локално: `D:\Downloads\monk\dnd-synth`.
**Устройство на употреба:** таблет (touch!) на масата, Spotify свири другаде. Потребителят има
Premium — без него плейбек през API няма (PREMIUM_REQUIRED).

**Защо Spotify Web API, а не Web Playback SDK:** таблетът е командният център, не колонката.
API-то командва което и да е Spotify устройство; SDK-то би направило таблета плейър.

## Файлова карта

(Състояние: board 10–100 е слят в `develop` — всички модули са реализирани, не са стъбове.)

(Състояние: board 10–100 е слят в `develop` — всички модули са реализирани, не са стъбове.)

```
index.html                     разметка-скелет: header + контейнери, по един на модул (отровен файл)
manifest.webmanifest           PWA манифест (standalone, тъмен)
assets/icon.svg                иконата (SVG; PNG за iOS homescreen няма — не е таск)
src/config.js                  CLIENT_ID, SCOPES, базови URL-и, STORAGE_PREFIX, redirectUri()
src/auth.js                    PKCE: login / handleRedirect / getAccessToken / logout
src/spotify.js                 Web API клиент: devices, play, shuffle, playlists, state
src/scenes.js                  DEFAULT_SCENES, parsePlaylistRef, createSceneStore (localStorage)
src/scene-grid.js              renderSceneGrid → #scenes
src/player-panel.js            renderDevices/#devices, renderNowPlaying/#now-playing, renderTransport/#transport
src/settings-panel.js          renderSettings → <dialog id="settings">
src/ambience-engine.js         LAYERS, createAmbience (Web Audio, без DOM)
src/ambience-panel.js          renderAmbience → #ambience
src/app.js                     bootstrap(): сглобката и състоянието
src/styles.css                 тъмна touch-first тема и оформление (токени + панели)
tests/dom.js                   помощници: loadPage(), blankWindow(), fakeStorage(), readFile()
tests/*.test.js                node --test + jsdom
scripts/serve.js               локален преглед на 127.0.0.1:45276 — НЕ от агент
rules/code-rules.md            обвързващият правилник при ревю
.github/workflows/pages.yml    тестове + деплой към Pages при push към main
```

## Зони на собственост (защо тасковете вървят паралелно)

Всеки `src/` модул рисува САМО в контейнера, който му е ПОДАДЕН, и не търси чужди елементи по
id. Контейнерите са пинати в `index.html` от скелета — никой фича таск не пипа `index.html`.
Договорите (сигнатури, DOM data-testid-та, форми на данните) са в JSDoc-а в началото на всеки
стъб файл и са ЗАМРАЗЕНИ: консуматорите ги мокват дословно, затова не чакат merged код.
Само `app.js` (integration) ги събира и той върви последен.

## Как работи Spotify страната (жив контракт — факти, не предположения)

**Auth = Authorization Code with PKCE**, без secret, без сървър:
- authorize: `GET https://accounts.spotify.com/authorize?client_id&response_type=code&redirect_uri&scope=<space-joined>&code_challenge_method=S256&code_challenge&state`
- token: `POST https://accounts.spotify.com/api/token` (Content-Type `application/x-www-form-urlencoded`)
  body `grant_type=authorization_code&code&redirect_uri&client_id&code_verifier`
  → `{ access_token, token_type, expires_in (3600), refresh_token, scope }`
- refresh: същият endpoint, `grant_type=refresh_token&refresh_token&client_id`
  → нов `access_token` и (при PKCE) НОВ `refresh_token` — пази го, старият умира.
- verifier: 64 случайни знака [A-Za-z0-9-._~]; challenge = base64url(SHA-256(verifier)), без `=`.
  (`cryptoImpl.getRandomValues` + `cryptoImpl.subtle.digest('SHA-256', …)` — инжектирани.)
- **Redirect URI съвпада ДОСЛОВНО** с регистрираното. Spotify приема http само за loopback IP
  (`127.0.0.1`, не `localhost`). Регистрирани: `https://kalojandg.github.io/dnd-synth/` и
  `http://127.0.0.1:45276/`. `config.redirectUri(location)` ги произвежда.

**Web API** (`https://api.spotify.com/v1`, header `Authorization: Bearer <token>`):
| Какво | Заявка | Бележка |
|---|---|---|
| устройства | `GET /me/player/devices` | `{devices:[{id,name,type,is_active,volume_percent,…}]}` |
| прехвърли плейбек | `PUT /me/player` body `{device_ids:[id], play:true}` | 204 |
| shuffle | `PUT /me/player/shuffle?state=true&device_id=` | 204; ПРЕДИ play |
| пусни плейлист | `PUT /me/player/play?device_id=` body `{context_uri:"spotify:playlist:ID", offset:{position:N}}` | 204 |
| пауза / продължи | `PUT /me/player/pause?device_id=` / `PUT /me/player/play?device_id=` (без body) | 204 |
| следваща | `POST /me/player/next?device_id=` | 204 |
| сила | `PUT /me/player/volume?volume_percent=N&device_id=` | 204; някои устройства (iPhone) не поддържат → 403 |
| състояние | `GET /me/player` | 200 с `{is_playing, progress_ms, item:{name,duration_ms,artists:[{name}],album:{images:[{url}]}}, context:{uri}, device:{id,volume_percent}}`; **204 = нищо не свири** |
| мои плейлисти | `GET /me/playlists?limit=50&offset=` | `{items:[{id,name,uri,images:[{url}],tracks:{total}}], next}` — обхождай `next` до null |
| брой песни | `GET /playlists/{id}?fields=tracks.total` | за случайния offset |

Грешки: тялото е `{error:{status,message,reason?}}`. `reason` при player endpoints:
`NO_ACTIVE_DEVICE` (404), `PREMIUM_REQUIRED` (403). 401 = изтекъл токен → refresh и един повторен
опит. 429 → `Retry-After` (секунди). Ако потребителят ИЗБЕРЕ устройство, винаги подавай
`device_id` — така неактивно, но включено устройство също тръгва без transfer.

## Потокът на една сцена (app.js)

1. старт: `auth.handleRedirect()`; не си влязъл → показва се само „Влез в Spotify".
2. влязъл: `getDevices()`, `sceneStore.list()`, `getMyPlaylists()` (за настройките), poll на
   `getPlaybackState()` на `POLL_INTERVAL_MS`.
3. цък на сцена без плейлист → toast „Сцената няма плейлист" + отваря настройките.
4. цък на сцена с плейлист: busy маркер → device = избраното, иначе активното, иначе toast
   „Отвори Spotify на някое устройство" → `setShuffle(true, device)` → `getPlaylistTrackTotal`
   (кеш per uri) → `playContext({ contextUri, deviceId, offsetPosition: random(0..total-1) })`
   → активна сцена = тази → веднага `getPlaybackState()`.
5. грешка: `NO_ACTIVE_DEVICE` → презареди устройствата + toast; `PREMIUM_REQUIRED` → toast;
   друго → toast с message + `console.error`.
6. Атмосферата е независима: нивата се пазят в storage, `start()` само след жест (iOS).

## Персистенция (localStorage, всички ключове с префикс `dnd-synth.`)

| Ключ | Форма | Собственик |
|---|---|---|
| `dnd-synth.auth` | `{ access_token, refresh_token, expires_at }` (ms epoch) | auth.js |
| `dnd-synth.pkce` | `{ verifier, state }` — само между login и callback | auth.js |
| `dnd-synth.scenes` | `{ overrides: { [id]: { playlistUri } }, custom: Scene[] }` | scenes.js |
| `dnd-synth.device` | `"<deviceId>"` | app.js |
| `dnd-synth.ambience` | `{ [layerId]: 0..1 }` | app.js |

Всеки достъп до storage е в try/catch (частен прозорец хвърля) — модулите получават `storage`
инжектиран, app.js им подава обвивка около `localStorage`.

## ЧЕРВЕНИ ЛИНИИ (нарушение = failed таск)

1. **Нула build, нула фреймуърк, нула runtime зависимости, нула външни скриптове/шрифтове/CDN.**
   Единствената devDependency е `jsdom`.
2. **`src/config.js` не се пипа** от фича таскове (CLIENT_ID, scope-ове, redirect логика са договор
   с Spotify Dashboard-а).
3. **Никакви истински мрежови заявки в тестовете.** `fetchImpl` се инжектира; спек, който пипа
   `api.spotify.com`, е провален.
4. **Договорите в JSDoc-а на стъбовете са замразени.** Нужна промяна → спри и докладвай; не
   преименувай тихо.
5. **Модул рисува само в подадения контейнер.** Търсене на чужд id = нарушение на зоната.
6. `.github/workflows/pages.yml` и `index.html` се пипат само от таск, чиято зона са (в този
   board — никой).
7. Токени, refresh token-и и Client ID не се логват.

## ОТРОВЕН СПИСЪК (споделени файлове → СОЛО lane / само скелет)

- `index.html` — контейнерите на всички; пинат от скелета, не се пипа.
- `src/app.js` — консуматор на всички модули; само integration таскът.
- `src/styles.css` — ЕДИН файл за всички панели → един styles таск; модулите носят класове
  по договора (`scene`, `scene__icon`, `np__art`…), не inline стилове.
- `package.json` / `package-lock.json` — не се променят (няма какво да се добавя).
- `tests/dom.js` — общият помощник; разширява се само ако нов вид проверка го изисква, и
  тогава АДИТИВНО (нови функции, съществуващите не се пипат).

## Команди и портове

| Какво | Команда | Бележка |
|---|---|---|
| Тестове | `npm test` | `node --test "tests/**/*.test.js"` + jsdom; ~1 с |
| Локален преглед | `npm run serve` | **127.0.0.1:45276** — НЕ от агент |
| Деплой | автоматичен | push към `main` → Actions → Pages (integration branch е `develop`; към `main` слива човек) |

⚠ Портове на флота: 45276 е ЗАПАЗЕН за този проект. Заети: 45277 landing, 45278 combat,
45279 inventory/hero/spells, 45280/45281 party-up.

## Тестово състояние

След board 10–100 (слят в `develop`, всички модули са реализирани): **132 теста, 12 файла,
всички зелени, ~1.4 с**. По файлове: `skeleton` 3 (страница/контейнери/манифест), `config` 3
(client id, scope-ове, `redirectUri`), `auth` 15, `spotify` 14, `scenes` 12, `scene-grid` 6,
`player-panel` 7, `settings-panel` 9, `ambience-engine` 8, `ambience-panel` 5, `styles` 7
(статични проверки на `styles.css`: --tap ≥56px, reduced-motion, `[hidden]`, без светла тема),
`app` 17 (интеграция). Всеки таск носи своя
`tests/<модул>.test.js`. Web Audio се тества с фалшив `AudioContext` (записва създадените
възли и връзките им); DOM модулите — през `blankWindow()` и ръчен контейнер.

## Потребителски сцени (решение 06.12.2026)

Нищо автоматично: дашбордът НЕ търси плейлисти и не предлага нищо. Потребителят само (а) връзва
сцена с плейлист от библиотеката си или с пуснат линк и (б) добавя свои сцени от формата „Нова
сцена" в настройките (име + емоджи; id се генерира, `custom: true`, могат да се трият). Всичко се
пази в `dnd-synth.scenes` на устройството — без бекенд, без синхронизация между устройства
(съзнателно).
