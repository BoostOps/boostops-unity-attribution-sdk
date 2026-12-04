# Changelog

All notable changes to the BoostOps Unity SDK will be documented in this file.

## [1.2.7] - 2026-12-04

### Added

- **`BoostOpsSDK.SetStore(BoostOpsStoreDetector.AppStore)`** declares which store a
  build is made for. It takes priority over installer detection for the event
  context `store`, purchases, and cross-promo links. Call it before `Init()`.
  Sideloaded test builds (Amazon App Tester, for example) previously reported
  `sideload` on events and `google_play` on purchases.
- `BoostOpsStoreDetector.AppStore` gains `Xiaomi`, `Oppo` and `Vivo`.

### Fixed

- The event context `store` and the purchase store now come from one exact-match
  lookup of the installer package (`BoostOpsStoreDetector`). The old event logic
  matched substrings, so any installer containing "mi" was labeled `xiaomi`.
  Event labels are unchanged (`google`, `amazon`, `samsung`, `sideload`, ...).
- `BoostOpsEnvironment.IsGooglePlayInstall()` was always false on Android; it
  compared the installer package name against `"google_play"`.
- `BoostOpsAnalyticsContract.GetStoreIdentifier()` returns the same label events
  carry. It used a different vocabulary (`sideloaded`, `windows`, `unknown`).
- `BoostOpsEnvironment.GetInstallerSource()` documents that Android returns the
  installer's package name.

## [1.2.6] - 2026-12-04

### Fixed

- **Purchases from Amazon Appstore and Samsung Galaxy Store installs are no longer
  reported as `google_play`.** When `BoostOpsPurchaseInfo.Store` isn't set, Android
  now picks the store from the installer package: `amazon_appstore` for the Amazon
  Appstore, `samsung_galaxy_store` for the Galaxy Store, and `google_play` otherwise
  (including sideloaded installs).
- `BoostOpsPurchaseInfo.Store` documents all four accepted values. Builds made
  for Amazon or Samsung should still set it, because a sideloaded test build has no
  store installer to detect.

## [1.2.5] - 2026-10-27

### Added

- **Consent gating for ad identifiers.** Before each send, the SDK checks whether
  IDFA and GAID may leave the device:
  - It reads the IAB TCF v2 values written by the app's consent tool (Google UMP,
    OneTrust, etc.): `IABTCF_gdprApplies`, `IABTCF_TCString`, `IABTCF_PurposeConsents`.
  - When GDPR applies, IDFA and GAID are sent only if purposes 1 (store/access on
    device) and 7 (measure ad performance) are granted.
  - A "no" recorded through `BoostOpsConsentManager.SetMarketingConsent(false)`
    (or `SetAllConsent` / `WithdrawAllConsent`) also blocks them.
  - Without either signal, behavior is unchanged.
  - Blocked sends go to the regular events host, without the IDFA. The GAID is
    removed from live batches and from events replayed from disk.
  - Events now carry `consent.framework = "tcf_v2"`, the TC string,
    `gdpr_consent_required` and the derived `gdpr` purpose flags.
- **`attWaitSeconds` project setting (iOS, with `attTracking` on, default 0, max 360).**
  - On first launch, event sends (including the install) are held while the ATT
    prompt is unanswered, so an "Allow" install carries the IDFA.
  - Sends resume as soon as the user answers or the time runs out. The clock
    starts on first launch.
  - It never waits again on that install. Purchases are never held.

### Fixed

- **iOS ATT status in events** is now read from `ATTrackingManager` and refreshed
  when each batch is sent. The new status is `not_applicable` below iOS 14.
  - Before, it was derived from `advertisingTrackingEnabled`, so "not determined"
    was reported as "denied".
  - Before, held or queued events kept the status from when they were created.

## [1.2.4] - 2026-10-27

### Added

- **Interstitials and native promos download icons from BoostOps at runtime.**
  - If an icon isn't bundled in the build, the SDK checks its memory and disk cache,
    then downloads it from the creative `url`. The disk cache is keyed by `sha256`.
  - Icons marked `prefetch` are downloaded as soon as campaigns load.
  - When the icon isn't ready yet, the interstitial shows the placeholder and swaps
    in the real icon when the download finishes.
- **`required` creatives**: campaigns whose icon is marked `required` (partner deals)
  are held back until the icon is bundled or cached, so a partner's game is never shown
  with a placeholder.
- **`BoostOpsPromo.LoadIconAsync()`** returns the native promo's icon, from the bundle,
  the cache or a download.
- Icon creatives are chosen per platform (`platform: "ios" | "android"`). If there
  isn't one, the all-platforms creative is used.

### Changed

- **`GetNativePromo` picks a random eligible campaign**, the same as interstitials.
  It used to return the first eligible campaign every time, so other campaigns
  (including direct-deal campaigns) never showed in native placements.
- **Interstitials show the server-hosted icon** when the promoted app's icon
  isn't bundled in the build: from the disk cache if present, otherwise the
  themed placeholder is shown and swapped for the icon once it downloads.

### Added

- **Icon prefetch.** Icon creatives marked `prefetch` start downloading as soon
  as campaigns load.
- **`required` icon creatives** (partner deals): the campaign is held back from
  interstitials until its icon is bundled or cached, so another studio's game is
  never shown with a placeholder.
- **Per-platform creatives.** A creative may set `platform` (`ios` / `android`);
  each device prefers its own, then the all-platforms one.
- **`BoostOpsPromo.LoadIconAsync(minPixels)`** loads the promoted app's icon
  (bundled, cached, or downloaded).

### Fixed

- Creative cache keys were based on `string.GetHashCode`, which isn't stable
  across runs, so cached downloads could be orphaned. Hosted creatives are now
  keyed by their sha256 and other URLs by MD5. Concurrent requests for the same
  image share one download.

## [1.2.3] - 2026-10-27

### Changed

- **New SDK-only domain.** Device traffic now goes to `boostopssdk.com`, one
  subdomain per service: `events.boostopssdk.com/v1/events` and
  `purchases.boostopssdk.com/v1/purchases`. `analytics.boostops.io` is no longer
  used; a saved `ingestUrl` pointing at it is migrated automatically. The server
  (or `SetCustomEndpoint`) may only redirect traffic to `*.boostopssdk.com`.
- **`SetCustomEndpoint` works.** It pins events and purchases to an allowlisted
  HTTPS host; passing null clears the pin.
- **One click id per click.** Every cross-promo / direct-deal click path mints a
  single `click_id`, uses it in the click event and in the store link (Play
  `referrer`), and persists the click before the store opens.
- **iOS elapsed time** is measured from app launch instead of device boot
  (Apple required-reason API 35F9.1).

### Added

- **`attTracking` project setting (iOS direct deals, default off).** When on,
  events from users who granted ATT are sent with the IDFA to
  `att-events.boostopssdk.com`; everyone else stays on `events.` with no IDFA.
  The route is chosen per send, so a later grant or revoke applies immediately.
  Purchases never carry the IDFA. Turning this on requires the ATT prompt,
  `NSUserTrackingUsageDescription`, and "Data Used to Track You" in the App
  Store privacy label.
- **Privacy manifest** (`Plugins/iOS/PrivacyInfo.xcprivacy`). Declares no
  tracking by default; an iOS build step rewrites it to declare tracking with
  `att-events.boostopssdk.com` as the only tracking domain when `attTracking` is on.

### Fixed

- `GetIDFA()` always returned null unless Unity's iOS 14 Support package was
  installed.
- The native iOS plugin no longer logs the raw IDFA; debug payload logs redact it.

### Removed

- `idfa_hash` / `fingerprint_hash` fields and the unused
  `BoostOpsInstallAttribution` component.

### Known limitation

- If the ATT prompt is shown after BoostOps sends the first launch, that
  install carries no IDFA. For iOS direct deals, show the ATT prompt before
  BoostOps initializes.

## [1.2.2] - 2026-09-25

### Fixed

- **Duplicate first-open events.** The launch app-open flow is now single-shot
  per process, and the first-launch flag is claimed *before* the
  `is_first_session=true` event is emitted (previously it was written only
  after the up-to-2s install-referrer / MS Store campaign wait, so a second
  trigger inside that window also classified as first launch). If the
  first-session slot is already claimed at send time, the event is downgraded
  to a regular app open instead of duplicating first-open.
- **SDK version is now reported truthfully.** The event context `sdk_version`,
  the `X-BoostOps-User-Agent` header, and the remote-config handshake all
  reported a hardcoded `2.0.6` on every release since 1.0; they now report the
  real package version from a single constant that the release script bumps.
  Backend note: all fielded 1.x builds identify themselves as "2.0.6" — that
  string cannot be used to distinguish SDK versions in historical data.

## [1.2.1] - 2026-09-25

### Added

- **UPM (Unity Package Manager) installs now work.** The SDK ships assembly
  definitions — `BoostOps` (runtime), `BoostOps.Editor` (editor), and
  `BoostOps.Examples` — so installing via Git URL
  (`https://github.com/BoostOps/boostops-unity-attribution-sdk.git?path=/Assets/BoostOps#v1.2.1`)
  compiles correctly. Previously Unity silently skipped all package scripts
  because none were covered by an assembly definition. Optional integrations
  (Unity Remote Config, Firebase Remote Config, Unity IAP, Addressables)
  resolve automatically when those packages are present and are ignored when
  absent.
- `com.unity.nuget.newtonsoft-json` is declared as a package dependency
  (required by the editor tooling); UPM installs pull it in automatically.

### Notes for existing `.unitypackage` / submodule users

- SDK code now compiles into its own `BoostOps` assemblies instead of
  `Assembly-CSharp`. No API changes; your calls into `BoostOpsSDK` continue to
  work unchanged (the assemblies are auto-referenced).

## [1.2.0] - 2026-09-25

### Security

- **Removed a hardcoded JWT from editor source.** The internal OAuth debug menu
  item now reads the token from the system clipboard instead of embedding
  credential material in the codebase.
- **Editor API logging now redacts credentials.** `UnityWaspClient` masks
  `jwt_token`, `token`, `api_key`, and access/refresh token fields before any
  request or response body reaches the Unity console or `Editor.log`.
- **Deep link domain validation now fails closed.** Links are rejected when no
  link domains are configured or when the URL cannot be parsed. Previously
  both cases accepted every URL, allowing attribution spoofing. If you use
  Dynamic Links, make sure your domains are listed in BoostOps project
  settings.
- **Raw IDFA is no longer persisted.** IDFA-reset detection compares SHA-256
  hashes; the legacy plaintext cache key is deleted automatically on first run.
- **Event payload logging is gated.** Full analytics payloads (identifiers,
  receipts, deep links) are only logged when debug logging is explicitly
  enabled — never in release builds by default.
- **Analytics endpoint overrides are validated.** Remote-config and
  server-driven endpoint changes must be HTTPS on `boostops.io` (or a
  subdomain); anything else is rejected and the default endpoint is kept.
- **All hand-built JSON now escapes string fields** (deep link URLs, campaign
  slugs, install referrers, custom user IDs), eliminating payload corruption
  and field-injection from untrusted strings.

### Reliability

- **Durable offline event persistence.** Events that cannot be sent are now
  written as full JSON payloads under `persistentDataPath` (matching the
  purchase pipeline), replayed automatically on the next launch, and deleted
  only after the server acknowledges them. Previously only lossy markers were
  stored — events unsent at process death were lost.
- **Flush-on-background actually works.** Pause/focus/quit hooks moved onto the
  SDK's MonoBehaviour runner (they previously lived on a plain C# class and
  never fired); the event queue is snapshotted to disk at each of those points.
- **`BoostOpsSDK.Init()` is now idempotent**, matching its documented contract.
  Repeat calls no longer regenerate the session ID or fire duplicate
  `app_open` events, and initialization failures surface through
  `OnInitFailed` instead of leaving half-initialized state.
- **Server kill switch persists across restarts** with a 24-hour re-probe, and
  the background batch path now honors server config (kill switch, schema and
  endpoint updates) identically to the explicit flush path.
- **Android JNI objects are disposed deterministically** in the revenue
  tracker and event builder (previously leaked JNI references on the
  analytics hot path).
- **Texture/sprite memory management.** Downloaded-asset caches are bounded
  with LRU eviction, and cross-promo UI destroys runtime-created textures and
  sprites on teardown.
- **Frequency caps and campaign date ranges use UTC**, so device timezone or
  clock changes can't reset caps or flip campaigns; dayparting (day-of-week /
  hour restrictions) intentionally remains in local time. Session caps now
  accumulate correctly for the whole app session.
- **Editor: static state resets correctly** when Enter Play Mode Options has
  domain reload disabled.
- **Android: legacy cross-promo config loads from StreamingAssets** via
  `UnityWebRequest` (a direct file check always failed inside the APK).
- Fixed a PlayerPrefs migration edge case where missing legacy float keys
  could be migrated as `0.0`.

### Added

- **Microsoft Store campaign attribution (Windows).** Cold starts on UWP and on
  Store-signed Standalone Windows (MSIX) builds now read the install-time
  campaign id via `Windows.Services.Store.StoreContext` and tag the next
  `first_open` event with the campaign automatically — no host-app glue
  required. Wire mapping reuses the same `attribution_*` fields the SDK already
  populates for Android Play Install Referrer and iOS Apple Search Ads:
  - `attribution_source = "microsoft_store"`
  - `attribution_channel = "ua:microsoft_store"`
  - `attribution_campaign_slug = <cid>`
  - `attribution_campaign = <cid>`
  - `attribution_method = "deterministic"`
  - `touch_type = "click"`

  Falls back to the user's app-license JSON (`customPolicyField1`) for non-MSA
  installs, mirroring Microsoft's documented dual path. Empty cids (organic
  installs, sideloads, non-Store builds) are silently treated as organic.

  - **UWP (`UNITY_WSA`):** zero-config, works out of the box.
  - **StandaloneWindows / StandaloneWindows64 distributed via MSIX through the
    Microsoft Store:** install the `Microsoft.Windows.SDK.Contracts` NuGet
    (≥ 10.0.19041) and the SDK now flips `ENABLE_WINMD_SUPPORT` for you. No
    scripting-define edit required.
  - **Bare-.exe Standalone Windows builds:** no-op, no runtime cost.

- `BoostOps.BoostOpsMicrosoftStoreCampaign` — new public utility. Use
  `GetCachedCampaignId()` for synchronous reads from your own code, or rely on
  the SDK's automatic first-launch capture.
- `BoostOpsEnvironment.GetEnvironment()` now returns `"microsoft_store"` for
  Store-signed Windows builds and `"standalone"` for sideloaded / direct .exe
  builds. `BoostOpsEnvironment.IsMicrosoftStoreInstall()` is a new helper.
- `BoostOpsStoreDetector.DetectWindowsStore()` returns
  `AppStore.WindowsStore` for Store-signed packages instead of always
  `Sideloaded`, fixing cross-promo store-link selection on Windows targets.
- `BoostOpsEventBuilder.CreateAppOpenEvent` and the `BoostOpsAnalyticsContract`
  app-open chain accept optional `attributionSource` and `attributionMethod`
  parameters. Backward compatible — both default to `null`.

### Editor / Build pipeline

- `BoostOpsWindowsWinmdDefine` (`InitializeOnLoad`, modeled on
  `BoostOpsFirebaseDefine`) — auto-syncs the `ENABLE_WINMD_SUPPORT` scripting
  define for the StandaloneWindows target group based on whether the project
  has the `Microsoft.Windows.SDK.Contracts` NuGet installed. Detects via a
  loaded-assembly probe with a file-scan fallback under `Assets/`, so it works
  for NuGetForUnity, manual DLL drops, and `.csproj`-based workflows. Adds
  the define when the package is detected, removes it when stale. UWP is
  untouched (Unity owns `WINDOWS_UWP` for that target).
- `BoostOpsWindowsBuildPreprocessor` (`IPreprocessBuildWithReport`) — runs
  before every UWP and StandaloneWindows build and turns the most likely silent
  misconfiguration into a hard build failure: a project with
  `BoostOpsProjectSettings.microsoftStoreId` populated but no SDK Contracts
  NuGet installed gets aborted at build start with an actionable error
  message. Bare-.exe builds with no `microsoftStoreId` are left alone.

## [1.1.0] - 2026-04-28

### Changed (BREAKING wire change)

- **Purchases now use the dedicated `/v1/purchases` endpoint instead of the generic event log.** This matches the industry pattern (AppsFlyer Purchase Connector / `validateAndSendInAppPurchase`, Adjust `VerifyAndTrackPurchase`, Branch `logEvent(PURCHASE, SKPaymentTransaction)`) and gives revenue events:
  - Idempotency on `(project_id, store, transaction_id)` — replays and reinstalls collapse cleanly.
  - Synchronous bronze persistence on the server — the ack means "durable."
  - A typed wire shape with field-level validation (store enum, ISO 4217 currency, ≤32KB receipt, sandbox flag, sub/trial flags, `original_transaction_id`).
- **`/v1/events` and `/v1/purchases` now share an identical common envelope.** Schema metadata, the four-tier identifier hierarchy (`boostops_id`, `install_id`, `custom_user_id`, `session_id`, plus `install_time_ms`), routing flags (`is_unity_editor`, `is_debug_build`, `is_testflight`, `is_emulator`), the `consent` block, and the device/platform `context` block are populated by a single builder and serialized by a single emitter, so the two endpoints can never drift in what they collect.
- `BoostOps-SDK` no longer emits the `boostops_purchase` event on `/v1/events`. The events client will refuse to enqueue it and log an error pointing at the new path. Only `boostops_impression`, `boostops_click`, `boostops_open`, and `boostops_install_attribution_update` flow through `/v1/events`.
- `IAnalyticsProvider.TrackPurchase` removed from the interface. `BoostOpsAnalyticsContract.TrackPurchase` calls Unity Analytics and Firebase Analytics directly for third-party mirroring; their concrete `TrackPurchase` methods remain in place. `BoostOpsAnalyticsProvider.TrackPurchase` is deleted (purchases no longer go through the BoostOps event provider).

### Added

- `BoostOps.Analytics.BoostOpsPurchaseClient` — dedicated singleton that ships purchases to `POST /v1/purchases`. Per-purchase JSON files under `persistentDataPath/BoostOps/purchases/` give us crash-safe, retry-until-acked durability. Exponential backoff with jitter, capped at 10 minutes. 4xx validation errors are non-recoverable and dropped; 5xx and network errors retry.
- `BoostOps.BoostOpsPurchaseInfo` — typed input for the advanced `BoostOpsAnalyticsContract.TrackPurchase(BoostOpsPurchaseInfo)` overload. Use it when you need subscription/trial flags, original transaction IDs, sandbox overrides, or stable client event IDs across retries.
- `BoostOps.Analytics.BoostOpsCommonPayload` + `BoostOpsCommonPayloadBuilder` + `BoostOpsCommonPayloadJson` — single source of truth for the shared envelope that both endpoints carry. The events serializer's `consent` and `context` rendering now delegates to this module so adding a new envelope field is a one-edit change instead of a two-pipeline change.
- `BoostOps.Analytics.BoostOpsPurchaseRequest` — internal wire-shape mirror of the server's `PurchaseRequest`. Holds the shared `Common` envelope alongside the purchase-specific fields, so `bronze.raw_purchase.raw_payload` ends up structurally identical to `bronze.raw_event.raw_payload` (modulo the purchase-specific tail).

### Removed

- `BoostOpsEventBuilder.CreatePurchaseEvent` and the `EventBuilder.Purchase` factory — dead code now that purchases bypass the event log.
- Purchase-specific install_id recovery branch in `BoostOpsAnalyticsClient.ValidateEventData` — the new client carries the identifier in its own request payload.

### Compatibility

- Public `BoostOpsSDK.TrackPurchase(...)` and `BoostOpsAnalyticsContract.TrackPurchase(...)` signatures are unchanged. Existing app code does not need to be updated.
- The Unity IAP `TrackPurchase(Product)` overload continues to work and now delivers through the new pipeline.

## [1.0.5] - 2026-04-21

- Fix UPM package name to match Unity Asset Store listing (`io.boostops.attribution-sdk`)
- Fix all compile errors for Firebase-only and no-Unity-Services projects
- Fix compile errors when optional Remote Config packages are not installed
- Fix Android dependency resolution (play-services-appset, ads-identifier, basement)

## [1.0.1] - 2026-03-05

- Version bump and package distribution improvements
- Updated package metadata and build pipeline

## [1.0.0] - Initial Release

- Complete mobile attribution platform for Unity
- Install tracking and campaign performance measurement
- Deep link configuration (Universal Links & App Links)
- Built-in cross-promotion for app portfolio growth
- Unity Editor integration with visual workflow
- iOS and Android platform support
- Analytics and event tracking
- Remote config integration
- DLL-protected distribution for IP security
