# WebRadio – Claude Code kontekst

## Samarbejdsregler
- Spørg altid hvis der er tvivl om hvad brugeren mener, eller hvis opgaven kræver yderligere uddybning før den kan løses korrekt.
- **Sessionstart:** Kør altid `git fetch origin` + `git pull origin main` når projektet åbnes — brugeren arbejder på flere PC'er og de lokale filer kan være bagud.
- **Tiltale:** Michael er ene bruger/udvikler på dette projekt. Tiltal ham altid i **ental** (du/din/dig) — aldrig i flertal (I/jeres/jer). Der er ingen "team" eller "I" at referere til.

## Hvad er dette projekt
En webradio-app der afspiller live radiostreams via browser. Stationer organiseres i kategorier og synkroniseres i realtid via Firebase Firestore på tværs af alle enheder (også iPhone).

## Live miljø
- **App:** https://webradio-chi.vercel.app
- **GitHub:** https://github.com/michaelmarkmoeller-cmd/webradio
- **Firebase:** webradio-35985 (europe-west1, Firestore)
- **Deploy:** Automatisk via Vercel ved `git push origin main`

## Tech stack
- React 18 + Vite + TypeScript
- Tailwind CSS v3 — dark theme, accent: amber `#F5A623`, baggrund `#0F0F14`
- Zustand — global state (player, valgt kategori, isBuffering, lyttetimer, stationOrder)
- Firebase Firestore — real-time sync via `onSnapshot`
- @dnd-kit/core + @dnd-kit/sortable — drag & drop rækkefølge
- react-hot-toast — notifikationer
- @playwright/test — dev-dep til screenshot-generering af brugervejledning + automatiserede tests (`tests/`)

## Projektstruktur
```
api/
├── _lib/privateHost.ts          # Fælles SSRF-tjek (isPrivateHost) — `_`-præfiks = ikke en Vercel-funktion
├── artwork.ts                   # Vercel serverless — same-origin proxy for låseskærms-artwork (iOS-krav)
├── icy-meta.ts                  # Vercel serverless — læser ICY stream-metadata (sangtitel, genre)
└── now-playing.ts               # Vercel serverless — proxy til Bauer DK's nu-spiller-API (CORS kun radioplay.dk)
src/
├── components/
│   ├── Player.tsx               # Player (20vh) — Now Playing, lyttetimer, volume, ICY-metadata; tryk åbner NowPlayingSheet
│   ├── NowPlayingSheet.tsx      # Stor afspiller i fuld skærm — cover, nummer, station, betjening, stream-detaljer
│   ├── SleepTimerMenu.tsx       # Søvntimer-knap + menu (size 'sm' i baren, 'lg' i den store afspiller)
│   ├── SonosMenu.tsx            # Sonos-knap + rum-menu (size 'sm' i baren, 'lg' i den store afspiller)
│   ├── StationCard.tsx          # Stationskort — klik spiller, 2-sek stille-hold sletter, hold+bevæg åbner ReorderListModal
│   ├── StationGrid.tsx          # Grid + reorder-modal state (intet dnd-kit i selve gridet)
│   ├── ReorderListModal.tsx     # "Rediger rækkefølge"-liste — dnd-kit kun på håndtag-ikon pr. række
│   ├── CategoryFilter.tsx       # Kategoripiller inkl. Favoritter
│   ├── AddStationModal.tsx      # Modal til tilføjelse af station
│   ├── ImportExportModal.tsx    # Modal til import/eksport af stationer som JSON
│   └── DeleteConfirm.tsx        # Bekræftelsesdialog ved sletning
├── store/
│   └── useRadioStore.ts         # Zustand store — sortWithOrder(), reorderCategory(), lyttetimer, sleep timer
├── firebase/
│   ├── config.ts                # Firebase init + IndexedDB offline persistence
│   ├── stationsService.ts       # CRUD + onSnapshot + auto-seed + importStations
│   ├── favoritesService.ts      # subscribe + toggle favoritter per device-ID
│   └── stationOrderService.ts   # subscribe + save rækkefølge per device-ID
├── types/
│   └── index.ts                 # Station, Category, CATEGORIES
├── utils/
│   ├── platform.ts              # isIOS — UA-detection
│   ├── deviceId.ts              # UUID fra localStorage (favoritter + stationOrder)
│   ├── categoryColors.ts        # CATEGORY_COLORS — fælles farvekort for alle 9 kategorier
│   ├── nowPlaying.ts            # Nu spiller fra netværks-API'er (Iris, streamabc, Bauer) + cover
│   ├── coverLookup.ts           # Apple Music-cover-opslag (iTunes Search API) — se "Cover-opslag via Apple Music"
│   └── icyTitle.ts              # cleanIcyTitle(): stationsspecifik oprydning af ICY-titler (DR "/ ", ANR "TITEL-KUNSTNER", Radio Nord "Kunstner, Titel")
├── audio.ts                     # Lazy singleton Audio element
├── App.tsx                      # Subscriptions: stations, favorites, stationOrder + device disconnect
└── main.tsx
public/
└── guide/                       # Brugervejledning — HTML + screenshots, serveres på /guide/
```

## Audio-arkitektur
`src/audio.ts` eksporterer `getOrCreateAudio()` — opretter `new Audio()` første gang den kaldes (inde i et klik-event). Dette er påkrævet på iOS Safari, som blokerer audio oprettet uden for et user gesture. Alle audio-handlinger (`play`, `pause`, `src`, `volume`) styres direkte fra Zustand-actions — ingen `useEffect`.

**MediaSession API** er implementeret i `useRadioStore.ts`:
- Registrerer WebRadio i OS'et ved første afspilning (lock screen, medietaster, headset-knapper)
- Stationsnavn og logo vises i OS-mediekontroller
- `navigator.mediaSession.setActionHandler` for play/pause/stop **og `previoustrack`/`nexttrack`** (08-10-2026) → `playAdjacent(-1/1)`: låseskærm, CarPlay og headset skifter station i den aktuelle stations egen kategori (se "Stor afspiller")
- `artwork` sættes med eksplicitte sizes: stationslogo (256×256) + app-ikoner (192×192, 512×512)
- **Sangtitel + albumcover på låseskærm/CarPlay** (23-09-2026): `Player.tsx` kalder `setMediaSessionTrack(stationId, title, cover)` når metadata ændres (både netværks-API og ICY). `syncMediaSession` bruger det kun hvis `stationId` matcher aktuel station: `title` = "Kunstner - Titel", `artist` = stationsnavn, albumcover forrest i `artwork`. Uden titel: `title` = stationsnavn, `artist` = "WebRadio" som før. Rører kun metadata — play/pause/action handlers er uændrede. Opdateres ikke før MediaSession er initialiseret (første afspilning)
- **Artwork leveres fra eget domæne via `/api/artwork?url=`** (rettet 23-09-2026): iOS viste app-ikonet på låseskærmen i stedet for albumcoveret, selvom Apple Music-billederne har CORS `*`. `artworkSrc()` i `useRadioStore.ts` sender alle eksterne cover-/logo-URL'er gennem `api/artwork.ts` (kun https, SSRF-tjek via `api/_lib/privateHost.ts` pr. redirect-hop, kun `image/*`, max 2 MB, `Cache-Control` 1 døgn/7 dage). App-ikonerne (192/512) tilføjes **kun** når hverken cover eller logo findes — ellers kunne OS'et vælge det større 512×512-ikon frem for et mindre cover (Bauer 320) eller logo (256). `api/*.ts` kører som ESM (`""type"": ""module""`) → relative imports skal have `.js`-endelse

**Sidst afspillede station**: `playStation()` gemmer stationens Firestore-ID i `localStorage` (`webradio_last_station_id`). `setStations()` gendanner ved første load (når `currentStation === null`): sætter stationen som `currentStation` i pauset tilstand og navigerer til dens kategori.

**Resume-adfærd**: Ved pause → resume sættes `audio.src` igen i stedet for blot `audio.play()`. Live streams kan ikke buffere, så reconnect starter fra det aktuelle live-tidspunkt og undgår at en anden app overtager lyden. `togglePlay()` kalder desuden `a.pause()` eksplicit lige før `a.src`-nulstillingen (tilføjet 14-07-2026, BUG-15), så en evt. halvdød/stale forbindelse fra et tidligere mislykket resume-forsøg ikke kan give hakkende/skrattende lyd ved næste genstart. Samme reconnect-logik gælder `playStation()` ved genklik på en pauseret station (ikke kun ved stationsskift) — se `reconnect ... || !wasPlaying`-tjekket i `useRadioStore.ts`.

**PLAY på låst skærm efter pause kan fejle stille (BUG-15 — historik: accepteret 14-07-2026, genåbnet 23-09-2026, **løst 24-09-2026 med lydløs pause ovenfor**; afsnittet beskriver den oprindelige fejl uden lydløs pause, og `_shouldResume`-mekanismen gælder stadig)**: Trykker man PLAY på låseskærmens medie-widget, mens telefonen er låst/baggrundslagt, strupper iOS baggrunds-netværksadgangen ofte så hårdt, at `a.play()`s promise hverken opfyldes eller afvises — efter ca. 5 sek. viser iOS selv "Afspiller ikke" og fjerner widget'en helt, uden at WebRadios egen fejl-håndtering nogensinde nåede at reagere. Går man derefter selv ind i appen, opdager `visibilitychange`-reconcileren uoverensstemmelsen og arm'er `_shouldResume` (se nedenfor) — næste tryk hvor som helst i appen genoptager typisk automatisk. Samme mønster kan opstå ved almindeligt app-skift/Safari-navigation (ikke kun låseskærm). Se `BUGS.md` (BUG-15) for fuld reproduktion og analyse — kun symptomet "hakkende lyd ved efterfølgende manuelt gentryk" er rettet (se ovenfor), selve "ingen lyd første gang" er accepteret, samme grundårsag som BUG-14.

**Pause fade-out**: `togglePlay()` fader volume til 0 over 80ms (8 trin × 10ms) inden `audio.pause()` — eliminerer det waveform-klik der opstår ved abrupt afskæring (kun pc — på iOS er volume read-only, se lydløs pause).

**Lydløs pause på iOS (23-09-2026, BUG-15 genåbnet)**: Pause på iOS stopper **ikke** afspilningen — `pauseAudio(isIOS)` skifter audio-elementet til en lokal stilhedsløkke (`getSilentLoopUrl()` i `audio.ts`: 2 sek. WAV-blob med ±1 LSB støj ≈ −90 dBFS, `loop = true`). iOS ser afspilning og holder siden vågen og WebRadio på låseskærmen; UI og MediaSession viser pause. PLAY (app, låseskærm, headset-knap) kobler radiostreamen på igen — virker, fordi siden stadig er vågen. Intet dataforbrug under pausen. Formål: stoppes afspilningen, lægger iOS siden i dvale 10-15 sek. efter skærmen slukker, og et PLAY fra låseskærmen kan så ikke nå at koble på igen (widget'en forsvinder). **`a.muted = true` virker IKKE** (første forsøg, commit `06accb1`): iOS behandlede den slået-fra stream som stoppet — WebRadio forsvandt fra låseskærmen med det samme, og Spotifys gamle cover blev vist kort. Stoppes rigtigt efter `SILENT_PAUSE_VISIBLE_MS` (20 sek.) mens appen er synlig, ellers efter `SILENT_PAUSE_MAX_MS` (30 min., Michaels valg 23-09-2026 — var 5 min.) fra pausen — `armSilentPauseTimer()` genberegnes ved hvert `visibilitychange`. `endSilentPause()` = rigtigt stop, `clearSilentPause()` = afslut uden at røre afspilningen (før reconnect). `stopPlayback()` (søvntimer, Sonos-cast) stopper altid rigtigt. `play`-lytteren og `visibilitychange`-reconcileren ignorerer stilhedsløkken, så UI ikke viser "spiller". Ingen tone (modsat den fjernede 18 Hz-keepalive) og intet dataforbrug; lidt strøm i højst 30 min. `onWaiting` ignoreres under lydløs pause (løkken viste ellers "Forbinder"). Pc uændret. **Bekræftet på iPhone 23-09-2026:** pause på låseskærm → vent → PLAY virker (TC-17-16), pause i appen → lås → PLAY virker (TC-17-17).

**AirPods/headset og lydløs pause (løst 24-09-2026, iPhone 17 Pro Max, iOS 27.0, fundet via en midlertidig diagnose-log — nu fjernet)**: Ved AirPods ud sender iOS `ms:pause` → appen starter stilhedsløkken → **iOS stopper selv løkken 0,1-1 sek. senere** (enten `play()` afvist med `AbortError` eller en `pause`-hændelse efter start) — Apples regel om, at lyd ikke må fortsætte i højttaleren. `onLoopKilled()` genstarter løkken **én gang** efter 1,5 sek. (lykkes både synligt og med låst skærm); pause-hændelse + afvist `play()` fra samme stop samles via `silentPause.retry` (`'pending'`/`'done'`). `pause`-lytteren ved at det er iOS, fordi vores egne pauser af løkken altid rydder `silentPause` først. Mens løkken kører, ser iOS appen som *spillende*, så **headsettets afspil/pause-knap sender `ms:pause`** — den tolkes som PLAY under lydløs pause, undtagen de første 3 sek. efter pausen (iOS sender selv en ekstra `ms:pause` 0,5-1 sek. efter AirPods ud). **Accepterede begrænsninger:** ingen automatisk genstart ved AirPods ind (iOS sender ingen play), AirPods' "ding" udebliver mens løkken kører, og løkken kører uhørligt i højttaleren i højst 30 min. **Fravalgt:** at starte løkken når iOS pauser streamen *uden* `ms:pause` (kan være Spotify/opkald — ville stjæle lyden). **Fejlet forsøg:** et ekstra "bridge"-audio-element med stilhedsløkken (låst op lydløst i første klik) overtog iOS' Now Playing-tilknytning — widget'en forsvandt/viste forkert status. Brug aldrig mere end ét audio-element på iOS. **`devicechange` fyrer slet ikke på iOS** — `App.tsx`'s frakoblings-handler og `pauseForDisconnect()` virker kun på andre platforme (beholdt).

**iOS audio session keepalive — fjernet 14-07-2026**: Der var tidligere et separat `<audio>`-element (`src/audio.ts`, `startKeepalive()`/`stopKeepalive()`) der loopede en næsten-lydløs 18 Hz-tone for at forhindre iOS i at deaktivere audio-sessionen når streamen var pauset (så WebRadio blev stående som "Now Playing" på låseskærmen). Fjernet efter Michaels beslutning 14-07-2026: tonen kunne blive hørbar som brummen på tilsluttede subwoofere (fx Sonos hjemmebiograf-grupper), og holdt desuden telefonen unødigt aktiv/strømforbrugende selv under en pause. **Kendt konsekvens:** WebRadio kan nu forsvinde fra låseskærmen, efter streamen har været pauset et stykke tid og telefonen baggrundslægges — dette var en bevidst accepteret platformsbegrænsning — **afløst 23-24-09-2026 af lydløs pause** (stilhedsløkke uden tone), se ovenfor. Se `BUGS.md` (BUG-14) for hele forløbet (tidsbegrænset variant blev forsøgt først, derefter droppet helt).

**Device disconnect → pause**: `devicechange`-eventet i `App.tsx` pauser streamen øjeblikkeligt ved frakobling (CarPlay, AirPods, Bluetooth) via `pauseForDisconnect()` — altid et rigtigt stop, aldrig lydløs pause (23-09-2026). ⚠️ Diagnose-loggen viste 23-09-2026, at `devicechange` **ikke fyrer på iOS** — på iPhone er det iOS' egen `ms:pause` ved AirPods ud, der pauser. Fordi `devicechange` fyrer for enhver ændring i enhedslisten (inklusive **tilføjelser**, fx at tilslutte kabelhovedtelefoner mens en Bluetooth-højtaler forbliver tilsluttet), tæller handleren enheder via `navigator.mediaDevices.enumerateDevices()` før/efter hvert event (rettet 14-07-2026, BUG-06) — kun et **fald** i antal udløser pause-grenen, en stigning rører ikke afspilningen. `wasPlayingAtDisconnect` gemmes ved frakobling — auto-resume ved reconnect inden **10 sekunder** sker kun hvis APPEN selv pausede (ikke hvis brugeren manuelt pausede inden frakobling). Forhindrer at musik uventet starter ved tilfældig enhedsændring.

**AirPods ear detection**: `useRadioStore.ts` lytter på `pause`-eventet på audio-elementet. Når iOS pauser via ear detection (ikke via vores egen kode), opdateres UI til pauset. `play`-eventet håndterer iOS auto-resume. Guard: `togglePlay()` og `playStation()` sætter begge `isPlaying:false` inden `a.pause()` → interne pauser ignoreres af listeneren.
- **Tab-skift / baggrundsapp**: `pause`-event fyrer på iOS FØR `visibilityState` skifter til `hidden`. Løsning: tjek `visibilityState` igen efter 300ms; er siden stadig skjult springes state-opdatering over. `visibilitychange`-listener reconciler i begge retninger ved retur: `isPlaying:true + a.paused` → sæt `isPlaying:false` + arm `_shouldResume`-flag (se nedenfor); `isPlaying:false + !a.paused` → opdater til spillende (falsk positiv pause).
- **iOS inter-app audio interruption (`_shouldResume`)**: Alle PWA'er på iPhone deler WebKits underliggende procesmodel. Når en anden PWA force-lukkes (swipe-up), kan iOS afbryde WebRadios audio-session. `visibilitychange` og `touchstart` er **ikke** gyldige iOS user-gestures for `audio.play()` — `click` er. Løsning: når `visibilitychange` opdager `isPlaying:true + a.paused`, sættes `_shouldResume = true` (nulstilles altid ved starten af hvert synligt visibilitychange). En permanent `click`-lytter i bubble-fasen tjekker flaget — fires EFTER element-handlere (togglePlay, playStation), så den kun genoptager hvis de ikke allerede har gjort det. Første tap på hvad som helst i appen (stationskort, kategorifil­ter, player-bar) genoptager musikken. Nul-tap auto-resume er ikke muligt på iOS PWA — Apple kræver eksplicit bruger-gesture.
- **Brugervejledning**: linket i headeren åbner guiden som in-app iframe-modal (ikke ny tab). Ny tab ville tilføje WebRadio til back-historikken i den nye tab → brugeren lander på en frisk instans ved at trykke tilbage → to parallelle streams. App.tsx modal-header har "Luk ✕"-knap som lukker modalen; guide-HTML sender ingen `postMessage` mere (den sticky nav er fjernet), og den tilsvarende (uopnåelige) `postMessage`-lytter i `App.tsx` er fjernet som dead code (14-07-2026, BUG-11).

**CarPlay**: WebRadio vises i CarPlays "Now Playing"-skærm via MediaSession API (stationsnavn, logo, play/pause via rat). Fuld CarPlay-integration (app-ikon på CarPlay-hjemskærm) kræver en native iOS-app og Apples CarPlay-entitlement — ikke muligt for en web-app.

## Firestore collections
- `stations` — felter: `name`, `streamUrl`, `category`, `createdAt`, `logoUrl`, `bitrate`, `country`
  - `sortOrder` felt eksisterer på gamle docs men ignoreres (erstattet af per-device order)
- `favorites/{deviceId}` — felter: `stationIds: string[]`
- `stationOrders/{deviceId}` — felter: `{ [category]: string[] }` — ordnet liste af station-IDs per kategori
- Regler: `allow read, write: if true` (permanent, ingen udløbsdato) på `/{document=**}`
- Auto-seed: 9 stationer indsættes automatisk hvis databasen er tom
- **83 stationer** i databasen pr. 23-09-2026 — alle har logoer
- **Offline persistence**: aktiveret via `initializeFirestore` + `persistentLocalCache()` i `config.ts` — stationer caches i IndexedDB, appen loader øjeblikkeligt ved genstart

## Kategorier (9)
`70's` | `80's` | `90's` | `Dance` | `Dansk` | `Italo` | `Jul` | `Pop` | `Rock`

Kategorifarver — defineres **ét sted** i `src/utils/categoryColors.ts` og importeres af alle komponenter:
- 70's: `#A78BFA` (lys lilla)
- 80's: `#F5A623` (amber)
- 90's: `#E8679A` (pink)
- Dance: `#22D3EE` (cyan)
- Dansk: `#4ADE80` (grøn)
- Italo: `#F97316` (orange)
- Jul: `#E8262A` (rød)
- Pop: `#6EC6F5` (lyseblå)
- Rock: `#A855F7` (lilla)

⚠️ Når der tilføjes en ny kategori, opdateres **kun** `src/utils/categoryColors.ts`.

## UX-regler
- **Klik** på stationskort → starter afspilning øjeblikkeligt
- **Hold i 2 sek** på stationskort → slet-dialog vises (ingen slet-ikon på kortet)
- **Hold + bevæg** (>8px) i kategori-visning → åbner "rediger rækkefølge"-listen (`ReorderListModal`); selve trækket i den liste sker via et lille håndtag-ikon pr. række
- Play/pause styres kun fra player-baren nederst — eller fra den store afspiller, der åbnes ved tryk på player-baren (se "Stor afspiller")
- Player viser gul "Forbinder"-indikator mens stream buffererer, rød "Live" + lyttetimer når den spiller
- Stationsnavne bruger dynamisk skriftstørrelse med `line-clamp-2` sikkerhedsnet: ≤12 tegn → `text-sm`, ≤15 → `text-xs`, ≤22 → `text-[11px]`, længere → `text-[10px]`
- **Stationskort-navnehøjde**: `min-h-[35px]` (fast px, ikke em) sikrer at alle kort i samme række har ens højde uanset navnelængde
- Stationer vises i device-specifik rækkefølge (drag & drop), fallback til alfabetisk
- Nye radiokanaler tilføjes altid med højeste tilgængelige bitrate — og med logoet gemt lokalt i `public/logos/` (se "Logoer")
- **`pointer-events: none`** på tekst-container i StationCard — forhindrer iOS 16+ "Kopier/Oversæt/Læs op" callout ved long-press
- **Stationskort-logo**: badge `w-11 h-11` absolut positioneret `top-2 left-4`, `rounded-lg`, `bg-black/30`, `object-contain` — kvadratisk thumbnail øverst til venstre. Navn-div: `ml-14` når logo er til stede (giver plads til badge), `pr-7` (giver plads til hjerte-knap)
- **Stationskort-flag**: ISO 3166-1 alpha-2 kode i `country`-feltet → flag fra `flagcdn.com/w40/{code}.png`, vises inline i **kategorirækken** til højre for kategoriteksten (`w-[18px] rounded-sm shrink-0`)
- **Stationskort-equalizer**: live bars inline i bitraterækken efter bitrate-tekst (`h-3`, `w-0.5` bars)
- **Stationskort-padding**: `pt-2 pb-2` (8px top/bund) — minimalt for kompakt kortlayout
- **Stationskort-bitrate**: vises på egen linje under kategori-badge

## Lyttetimer
Vises i Player row 1 ved siden af "Live"-status (rød farve, tabular-nums):
- Format `MM:SS` når elapsed < 1 time
- Format `TT:MM:SS` når elapsed ≥ 1 time
- Tæller kun aktiv lyttetid (`listenAccumulatedMs` + `listenStartedAt` i store)
- Pauser præcis med lyden, nulstilles ved stationsskift (ikke ved pause/resume)
- `formatListenTime(sec)` funktion i `Player.tsx`

## Drag & drop rækkefølge
**Omlagt 14-07-2026 (BUG-01)** — whole-card dnd-kit-drag direkte i gridet virkede aldrig reelt (en dupliceret `onPointerDown` overskrev dnd-kit's egen listener, se `BUGS.md`). Erstattet af en dedikeret "rediger rækkefølge"-liste:
- **Kun aktiv** i kategori-specifik visning (ikke "Alle" eller "Favoritter")
- **Grid-visning**: intet dnd-kit på selve stationskortet længere. Klik = afspil. Holder man kortet **stille** i `LONG_PRESS_MS` (2000ms) = slet-dialog. Holder man og **bevæger** musen/fingeren mere end `REORDER_MOVE_THRESHOLD_PX` (8px) — mens pointeren stadig er nede — annulleres slet-timeren, og `ReorderListModal` åbnes i stedet (`StationCard.tsx`: `handlePointerMove` + `onRequestReorder`)
- **Scroll vs. reorder (BUG-17, rettet 22-07-2026)**: bevægelse tolkes kun som reorder-drag-hensigt, hvis pointeren først har ligget stille i `REORDER_ARM_DELAY_MS` (300ms) — ellers kolliderede gestussen med et almindeligt scroll-swipe i en lang kategori-liste (finger ned på et kort, træk op/ned) og åbnede fejlagtigt reorder-listen med det samme. Bevæger pointeren sig før de 300ms er gået, annulleres holdet helt (`endPress()`), og browseren scroller uforstyrret; er de 300ms gået, åbnes reorder-listen som hidtil ved bevægelse over tærsklen
- **`ReorderListModal.tsx`**: fuldskærms liste-modal for den valgte kategori. Kun et lille håndtag-ikon (⋮⋮) pr. række bærer dnd-kit's `{...listeners}` — `PointerSensor` med `activationConstraint: { distance: 4 }`, `verticalListSortingStrategy`. Ingen tvetydighed med klik/slet, da denne visning ikke har nogen af de gestures at forveksle med
- `reorderCategory(category, orderedIds)` i store: optimistisk update + async Firestore write, guardet af et sekvensnummer pr. kategori (`reorderSeq`, tilføjet 14-07-2026, BUG-08) — forhindrer at et langsomt fejlende ældre kald kan overskrive et nyere, allerede gemt resultat
- Rækkefølge gemmes i `stationOrders/{deviceId}` — påvirker ikke andre enheder
- Nye stationer (ikke i saved order) vises sidst, alfabetisk

## Player (20vh)
På **desktop** (ikke-iOS): tre rækker fordelt med `justify-between`:
1. **Now Playing** (venstre) + sleep timer + Live-status + lyttetimer (højre)
2. **Volume-slider** med speaker-ikoner
3. **Logo** (48×48, afrundet) + stationsinfo + play-knap i kategoriens farve

På **iOS** (isIOS === true): volume-slideren skjules (iOS WebKit gør `audio.volume` read-only). Player bruger `gap-3 py-4` i stedet for fast `h-[20vh]`.

Stationsinfo viser: stationsnavn, kategori-badge (i kategoriens farve), bitrate på egen linje, sangtitel (ICY) og genre (ICY).

## Stor afspiller (NowPlayingSheet, tilføjet 24-09-2026 — prototype godkendt af Michael)
Tryk hvor som helst på player-baren — **undtagen** knapper, slider og menuer (`handleBarClick` i `Player.tsx` springer over hvis `closest('button, input, a')`) — åbner `NowPlayingSheet.tsx` i fuld skærm (glider op, 280ms). Afspilningen påvirkes aldrig af at åbne/lukke den.
- **Indhold (oppefra):** ⌄-luk + "Now Playing" + favorit-hjerte → stort billede (albumcover hvis det findes, ellers stationslogo) → nummer (titel stort, kunstner under — `"Kunstner - Titel"` splittes på første ` - `; uden titel vises stationsnavnet) → stationsrække (lille logo *kun* når albumcoveret står stort, navn, kategori-badge, flag, Live/Forbinder/Pause + lyttetid) → søvntimer / stor play-pause / Sonos → volumen (kun ikke-iOS) → Stream-boks (bitrate, format, land, genre, "nu spiller"-kilde, stream-URL)
- **Forrige/næste station (« og », 08-10-2026, bekræftet på iPhone):** på hver side af play/pause i betjeningsrækken (søvntimer · « · play · » · Sonos). Samme farve/glød som play/pause, 64 px mod 80 px (20 % mindre); rækken har `-mx-3`, så fem knapper også er der plads til på 360–375 px skærme. `playAdjacent(dir)` i `useRadioStore.ts`: finder `stations.filter(category === aktuelle stations kategori)` (allerede i enhedens egen rækkefølge via `sortWithOrder`), wrap-around i begge ender, kalder `playStation()` (starter også en pauset station). Følger **stationens egen** kategori — ikke den valgte visning ("Alle"/"Favoritter"). Kategori med kun én station: ingen handling. MediaSession `previoustrack`/`nexttrack` bruger samme funktion
- **Kilde-tekst under "Now Playing" (08-10-2026):** når der vises et albumcover, står "Cover fra <kilde>" lige under titlen (samme størrelse/farve, ikke versaler). Kilden ligger i `NowPlayingCover.source`: `Apple Music` (eget opslag), `Loverad/Iris`, `streamabc`, `Bauer/Radioplay` (sat i `fetchNowPlaying`). Intet cover (stationslogo) = ingen tekst. Kun i den store afspiller, ikke i player-baren
- **Luk:** tryk på albumcover eller stationslogo (Michaels krav), ⌄-pilen, swipe ned > 110 px (kun når indholdet er scrollet helt op) eller Escape
- **Data:** metadata-hentningen ligger fortsat **kun** i `Player.tsx` — sheet'et får `trackTitle`, `genre`, `cover`, `metaSource` og `listenTime` som props (ingen dobbelt polling). `metaSource`: netværks-API (Loverad/Iris, streamabc, Bauer/Radioplay) via `getNowPlayingSource`, ellers `icySupported`-state (spejler `icySupportedRef`) → "ICY (streamen)" / "Ingen" / "—" før første svar
- **Format** gættes ud fra stream-URL'en (`streamFormat()`: HLS/AAC/MP3/Ogg) — mange streams har ingen endelse → "—". **Land** via `Intl.DisplayNames(['da'])`
- Renderes som **søskende** til player-baren (fragment), ikke som barn — ellers ville klik i sheet'et boble op til `handleBarClick` og genåbne det ved lukning
- Låser `document.documentElement.style.overflow` mens det er åbent. Fast `pt-12` på iOS (statuslinje i PWA, `viewport-fit=cover` er ikke sat)
- **I mål 24-09-2026:** TC-18-01..18 automatiseret i `tests/tc-18.spec.ts` (alle grønne), TC-18-19 (iPhone-PWA, manuel) bekræftet af Michael 07-10-2026. Brugervejledningen kapitel 4 "Den store afspiller" (screenshots `15-player-bar.png`, `16-now-playing.png`, `17-now-playing-details.png`)

## Søvntimer
`setSleepTimer(minutes)` i `useRadioStore.ts` — bruger `setTimeout` med præcis resterende tid (ikke polling med `setInterval`). Annulleres ved `clearTimeout` når timeren slukkes eller genstartes. Knap + menu ligger i `SleepTimerMenu.tsx` (bruges af både player-baren og den store afspiller). Viser nedtæller via `Math.ceil(remaining / 60_000)` — ingen `Math.max(1,...)` så værdien kan nå 0 inden timeren udløser.

## Brugervejledning
Hostes på `/guide/` (statisk HTML + screenshots i `public/guide/`). Redigeres direkte i `public/guide/index.html` — 15 kapitler (kapitel 4 "Den store afspiller" indsat 24-09-2026, resten renummereret; 08-10-2026 udvidet med « »-knapperne og cover-kilde-teksten — kun tekst, screenshots 16/17 viser endnu ikke « » og kilde-linjen), ét `.page`-div pr. print-side (A4), TOC med manuelt vedligeholdte sidetal.

**Bemærk (rettet 13-07-2026):** `take-screenshots.mjs`, `guide-assets/` og `export-guide-pdf.mjs` — som tidligere var beskrevet her — findes IKKE i repoet og har aldrig været committet. Der er ingen PDF-eksport-pipeline i praksis. Sådan opdateres guiden reelt:
1. Redigér `public/guide/index.html` direkte for tekstændringer
2. Nye screenshots tages ad-hoc med et lille Playwright-script (se `capture-sonos-screenshot.mjs` som eksempel — navigerer til produktions-URL'en, interagerer med UI'et, gemmer PNG direkte i `public/guide/`)
3. Ved indsættelse af et nyt kapitel: opdatér TOC-sidetal ved at rendere filen lokalt og tælle `.page`-divs (`document.querySelectorAll('.page')`) — sidetal følger simpel akkumulering (= nummeret på `.page`-div'en), men lange kapitler spilder over ved print (24-09-2026: 12 `.page`-sider → 21 printede A4-sider i Chromium; før kapitel 4: 19) — TOC følger bevidst `.page`-nummeret, verificér visuelt efter ændringer. Krydshenvisninger ("se kapitel N") skal rettes med ved renummerering
Bog-ikonet i app-headeren (`App.tsx`) åbner guiden som iframe-modal. Modalen lukkes med "Luk ✕" i App.tsx-headeren (ikke en knap i guide-HTML'en). Guide-HTML har ingen sticky nav. Guide bruger "Michaels WebRadio"-branding med regnbue-gradient på "Michaels" (identisk med App.tsx). Guide er responsiv (max-width: 820px → `width: 100%`).

## ICY stream-metadata
`api/icy-meta.ts` — Vercel serverless funktion:
- Forbinder til stream-URL med `Icy-MetaData: 1` header
- Læser `icy-metaint` bytes + metadata-blok → parser `StreamTitle` og `icy-genre` header
- Returnerer `{ title, genre }` — `null` hvis streamen ikke understøtter ICY
- **58 ud af 80 stationer** understøtter ICY metadata (DR, SomaFM, RadioMonster, Rock Antenne, 538, laut.fm m.fl.) — verificeret 23-09-2026 mod produktions-endpointet, *før* stations-oprydningen samme dag (se "Stations-oprydning 23-09-2026" nedenfor) — tallet er ikke genmålt for de nu 82 stationer
- **Hvorfor de resterende stationer ikke viser sangtitel (endeligt afklaret 23-09-2026 — erstatter både "blokering"- og "undici-parser"-forklaringen):** streamabc/QuantumCast-stationerne (80s80s-, radio SAW-, 90s90s-, Radio BOB!-familien, bigFM Dance, Sunshine Live, Klassik Radio Christmas) sender **kun stationsnavnet** som `StreamTitle` (fx `'radio SAW Simulcast'`) efterfulgt af tomme metadata-blokke — aldrig en sangtitel. Undici/`fetch` kan godt nok ikke parse deres statuslinje (`Missing expected CR after response line`; Node `https` med `insecureHTTPParser: true` kan), men en parser-fix ville kun give stationsnavnet som "sangtitel" — derfor **ikke** implementeret. Deres rigtige nu-spiller-info kommer fra netværkernes egne API'er (fx viser 80s80s.de "Roxy Music – Avalon"), ikke fra streamen. Bauer DK-stationerne (NOVA, Pop FM, The Voice, Radio 100, Radio Soft, Danske 80'er Hits) og RauteMusik sender slet ingen `StreamTitle`. DR P3 sender programbeskrivelse i stedet for sang. Løst for 21 stationer 23-09-2026 via netværks-API'er (13 streamabc + 8 Bauer DK) — se "Nu spiller fra netværks-API" nedenfor
- **Hentefrekvens (ændret 09-10-2026, `Player.tsx`):** selvplanlagt løkke i stedet for fast `setInterval`. **ICY: hvert 10. sek.** (`ICY_POLL_MS`). **Iris/Bauer: lige efter nummerets slutning** — `fetchNowPlaying` returnerer `endMs` (Iris: `airtime + duration`; Bauer: `EventFinish`), næste hentning om `endMs − nu + 2 sek.` (min 3, maks 30 sek.); sluttid overskredet (API ikke opdateret) → 5 sek., mangler sluttid → 10 sek. **Hentning straks ved `visibilitychange` → synlig** (timere kan have stået stille på iPhone). **Tom ICY-blok (`title: null`) beholder gammel titel+cover** i `EMPTY_ICY_KEEP_POLLS` (6 ≈ 60 sek.) og rydder så; genren (fra header) opdateres altid. `api/now-playing.ts` cache sænket `s-maxage=15,swr=15` → `5/5` (Vercel viser ikke s-maxage til klienten — adfærd måles: HIT→STALE efter ~5 sek.). Før: 30 sek. poll + Bauer-cache 15+15 sek. = op til ca. et minut forsinkelse
- Alle fejlgrene (ikke-OK svar, ugyldig/for stor `icy-metaint`, for kort buffer, uventet exception) returnerer eksplicit `icySupported: false` (rettet 14-07-2026, BUG-09) — forhindrer at `Player.tsx` fejlagtigt bliver ved med at polle en station, hvis stream reelt ikke leverer brugbar ICY-metadata
- `isPrivateHost`-tjekket resolver hostnavnet via `dns.promises.lookup()` og validerer den faktiske IP (ikke kun hostname-strengen) — lukker SSRF-bypass via decimal/oktal/hex-encodede loopback-/private-adresser samt IPv4-mappede IPv6-adresser (rettet 14-07-2026, BUG-07)
- `Player.tsx` rydder `meta`-state (sangtitel/genre) ubetinget ved hvert stations-/afspilningsskift (rettet 14-07-2026, BUG-16) — forhindrer at en tidligere stations sangtitel bliver stående, når man skifter til en station uden ICY-understøttelse

## Nu spiller fra netværks-API (tilføjet 23-09-2026)
`src/utils/nowPlaying.ts` — for stationer hvis stream ikke sender en brugbar ICY-titel (kun stationsnavn, eller slet ingen) henter `Player.tsx` i stedet "Kunstner - Titel" direkte fra netværkets eget API (ingen nøgle; Iris/streamabc har CORS `*` og kaldes direkte fra browseren, Bauer går via proxy). `/api/icy-meta` kaldes slet ikke for disse stationer.
- Kilden udledes af stream-URL'ens **host + første path-segment (mount)** — en station der genoprettes med samme URL får automatisk sangtitel igen. Ingen Firestore-felt
- **Loverad/Iris** (`<base>/flow.json?station=<id>&offset=1&count=1`): 80s80s (`web`=62, `mix`=558, `maxis`=596, `summerhits`=569, `italohits`=283, `italodiscomix`=834), 90s90s (`pop`=141, `eurodance`=188), Radio BOB! (`bob-national`=69, `bob-classicrock`=16), Sunshine Live (`live`=3 — ID fra `station_id` i sidens embedded stream-liste, ikke `data-channel`), bigFM (`asw.api.iris.radiorepo.io/v2/playlist`, `dance`=57). Kanal-ID'er står som `data-channel` på netværkets forside
- **Bauer Media DK / Radioplay** via `/api/now-playing?station=<kode>` (`api/now-playing.ts`): proxy til `listenapi.planetradio.co.uk/api9.2/nowplaying/<kode>`, fordi Bauers CORS kun tillader radioplay.dk. Kun fast host + kode valideret mod `/^[a-z0-9]{2,5}$/` (ingen SSRF). Bauer returnerer dansk lokaltid uden tidszone → proxyen konverterer `EventFinish` til ISO. Delt edge-cache 15 sek. Host `live-bauerdk.sharp-stream.com`, mount → kode: `nova_dk_mp3`=nov, `popfm_dk_mp3`=pop, `popfm80.mp3`=pf8, `thevoice_dk_mp3`=the, `radio100_dk_mp3`=rhu, `radiosoft_dk_mp3`=dso, `DK_HQ_RP05.aac`=deh, `DK_HQ_RP04.aac`=eih. Alle koder: `listenapi.planetradio.co.uk/api9.2/stations/DK`
- **streamabc metadata** (`api.streamabc.net/metadata/channel/<key>.json`): Klassik Radio Christmas (`klassikr-christmas`) — `song`/`artist` kan indeholde `;`-dublet, første del bruges
- Nummer der sluttede for mere end 2 min siden vises ikke (nyheder/reklamer mellem numre). API-fejl → ingen titel, ingen toast
- **Albumcover** (tilføjet 23-09-2026): `fetchNowPlaying` returnerer også `cover: { src, sizes }` — Iris `cover_art_url_xl` (Apple Music 600×600, fallback `_l` 225×225), Bauer `ImageUrl` (320×320, via proxyen), Klassik `cover` (falder selv tilbage til kanalens logo). Kun `https://`-billeder. `Player.tsx` viser coveret i stedet for stationslogoet; `onError` → logoet igen (`brokenCover`)
- **Ikke dækket:** radio SAW-familien (kun STOMP-websocket for hovedkanalen — fravalgt), RauteMusik Club/House (streamen sender tom `StreamTitle` — også efter den 15 sek. preroll-reklame, der indsættes ved hver tilkobling — og `api.rautemusik.fm` kræver API-nøgle; undersøgt 23-09-2026, opgivet)
- Ny station på et af netværkene: tilføj mount→ID i `nowPlaying.ts`. API'erne er uofficielle og kan ændre sig

## Cover-opslag via Apple Music (tilføjet 08-10-2026)
ICY sender kun tekst — aldrig billeder. `src/utils/coverLookup.ts` → `lookupAppleCover(track, signal)` slår "Kunstner - Titel" op i iTunes Search API (`itunes.apple.com/search?entity=song`, ingen nøgle, CORS `*`, kaldes direkte fra browseren) og returnerer `{ src, sizes: '600x600', source: 'Apple Music' }` (`artworkUrl100` opskaleret til 600×600). Kaldt fra `Player.tsx`:
- **ICY-stationer:** titel vises med det samme, cover slås op bagefter og sættes hvis `meta.title` stadig er den samme. Samme nummer ved næste 30-sek.-poll beholder coveret (ingen flimren)
- **Iris-stationer (80s80s, 90s90s, Radio BOB!, Sunshine Live, bigFM) og Bauer DK (NOVA, Pop FM, Pop FM 80'er, The Voice, Radio 100, Radio Soft, Danske 80'er Hits, 80's Hits): eget opslag har forrang** over netværkets cover (de peger ofte på en opsamling, fx Iris: Gazebo → "The Collection"); netværkets cover bruges kun hvis opslaget intet finder. Bauer fik forrang 08-10-2026 efter Michaels valg. **streamabc (Klassik Radio Christmas) beholder eget cover** — Apple er kun fallback når det intet har
- **Apples butikker (`country=`):** Danmark (`dk`) søges først, derefter USA (`us`) — kun hvis `dk` ikke gav et brugbart cover. Nogle numre findes kun i den danske butik (Alphabeat - Fascination, ANR 08-10-2026)
- **Resultatet caches i hukommelsen** pr. kunstner+titel (også "intet match"); netværksfejl cachees ikke
- **Rangordning:** først **hovedkunstner-match** (radioens kunstner ER Apples kunstner, evt. med stavefejl — +100; en udgivelse hvor kunstneren kun er *gæst* i titlen, fx Pentatonix "Jolene (feat. Dolly Parton)" EP, er kun reserve), derefter single/EP (`… - Single`/`- EP`) > album > opsamling; eksakt kunstnernavn er tiebreaker. `ultimate` tæller som opsamling ("Ultimate Dolly Parton"). Alle valg bestemmes af `score()`. **Opsamling** = navn med `hits|best of|greatest|collection|…`, `collectionArtistName === 'Various Artists'`, genre `Soundtrack` eller `motion picture|soundtrack|music from|…` (Billy Ocean "Love Really Hurts…" gav først soundtracket *Filth*). Blandt opsamlinger vinder kunstnerens egen ("The Very Best of …") over Various Artists/soundtrack. Søgningen henter **50** resultater (`limit=15` missede originalalbummet "Billy Ocean (Expanded Edition)")
- **Blankt standardcover springes over (`isBlankCover`):** Apples cover kan være en hvid pladsholder (Universals "LUV"-flise på EP'en "Luv' - EP" → Luv' - Casanova i stedet for "Lots Of Luv'"). De højst 4 bedste kandidater (i rang) tjekkes på et 32×32 canvas; > 95 % næsten hvide pixels = blankt → næste kandidat. Alle blanke = stationslogo. Billeder der ikke kan læses (CORS/fejl/timeout/ingen DOM) tæller som ikke-blanke. Kendt falsk positiv: The Beatles' White Album (hvidt med vilje)
- **Strenge match-regler** (hellere intet cover end et forkert): titlen skal være identisk efter normalisering (små bogstaver, uden accenter, parenteser og " - …"-hale fjernet, `&`=and); live/karaoke/tribute/instrumental afvises; senere versioner (`remix|rework|re-edit|coronaversion|bootleg|mashup|…`) og år i Apples trackName afvises, *medmindre radioens egen titel nævner ordet/året*; kunstner skal passe (hovedkunstner, ELLER et hvilket som helst navn fra radio-kunstner/"Feat. X" findes i Apples kunstner+trackName, ELLER næsten ens stavemåde — redigeringsafstand ≤ 1 pr. 8 tegn, kun navne ≥ 6 tegn)
- **Titel-rensning før opslag:** `(1979)`, `#6 USA`, `Album "Low"`, årstal-hale (`* 1984`, `- 1987` — RdMix), `Feat. X` uden parentes (flyttes til kunstner-match). **Søgeordet** får parenteser/versions-hale fjernet og `&`→`and` (Apple finder intet med `(Extended Remix)` eller `Girls & Boys` i søgeordet — Blur "Girls and Boys", Silent Circle). **ICY-titel-oprydning pr. station (`cleanIcyTitle` i `src/utils/icyTitle.ts`, kaldt fra `Player.tsx`):** DR sætter `/ ` foran kunstneren → fjernes; **Radio ANR (`stream.anr.dk`) sender `TITEL-KUNSTNER`** (store bogstaver, titel først, ingen mellemrum — fx `OPALITE-TAYLOR SWIFT`) → deles ved første bindestreg, byttes om og rettes til `Taylor Swift - Opalite` (ren store-bogstaver-streng → Title Case). **Radio Nord (`radionord.dk`) sender `Kunstner, Titel`** (komma) → deles ved første komma til `Kunstner - Titel` (ingen Title Case — Nord sender almindelig tekst). Bindestreg i selve titlen/kunstneren ("A-ha", ANR) eller komma i kunstnernavnet ("Earth, Wind & Fire", Nord) kan ikke skelnes og giver en forkert deling → bare intet cover. Alle ICY-stationer slår op (også DR — programtekster som "Formiddag på 4'eren" giver bare intet match)
- **Kendt: ingen cover hvis Apple ikke har nummeret** (nyt/ikke udgivet, fx DR P3 Rasmus Seebach "Engel") → stationslogo. Originale maxi-covers findes sjældent hos Apple (Gazebo → albummet "The Syndrone"). Spotify blev overvejet og fravalgt (kræver nøgle + server-funktion + kildelink-vilkår); Apple-link-tilbage (trykbart cover) fravalgt af Michael
- **Juridisk (Michaels spørgsmål 08-10-2026):** iTunes Search API er offentligt; Apple forventer kildeangivelse (gjort via "Cover fra Apple Music"). Iris/Bauer/streamabc-API'erne er uofficielle, Bauers CORS-begrænsning omgås via proxy — gråzone, acceptabelt til privat brug; skal revurderes hvis appen åbnes for andre
- Billederne hentes direkte fra Apples server (`mzstatic.com`), gemmes ikke; låseskærmen går gennem `/api/artwork`
- Tests: `tests/tc-20.spec.ts` (27 tests, alt mockes — iTunes/Iris/Bauer/ICY via `page.route`; blankt-cover-testene genererer PNG'er (hvid/rød) i Node og serverer dem med CORS-header)

## Åbne punkter pr. 30-11-2026 (næste session)
- **Radio Soft + forkert cover (Aqua - Turn Back Time):** kunne ikke genskabes (Bauer og Apple giver begge Aquarium-coveret); Michael ser et "Pop Hits / Stingray Music"-cover i den store afspiller — afventer hvad der står under "Now Playing" ("Cover fra …") og om PWA'en var en gammel version

## Løst: radio SAW In The Mix 80er sendte stilhed (08-10-2026, løst 13-10-2026)
Streamen (`117-inthemix80er` hos streamabc) leverede 08-10-2026 digital stilhed (−91 dB over 72 sek., målt med ffmpeg `volumedetect`; søsterkanalerne ≈ −13 dB) — kilden, ikke en app-fejl. 13-10-2026 målt igen: −13,1 dB mean / −0,8 dB max over 20 sek. (radio SAW 80er: −13,3 dB), og Michael bekræftede lyd. `check-streams.mjs` fanger kun HTTP-status, ikke stilhed — hvis det gentager sig, mål med `ffmpeg -t 20 -i <url> -af volumedetect -f null -`.

## Stations-oprydning 23-09-2026
Et `icy-name`-tjek af alle 80 stationer afslørede forkerte kanaler, som det almindelige tilgængeligheds-tjek ikke fanger:
- **DR P3 / P4 Nordjylland / P5** pegede på P1 / P3 / P6 Beat (DR har omnummereret kanalkoder) → nu `A05H` / `A10H` / `A25H`
- **Radio 10 60s & 70s** pegede på Radio 10 Disco Classics → `TLPSTR18`
- **80s80s Radio**: `/80s80s/`-mount sendte kun Prince → `/web/` (= "80s80s DIGITAL", hovedkanalen på 80s80s.de)
- **90s90s Radio**: `/90s90s/`-mount var 90s00s Millennium-kanalen → `/pop/` (= "90s90s DIGITAL")
- **R.SA Italo Disco Hits** (nedlagt, sendte 60er Oldies) → erstattet af **Disco Paradise Italo** (320 kbps, US)
- **95.5 Charivari Italo-Hits** (død URL) → erstattet af **Italo Disco New Gen** (RMI, 320 kbps, PL) → **erstattet af Fantasy Italo Radio (30-11-2026)** (se nedenfor)
- Nye: **80s80s Italo Disco Mix** (192 kbps) og **Radio Italo Disco Net** (320 kbps, HR) → 82 stationer
- **Radio Italo Disco Net erstattet af Radio Italo4you (07-10-2026):** kilden gik ned (asurahostings proxy `/proxy/alen/` gav 502, den direkte port 8356 på samme IP gav ECONNREFUSED — serveren slukket/nedlagt). Nu **Radio Italo4you** (`https://ssl-1.radiohost.pl:8018/stream`, 256 kbps MP3, PL, sender ICY) i samme Firestore-dokument (`xO9iFsVxi5nuAD4lZFIB`), så rækkefølge og favoritter bevares. Logo `public/logos/radio-italo4you.png` (512×512: stationens eget transparente logo på mørk lilla baggrund). Script: `replace-italo-disco-net-oct2026.mjs`. Stadig 83 stationer; `check-streams.mjs` 83/83 OK
- **Italo Disco New Gen erstattet af Fantasy Italo Radio (30-11-2026):** kilden `ams-pioneer02.dedicateware.com:2545` gik ned (ECONNREFUSED). Nu **Fantasy Italo Radio** (`https://italo.live-streams.nl:8000/stream`, 320 kbps MP3, NL, sender ICY) i samme Firestore-dokument (`A6EMaQiezKwSuPs4gq31`), så rækkefølge og favoritter bevares. Logo `public/logos/fantasy-italo-radio.png` (600×600 fra TuneIn). Stadig 83 stationer; `check-streams.mjs` 83/83 OK
- Erstatninger genbruger det gamle Firestore-dokument, så plads i rækkefølge og favoritter bevares
- **Danske 80'er Hits** pegede på Bauers internationale "80's Hits" (`DK_HQ_RP04.aac`) → `DK_HQ_RP05.aac` (verificeret mod radioplay.dk's egne stationsdata, station-ID 188). Den frigjorte RP04-URL er tilføjet som ny station **80's Hits** (kategori 80's, Bauer station-ID 198) → 83 stationer. Bauer-streams sender intet `icy-name` — slå op i `__NEXT_DATA__` på `radioplay.dk/<kanal>` (`stationStreams`) for at finde den rigtige mount
- **Radio 10 Top 4000 omdøbt til Radio 10 Pop** (23-09-2026) — samme dokument og stream (`TLPSTR24`), kun `name` ændret
- `check-streams.mjs` fulgte ikke redirects og talte derfor den døde Charivari-URL (302 → 404) som OK — rettet 23-09-2026: følger nu op til 5 redirects, kun 2xx tæller som OK, og `insecureHTTPParser: true` gør at Node kan læse streamabc-servernes statuslinje (før talte de kun som OK pga. den indledende 302)

## Kendte stream-problemer
- **laut.fm streams** indsætter pre-roll reklamer ved ny tilkobling (platform-level, kan ikke forhindres)
- **80s80s-, radio SAW-familien m.fl.**: ingen sangtitel — streamene sender kun stationsnavnet i ICY-metadata (ikke en blokering, og ikke noget en parser-fix kan løse). Se "ICY stream-metadata" ovenfor
- **Big 70s Radio**: stream ændret fra `stream.laut.fm/big-70s` (404) til `stream.laut.fm/radio70`

## Sonos-integration
WebRadio kan sende den valgte kanal til en Sonos-højtaler ("Bad", "Køkken", "Stue") via en Homey Pro-webhook. Arkitektur:

```
Webapp → GET https://webhook.homey.app/<HOMEY_ID>/<event>?tag=<url-encoded tag>
  → Homey-flow (Logic webhook-trigger, event: playradio | setvolume | stopcast)
  → HomeyScript (på Homey, IKKE en del af webapp'en, gitignored i homey-scripts/)
  → Lokal UPnP SOAP-kald til Sonos-enhedens IP (port 1400)
```

- `src/utils/sonos.ts` — `playOnSonos()`, `setVolumeOnSonos()`, `stopSonos()`, `isHlsStream()`
- Sonos-knap + dropdown-menu i `SonosMenu.tsx` (player-bar række 3 og den store afspiller), pr. rum-række: **rumnavn → PLAY-ikon → STOP-ikon → + → −** (rumnavn og PLAY gør begge det samme: caster aktuel station). Alle tre rum altid synlige (webappen kan ikke vide om et rum allerede spiller noget uafhængigt, fx via en fysisk kontakt) — bevidst fravalgt at bygge et online/tændt-tjek (browser-mixed-content + Chromes Private Network Access udelukker direkte ping af Sonos-IP'erne fra webappen, selv på samme lokale netværk — analyseret 13-07-2026). Ikon-knapper har synlig kant + høj kontrast som standard (ikke kun ved hover).
- `homey-scripts/*.js` — reference-kopier af HomeyScripts (gitignored, kører kun på Homey, redigeres ikke af build/deploy)
- `VITE_HOMEY_WEBHOOK_BASE` — Homey webhook-ID er en adgangsnøgle, må ALDRIG committes (kun `.env.local` + Vercel env vars)

**Webhook-events og tag-kontrakter:**

| Event | Script | Tag-format | Eksempel |
|---|---|---|---|
| `playradio` | `playSonosUrl.js` | `<rum>\|<navn>\|<stream-URL>\|<logo-URL>` | `bad\|DR P4\|https://...\|https://...` |
| `setvolume` | `setSonosVolume.js` | `<rum>\|<mode>\|<værdi>` — mode: `set` (0-100) eller `adjust` (-100..100) | `koekken\|adjust\|-5` |
| `stopcast` | `stopSonos.js` | `<rum>` (ingen pipes) | `stue` |

Rum: `bad` (192.168.0.122) \| `koekken` (192.168.0.154, stereopar) \| `stue` (192.168.0.131, home theater-gruppe). Coordinator-IP'en for grupperede/parrede enheder findes via UPnP ZoneGroupTopology — bonded satellitter er `Invisible="1"` og må ikke tiltales direkte.

**Vigtige begrænsninger:**
- Homeys native "Afspil URL"-flowkort må ALDRIG bruges til afspilning (dobbeltlyd, ingen volumenkontrol) — al afspilning/stop går via rene UPnP SOAP-kald i HomeyScripts
- Homeys native "Pause"-flowkort fejler for live broadcast-streams (kun `Stop` er en gyldig UPnP-operation) — derfor har både Køkken (`stopKokkenSonos.js`, fysisk-kontakt-flow) og webappen (`stopSonos.js`, alle rum) dedikerede Stop-scripts i stedet
- HLS-streams (`.m3u8`) understøttes ikke af `x-rincon-mp3radio://` — `isHlsStream()` deaktiverer Sonos-knappen for disse kanaler
- HTTPS-only streams på ikke-standard port (fx Radio Nord) kan ikke castes — `x-rincon-mp3radio://` fjerner `https://`-prefixet og Sonos forsøger ren HTTP, som sådanne streams ikke svarer på
- Sonos gentager altid `dc:title` to gange på "Nu spiller"-linjen for et ikke-registreret UPnP-push — `dc:creator` og et separat brandet servicenavn kan ikke vises (kræver officiel Sonos-partnerregistrering)
- Fetch-kald mod webhooken bruger `mode: 'no-cors'` — HTTP 200 bekræfter kun at webhooken modtog kaldet, ikke at Sonos rent faktisk afspiller/stopper (forvent 5-10 sek. forsinkelse)

## Miljøvariabler
Ligger i `.env` (ikke i Git). Skabelon i `.env.example`.
Samme variabler skal sættes i Vercel under Environment Variables.

## App-ikoner og PWA
- `public/app-icon.svg` — kilde-SVG: 512×512, mørk baggrund (#1e0b3d→#0F0F14) + lilla lyn med glow
- `public/apple-touch-icon.png` — 180×180, iPhone hjemskærm
- `public/icons/icon-192.png` og `icon-512.png` — PWA + MediaSession artwork
- `public/manifest.json` — PWA manifest (standalone, theme-color #0F0F14)
- Genskabes med `node generate-icons.mjs` (kræver `sharp` dev-dep)
- `index.html` har `apple-touch-icon`, `manifest`, `theme-color` og `apple-mobile-web-app`-meta

## Logoer
- Alle 83 stationer har `logoUrl` i Firestore
- **⚠️ ALLE logoer hostes lokalt i `public/logos/` (regel fra 23-09-2026)** — også ved ændringer og nye stationer. Aldrig en ekstern `logoUrl` i Firestore: eksterne URL'er kan skifte, blive hotlink-blokeret (538.nl), få certifikatfejl eller skifte indhold. Kør `node localize-logos.mjs` (henter eksterne logoer **uændret** til `public/logos/`) → commit + push → `node localize-logos.mjs --apply` (peger Firestore på filen, når den leveres som billede med samme bytes). Stationer tilføjet via appens `Tilføj station` får en ekstern URL — flyt dem med samme script. Bonus: logoer fra eget domæne går ikke gennem `/api/artwork`-proxyen til låseskærmen
- Logoerne stammer oprindeligt fra stationernes egne CDN'er (TuneIn, laut.fm, 80s80s, backend.radiosaw.de, osv.) — 55 flyttet til `public/logos/` 23-09-2026, så alle 83 nu ligger lokalt (verificeret med `logo-report.mjs`)
- Hostet i `public/logos/` → serveres via Vercel CDN. Kildefiler som `make-*.mjs`-scriptsene bygger videre på (fx `radio-10-*.jpg`, `radio-538.png`, `80s80s-summerhits.jpg`, `radio-italo-disco-net.png`) og SVG-kilder (`*.svg`) ligger samme sted, selvom Firestore ikke peger på dem — slet dem ikke
- Firebase Storage er **ikke** i brug — Storage-regler tillader ikke client-side uploads
- Logo-URL'er sættes direkte i Firestore af `localize-logos.mjs --apply` / de enkelte `make-*.mjs`-forløb. `set-logo.mjs` (gammel liste med eksterne URL'er) er fjernet 23-09-2026 — den ville overskrive de lokale logoer
- **Logo-opgradering 23-09-2026** (`upgrade-logos.mjs`): 52 logoer opgraderet til 512–600 px (låseskærm/CarPlay viste små logoer groft) — 37 via større variant hos samme kilde (TuneIn `logog`/`s…g.png` = 600 px, laut.fm `?t=_600x600`), 15 genereret som 512×512 PNG i `public/logos/` (radio SAW-originaler, RadioMonster ud fra Tophits 2000 px + kanalbjælke, Bauer-SVG'er m.fl.). Rettede samtidig 7 forkerte logoer (DR P5 viste P6 Beat, Limfjord Mix viste Limfjord Plus, Radio Alfa viste 00's Hits m.fl.). Prøvekørsel laver før/efter-`preview.html` som Michael godkender i browseren; `REJECT`/`MANUAL` i scriptet holder styr på afviste og håndplukkede. `--apply` skriver til Firestore og kopierer genererede PNG'er — genererede peges først på, når de leveres som billede (vercel.json omskriver ukendte stier til index.html med status 200, så status alene er ikke nok)
- **Reel opløsning ≠ filstørrelse**: TuneIns `logog`-varianter (600 px) kan være et forstørret lavopløst billede (fx Forever 80 = 80 px forstørret). `upgrade-logos.mjs` måler derfor *reel* opløsning (andel af kantskarpheden der overlever ned-til-s-og-op-igen) og vælger kun kandidater med reelt mere detalje; previewen viser begge tal. Runde 2–3 samme dag: 538 Hitzone/Party, 80s80s Italo Hits, Big 70s Radio, Rock Antenne, Italo Disco New Gen (RMI officielt), Radio Alfa, Radio Stad Den Haag (hentes via curl — certifikatfejl hos kilden), laut.fm Eurobeat, samt **Forever 80 og Radio ANR genskabt som vektorlogoer** (`public/logos/forever-80.svg`, `radio-anr.svg` → `.png`; ANR tegnet geometrisk ud fra kantmålinger, afviger 1,8 %) og **radio SAW In The Mix ×3 genskabt** med `make-saw-inthemix.mjs` (radio SAW's 1400 px-flise farvelagt med kanalfarven + vektor-diskokugle og tekst). **Radio Italo Disco Net** (`make-italo-disco-net-logos.mjs`, 23-09-2026): stationens trikolore-hjerte skåret fri + "Italo" i håndskrift, "DISCO" i krom og solstråler i grøn/hvid/rød på natblå (koncept B af 3). **laut.fm Eurobeat** (`make-eurobeat-logos.mjs`, 23-09-2026): nyt vektorlogo i Super Eurobeat-cd-stil — solstråler gul/orange/rød, stablet kursiv EURO/BEAT med sort kontur (koncept B af 3). **Christmas Vinyl HD** (`make-christmas-vinyl.mjs`, 23-09-2026): nyt vektorlogo — vinylplade som julekugle i guldsnor på julerød baggrund med sne, "Christmas" + "VINYL HD" (koncept A af 3). **538-kanallogoer med navn** (`make-538-logos.mjs`, 23-09-2026): 538.nl's flise-stil — pillen fra Radio 538-logoet på lilla + DANCE / HITZONE / PARTY med fed hvid versal (86 % af bredden). **80s80s Summerhits** (`make-80s80s-summerhits.mjs`, 23-09-2026): det gule solbrillefoto som baggrund + 80s80s' eget sorte skilt klippet ud af 80s80s Radio-logoet, "RADIO" erstattet af "SUMMERHITS" (variant A af 3). **Radio 10-kanallogoer med navn** (`make-radio10-logos.mjs`, 23-09-2026): Radio 10's egne kanalbilleder ("10" + plade/cd/knap) med "RADIO 10" + kanalnavn (60s & 70s / 90s Hits / Pop) i den tomme grønne flade — stor nok til at kunne læses på stationskortet (44 px). "RADIO 10" og lange navne fylder 90 % af bredden. **Retro Radio genskabt** (`public/logos/retro-radio.svg` → `retro-radio-512.png`): vektoriseret med potrace ud fra det eneste eksisterende billede (161×46 px) — hakker/tekstur lukket morfologisk og konturer glattet for et rent look, prikkerne i svinget dæmpet (valgt af Michael blandt 3 renhedsgrader). Nyt filnavn så gamle cachede kopier ikke bruges
- **Logostandard**: kvadratisk (1:1), ikke-transparent baggrund, helst ≥ 512 px, **altid hostet lokalt**. Foretrukne kilder at hente fra: TuneIn CDN (`logog.png` = 600 px — tjek reel opløsning), apple-touch-icon, laut.fm CDN, kanalens eget CDN.

## Kendte fejl

Alle kendte fejl fra kodegennemgang 2026-06-15 er rettet:
- Commit `38e5e28`: SSRF, stale rollback, fade-race, OOM metaint, Firestore batch, streamUrl protokol, blob URL revoke.
- Commit `667b890`: TCP socket, logoUrl validering, seeded remount, Jul-kategori reset, double-fire pointer events.
- Commit `d958adf`: MediaSession stop-rækkefølge, postMessage origin-tjek, keepalive blob URL revoke, stationOrder cast-validering, sleep-timer negativt tal, reorderCategory silent fail, sleep-timer reset ved aktiv station, ICY polling uden support, visibilitychange listenStartedAt, fade-race resume, localStorage try/catch, ICY AbortController, devicechange 150ms guard, stopKeepalive eksport, MediaSession MIME-type, stationsService fejl-håndtering, deviceId private browsing fallback.
- Commit `3ff0822`: Uniform kortstørrelse (`min-h-[35px]` + `line-clamp-2`), nameSize-tærskelværdier strammet, hjerte-ikon synlighed i lys mode (`currentColor` stroke).

- Commit `a89deee`–`7108ee0` (2026-06-25): iOS inter-app audio interruption — `_shouldResume` flag + permanent bubble-fase `click`-lytter; ryddet op i stale-flag-bug.

**Ingen kendte fejl pr. juni 2026.**

**Juli 2026-runden (14-07-2026):** Høj-effort kodegennemgang fandt 13 fejl + 3 yderligere fund under efterfølgende test (BUG-14, 15, 16) = 16 i alt. **Runden er afsluttet:** 14/16 rettet og bekræftet, 2 lukket som accepterede platformsbegrænsninger (BUG-14: iOS-keepalive/låseskærm-persistens; BUG-15: PLAY på låst skærm efter pause kan fejle stille, samme grundårsag). Fuld detaljeret historik, fejlscenarier og verifikationsbeviser i `BUGS.md`.

**BUG-17 (22-07-2026, fundet af Michael på iPhone, uden for juli-runden):** Scroll i en lang kategori-liste udløste "rediger rækkefølge"-popup'en med det samme (se "Scroll vs. reorder" ovenfor). Rettet, bekræftet på iPhone, ny regressionstest tilføjet (TC-09-09).

**BUG-18 (24-09-2026, fundet af Michael):** Genklik på den station, der allerede spiller, satte "Forbinder", som hang til næste stationsskift — `playStation()` sprang genforbindelsen over, men satte alligevel `isBuffering: true`, og uden ny `playing`-hændelse blev den aldrig nulstillet. Rettet (commit `8eab4eb`): uden genforbindelse beholdes den aktuelle `isBuffering`. TC-03-02 udvidet, bekræftet af Michael.

**BUG-15 genåbnet 23-09-2026 — løst 24-09-2026:** lydløs pause med stilhedsløkke (commit `839ac8a`, muted-versionen `06accb1` virkede ikke) + genstart af løkken ved AirPods ud og headset-knap = PLAY under pause (commits `1bde07a`, `99a3488`, bridge-element fjernet i `25c9930`). Bekræftet på iPhone (TC-17-16/17/18). Fuld historik i `BUGS.md` BUG-15.

## Test-infrastruktur
- `playwright.config.ts` — Playwright-konfiguration (Chromium, headless, target: live-app)
- `tests/tc-01.spec.ts` — TC-01: app-start + state restore (5 tests)
- `tests/tc-02-to-17.spec.ts` — TC-02 til TC-09 + TC-15/16: store gruppe-tests (`WEBRADIO_URL` virker — `/api/**` stubbes lokalt)
- `tests/tc-05.spec.ts` — TC-05: ICY stream-metadata (7 tests, page.route mock)
- `tests/tc-05b.spec.ts` — TC-05-08..16: nu spiller fra netværks-API inkl. Bauer + albumcover/MediaSession (9 tests, page.route mock). URL kan overstyres med `WEBRADIO_URL` (fx lokal dev-server før deploy)
- `tests/tc-06b.spec.ts` — TC-06: søvntimer (5 tests, page.clock)
- `tests/tc-09.spec.ts` — TC-09: rediger rækkefølge, inkl. scroll-vs-reorder-arm-forsinkelse (9 tests, alle automatiserbare siden BUG-01-omlægningen)
- `tests/tc-10-11.spec.ts` — TC-10/11: slet + tilføj station (10 tests, Firestore REST API)
- `tests/tc-12.spec.ts` — TC-12: import/eksport (8 tests, page.waitForEvent download)
- `tests/tc-17b.spec.ts` — TC-17-05..15 + 19..22 + 24/25: lydløs pause, headset-frakobling og AirPods ud/headset-knap på iOS (17 tests; `enumerateDevices` + `devicechange` simuleres; iPhone-UA, `page.clock`, simuleret `visibilityState`, MediaSession-handlere kaldes direkte). `WEBRADIO_URL` virker også her — `/api/artwork` stubbes, da Vite-dev-serveren ikke kører Vercel-funktioner (ellers dækker en vite-error-overlay knapperne)
- `tests/tc-18.spec.ts` — TC-18-01..18: stor afspiller (18 tests; iris/ICY/cover mockes med `page.route`, swipe via CDP `Input.dispatchTouchEvent` i iPhone-kontekst, Sonos-menuen åbnes kun — der vælges aldrig et rum). `WEBRADIO_URL` virker også her
- `tests/tc-19.spec.ts` — TC-19-01..08: forrige/næste station (8 tests, kører mod rigtige stationer i kategorien Rock; MediaSession-handlere opfanges med `addInitScript` og kaldes direkte). TC-19-09 (iPhone) manuel, bekræftet 08-10-2026. `WEBRADIO_URL` virker
- `tests/tc-20.spec.ts` — TC-20-01..27: cover-opslag via Apple Music + kilde-tekst (27 tests; iTunes, Iris, Bauer og ICY mockes med `page.route`, `page.clock` til cache-testen). Bemærk: lokal konstant hedder `APP_URL` — `URL` ville skygge for den indbyggede `URL`-klasse. TC-20-28 (iPhone) manuel, bekræftet 08-10-2026. ⚠️ TC-20-17 (`page.clock`) består mod produktion men fejler mod en lokal `vite preview` — miljøforskel, ikke kodefejl (verificeret med gammel kode lokalt)
- `tests/tc-21.spec.ts` — TC-21-01..07: hurtigere skift af titel (7 tests; `page.clock` styrer tiden, ICY/Iris/Bauer mockes; TC-21-06 måler Bauer-cachen mod produktion og kan ikke køre mod lokal `vite preview`)
- `tests/tc-rest.spec.ts` — TC-02-06, TC-03-06, TC-04-08, TC-07-03/05/07, TC-08-03, TC-13-02, TC-14, TC-17 (12 tests)
- `tests/db-helper.ts` — Firestore REST API helper til oprettelse/sletning af test-stationer (Node.js-side, undgår browser-side addDoc + IndexedDB konflikt)
- `TEST-CASES.md` — fuld testspecifikation: **181 test cases** fordelt på 21 grupper
- `TEST-REPORT.md` — testrapport: **181/181 godkendt** (09-10-2026; TC-19-09 og TC-20-28 bekræftet manuelt på iPhone); 170/170 automatiserede grønne
- Kør: `npx playwright test` (kræver netværk til live-appen, 4 workers anbefales på Windows)

## Hjælpescripts (rod-mappen)
- `firebase-init.mjs` — **delt** Firebase-init (læser `.env`, eksporterer en færdig `db`-instans), tilføjet 14-07-2026 (BUG-13). Alle rodmappe-scripts importerer denne (`import { db } from './firebase-init.mjs'`) i stedet for at duplikere `.env`-parsing/`initializeApp`-boilerplate hver især — hold denne opdateret, hvis Firebase-config'en ændres, i stedet for at genindføre duplikeret init i nye scripts
- `check-streams.mjs` — checker HTTP-tilgængelighed på alle streams via Firestore (browser-lignende headers), kører nu med 8 samtidige tjek (parallelliseret 14-07-2026, BUG-12) i stedet for sekventielt; følger redirects (23-09-2026)
- `list-stations.mjs` — lister alle stationer med kategori, stream-URL og logo-URL
- `generate-icons.mjs` — genererer PNG app-ikoner fra `public/app-icon.svg` (kræver sharp)
- `add-new-stations-jun2026.mjs` — tilføjede 3 Dansk + 5 Jul stationer (juni 2026)
- `add-rock-stations-jun2026.mjs` — tilføjede 5 Rock stationer (juni 2026)
- `add-dance-stations-jun2026.mjs` — tilføjede 10 Dance-stationer inkl. ny kategori (juni 2026)
- `set-countries.mjs` — sætter `country` (ISO-kode) på alle stationer i Firestore
- `fix-big70s-stream.mjs` — opdaterede Big 70s Radio stream-URL (juni 2026)
- `check-icy-names.mjs` — læser `icy-name` fra alle stationers streams (rå TCP/TLS, håndterer `ICY 200 OK`) — fanger forbyttede/forkerte kanaler, som `check-streams.mjs` ikke kan se (den tjekker kun at URL'en svarer)
- `localize-logos.mjs [--apply]` — flytter eksterne logoer til `public/logos/` (uændrede bytes) og peger Firestore på dem efter deploy (tilføjet 23-09-2026)
- `logo-report.mjs [outDir]` — måler alle stationslogoer (pixelstørrelse + reel opløsning) og laver `logo-overview.html` (kort pr. station, filter pr. kategori) + skema i terminalen (tilføjet 23-09-2026)
- `upgrade-logos.mjs [--apply]` — finder skarpere logoer (større variant hos samme kilde, reel-opløsningsmåling, `MANUAL`/`REJECT`) og laver før/efter-`preview.html` til godkendelse (23-09-2026)
- Logo-generatorer (23-09-2026) — alle skriver til `public/logos/` som standard, eller til en mappe som 1. argument; de med flere koncepter tager variant som 2. argument og laver alle varianter til sammenligning uden:
  - `make-saw-inthemix.mjs` — radio SAW In The Mix ×3 (SAW-flise farvelagt + vektor-diskokugle)
  - `make-radio10-logos.mjs` — Radio 10 60s & 70s / 90s Hits / Pop med "RADIO 10" + kanalnavn (kilde: `radio-10-*.jpg`)
  - `make-538-logos.mjs` — Radio 538 (DANCE) / 538 Hitzone / 538 Party i 538.nl-flisestil (kilde: `radio-538.png`)
  - `make-80s80s-summerhits.mjs` — 80s80s-skilt klippet ud af `80s80s-radio.png` på `80s80s-summerhits.jpg` (valgt: `a`)
  - `make-christmas-vinyl.mjs` — Christmas Vinyl HD, vinyl-julekugle (valgt: `a`)
  - `make-eurobeat-logos.mjs` — laut.fm Eurobeat, Super Eurobeat-stil (valgt: `b`)
  - `make-italo-disco-net-logos.mjs` — Radio Italo Disco Net, eget trikolore-hjerte + Italo/DISCO (valgt: `b`; stationen er erstattet af Radio Italo4you 07-10-2026, logofilerne beholdes)
  - Retro Radio, Forever 80 og Radio ANR er vektoriseret/tegnet med engangs-scripts i scratchpad (potrace m.fl.) — SVG-kilderne ligger i `public/logos/`
- ⚠️ `add-italo-mix.mjs` og `add-new-stations-jun2026.mjs` henviser til logofiler, der er slettet ved oprydningen 23-09-2026 — kør dem ikke igen uden at rette logoerne (stationerne findes allerede)
- `check-icy-title.mjs <url> ...` — viser `icy-name` + aktuel `StreamTitle` for givne URL'er (hurtig verificering af en ny stream)
- `fix-dr-streams.mjs`, `fix-streams-sep2026.mjs`, `add-italo-disco-sep2026.mjs`, `fix-90s90s-stream.mjs`, `fix-danske80-stream.mjs`, `add-80s-hits-sep2026.mjs` — stations-oprydning 23-09-2026 (se nedenfor)

## Kunstnercovers til `Downloaded Covers/` (aftalt 12-10-2026, scripts opdateret 13-10-2026)
Michael bygger en samling kunstnercovers til sit musikbibliotek (uafhængigt af selve appen). `fetch-artist.mjs`, `fetch-cover.mjs`, `make-letter-covers.mjs` og `make-A-cover.mjs` ligger i rodmappen; output i `Downloaded Covers/` (i `.gitignore` — følger ikke med via git, Michael flytter færdige covers ud løbende, så mappen er ofte tom/halvtom).

**Regler**
- Kvadratisk, **1000–2000 px**, skal vise gruppens/kunstnerens **navn eller logo**
- **Filnavn/mappenavn = det præcise mappenavn** i Michaels bibliotek (fx `Cabbalero`, selv hvis kilden staver `Cabballero`), ikke kildens stavemåde
- **Navnetekst er slået TIL som standard** (ændret 13-10-2026 — før var flowet "hent `--plain` først"). Brug `--plain` kun når navnet allerede står på billedet (fx albumcover-reserve, der altid er plain)
- Se altid resultatet igennem og flag tvetydige/forkerte/svage match ærligt (få fans, forkert person, remix-single, cd-cover med anden tekst). Gæt ikke på klippede navne — spørg

**`fetch-artist.mjs`** (omskrevet 13-10-2026 — kilden er ikke længere Deezer)
```
node fetch-artist.mjs --letter E "Erasure" "Echo & The Bunnymen"      # --letter er påkrævet
node fetch-artist.mjs --letter E --plain "Erasure"                    # uden navnetekst
node fetch-artist.mjs --letter E "153089=Erasure"                     # tal = Apple Music artist-id (tvetydige navne)
node fetch-artist.mjs --letter E "Søgenavn|Mappenavn"                 # søgenavn ≠ mappenavn
```
- **Kilder i rækkefølge:** (1) Apple Music-artistside (`music.apple.com/us/artist/…`, `og:image` → 1000×1000; kun ægte artistfotos med `AMCArtistImages` i URL'en; id findes via iTunes `entity=musicArtist` i `dk` så `us`, eksakt navnematch) → (2) Wikipedia (`pageimages`, kun hvis artikeltitlen matcher kunstnernavnet, min. 700 px) → (3) Apple Music-albumcover som reserve (altid plain — navn står på coveret). ⚠️ under 1000 px markeres i outputtet
- **Output (ændret):** `Downloaded Covers/<Bogstav>/<Navn>/folder.jpg` **plus** en kopi `Downloaded Covers/<Navn>.jpg` i roden. 3 sek. pause mellem kunstnere (rate limit)
- Navnet tegnes som SVG (Arial Black, hvid + sort kontur, mørk gradient nederst) via `sharp`
- **Tvetydige navne:** flere kunstnere hedder det samme ("Berlin", "Blue", "Divine"). Tjek billedet; find det rigtige Apple-id og kør med `id=Vist navn`
- Samarbejder ("A & B") findes ofte kun som single-titel hos Apple — brug `fetch-cover.mjs` på nummeret

**`fetch-cover.mjs "Kunstner - Titel" [størrelse]`** — ét nummers cover via iTunes Search API

**`make-letter-covers.mjs`** (13-10-2026) — genererer 26 syntetiske bogstav-covers A–Z (1000×1000 JPEG, SVG→`sharp`; hvert bogstav har sit eget tema, fx A = Supernova, B = Neon Bubble Galaxy, D = Disco Diamond, Z = Zigzag Rave). Skriver `Downloaded Covers/<Bogstav>/folder.jpg` + `Downloaded Covers/<Bogstav>.jpg`. Kør: `node make-letter-covers.mjs` (genererer alle 26). **`make-A-cover.mjs`** er en tidligere enkelt-prototype af A (kvinde-figur på gradient) — erstattet af A i `make-letter-covers.mjs`, beholdt som reference

**Skærmbillede-flow (aftalt 12-10-2026)**: Michael sender skærmbilleder af sit bibliotek (mappevisning `CD'er > <bogstav>`). **Gule mappeikoner = kunstnere uden cover** → læs navnene af, hent dem, gennemgå billederne og rapportér i en tabel (navn på billedet i forvejen? / tekst sat på / svagt match). Navne klippet af med "…" spørges der om.

**Kendte svage/uafklarede** (pr. 12-10-2026, fundet med den tidligere Deezer-version — genprøv med den nye): DJ Space C (kun D'Mixmasters-cover), Discomaniax (Apple-cover kun 620 px), Domino Dancing (usikkert — Apple-EP af kunstneren DOMINO; Michaels sang er "You Are My Sunshine"), Clueless/C.J. Lewis/Caramba (usikre match), Betty & Boop og Boom-bastic (forkerte, ikke afklaret)
**Krav:** `sharp` er allerede dev-dependency (`npm install`)

## Workflow ved ændringer
1. Rediger kode lokalt
2. Test med `npm run dev` og verificer i browser **inden** push
3. Kør `npm run build` (= `tsc -b && vite build`) for at tjekke TypeScript — **ikke** `npx tsc --noEmit`: rod-`tsconfig.json` har kun `references` og tjekker derfor ingen filer (fandt en build-fejl, som `--noEmit` lod passere, 23-09-2026)
4. `git add <filer> && git commit -m "beskrivelse" && git push`
5. Vercel deployer automatisk inden for ~30 sekunder
