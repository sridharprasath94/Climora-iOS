# CLAUDE.md — Climora iOS

Project-specific engineering instructions. These rules are derived from the actual codebase (read directly, not inferred from folder names) and take precedence over generic iOS advice.

## 1. Project Overview

Climora is a single-screen iOS weather app: search by city name or use device location, see current conditions plus a 3-day forecast, backed by [WeatherAPI.com](https://www.weatherapi.com) (**free plan** — see §7).

- **Language**: Swift 5.0 (`SWIFT_VERSION = 5.0` in `project.pbxproj`)
- **Min iOS**: the target-level build setting is `IPHONEOS_DEPLOYMENT_TARGET = 26.0`, which overrides the project-level `13.0`. The real minimum is **iOS 26.0** — `Readme.md`'s "iOS 17.0+" is stale and should not be trusted.
- **Frameworks**: UIKit, Combine, CoreLocation, Foundation, URLSession. No third-party dependencies (no SPM/CocoaPods/Carthage packages are configured).
- **Architecture**: Clean Architecture (Domain / Data / Presentation / App) + MVVM.
- **Bundle id**: `co.flash.Climora`. Single target `Climora`, single scheme `Climora` (product internally still named `Clima` — a harmless leftover from an earlier project rename; not worth "fixing" opportunistically).
- **Persistence**: none. No Core Data, no caching layer — every screen load/search is a live network call.

## 2. Project Structure

```
Climora/
├── App/            Composition root: AppConfig (reads .xcconfig-backed Info.plist keys),
│                    AppContainer (manual DI/wiring), AppDelegate, SceneDelegate
├── Core/Constants/  AppTheme (day/night → background image), AppColors (dynamic light/dark
│                    UIColor), Constants (storyboard name/identifier)
├── Data/
│   ├── DTO/         WeatherDTO, ForecastResponseDTO — Codable wire models + toDomain() mapping
│   ├── Network/     APIClientProtocol/APIClient (URLSession JSON client), APIError, EndPoint
│   ├── Repositories/WeatherRepositoryImpl — implements the Domain repository protocol
│   └── Services/    CoreLocationService — CLLocationManager wrapped as Combine publishers
├── Domain/
│   ├── Entities/    Weather, ForecastDay — plain Swift, zero UIKit/networking imports
│   ├── Error/       DomainError — framework-free error enum
│   ├── Repositories/WeatherRepository — protocol only
│   └── UseCases/    FetchCurrentWeatherUseCase, FetchForecastUseCase
├── Presentation/
│   ├── DomainError+Presentation.swift  — DomainError → user-facing message
│   └── Weather/
│       ├── View/    WeatherViewController (+Alerts, +Delegates extensions), ForecastCell
│       └── ViewModel/ WeatherViewModel
└── Resources/       Assets.xcassets (AppIcon, backgrounds, colors)
```

There is currently no `Tests/` directory or test target (§11).

## 3. Architecture Rules

The established call chain is:

```
WeatherViewController → WeatherViewModel → {Fetch*Use Case} → WeatherRepository (protocol)
    → WeatherRepositoryImpl → APIClientProtocol/APIClient → EndPoint → DTO → toDomain()
```

- ViewControllers (`WeatherViewController` and its extensions) must only bind to `WeatherViewModel`'s `@Published` state and call its public methods (`fetchCurrentWeather(for:)`, `requestLocation()`). They must never talk to `WeatherRepository`, `APIClient`, or `CoreLocationService` directly.
- `WeatherViewModel` holds no networking/UIKit-layout logic — it only orchestrates use cases and location events into published state.
- Use cases (`FetchCurrentWeatherUseCase`, `FetchForecastUseCase`) are thin: they exist to give business operations a name and a seam for testing/mocking, not to hold extra logic. Don't collapse them into the repository or ViewModel.
- `WeatherRepository` is a protocol in Domain; `WeatherRepositoryImpl` (Data) is the only conformer and is also where `APIError → DomainError` translation happens (`toDomainError()`).
- DTOs (`WeatherDTO`, `ForecastResponseDTO`, and their nested types) stay in `Data/DTO`. Never let a DTO type leak into Domain or Presentation — map to `Weather`/`ForecastDay` at the repository boundary via the existing `toDomain()`/`toDomainForecast()` extensions.
- Domain entities (`Weather`, `ForecastDay`, `DomainError`) must stay free of `UIKit`/`Combine`/networking imports. `WeatherTheme`/`AppTheme` mapping in `Weather.swift` is the one existing exception (a `WeatherTheme.appTheme` computed property) — don't extend this pattern further; presentation-only formatting belongs in Presentation, not Domain.
- Networking (`APIClient`, `APIError`, `EndPoint`) stays in `Data/Network`. `AppConfig` (App layer) is the single place that reads `Info.plist` for `WEATHER_API_KEY`/`WEATHER_BASE_URL`.
- Dependency injection is manual constructor injection wired in `AppContainer` (`App/AppContainer.swift`) using `private lazy var`. There are no singletons, no service locators, no property-wrapper DI frameworks — keep it that way. If a concrete type's initializer changes, update `AppContainer` accordingly.
- Avoid introducing circular dependencies between layers (Domain must never import Data or Presentation).
- Don't add abstractions (protocols, factories, coordinators) that nothing in this codebase currently needs. This is a one-screen app — don't build for hypothetical future screens.

## 4. State Management Rules

`WeatherViewModel` uses **two independent `@Published private(set)` enums**, not a single combined struct:

```swift
@Published private(set) var weatherState: WeatherState   // .idle/.loading/.success(Weather)/.permissionDenied/.error(String)
@Published private(set) var forecastState: ForecastState // .idle/.loading/.success([ForecastDay])/.error
```

This is the established pattern — weather and forecast are fetched in parallel and fail independently, so they deliberately have separate state machines. Preserve this split; don't merge them into one `State` struct, and don't add new standalone `@Published` properties that duplicate information already representable in these enums. If a new piece of view state doesn't fit either existing enum, add a case to the relevant enum rather than a new independent property.

## 5. Swift Concurrency Rules

- All repository/use case/network calls are `async throws` — this is the only concurrency style used for I/O in this codebase. Don't introduce Combine publishers as an alternative path for new API calls.
- `WeatherViewModel` is `@MainActor`-isolated (class-level `@MainActor`). Any new ViewModel-adjacent code that touches its state must run on the main actor.
- Combine is reserved for two specific things: exposing ViewModel state to the view (`@Published`, subscribed via `sink` in the ViewController) and bridging `CLLocationManagerDelegate` callbacks into a publisher (`CoreLocationService`). Don't use Combine operators to chain network requests — use `async/await` for that.
- Parallel work follows the existing pattern in `WeatherViewModel.fetchCurrentWeather`/`fetchByCoordinates`: two separate `Task {}` blocks, each with its own `do/catch`, so the weather and forecast fetches fail independently and neither cancels the other. Prefer this established pattern over introducing `async let`/`TaskGroup` unless there's a concrete reason the existing pattern doesn't fit.
- Do not introduce `DispatchQueue`-based concurrency; `receive(on: DispatchQueue.main)` is already used for Combine subscriptions and is fine to keep, but new async work should use structured `Task`/`await`, not GCD.

## 6. Networking Rules

- `APIClientProtocol`/`APIClient`: generic `request<T: Decodable>(_:) async throws -> T`. Responsible for performing the `URLRequest`, validating the HTTP status (`validate(response:)`), and decoding JSON. Status 403 maps to `.rateLimitExceeded`; other non-2xx codes map to `.invalidStatusCode`.
- `EndPoint` (conforms to `APIRequest`) is responsible **only** for URL/query construction — one enum case per API operation (`currentWeatherByCity`, `currentWeatherByCoordinates`, `forecastByCity`, `forecastByCoordinates`). Add new endpoints here, not as ad hoc URL building elsewhere.
- DTO decoding: each DTO (`WeatherDTO`, `ForecastResponseDTO`, etc.) is `Codable` with explicit `CodingKeys` where the wire format uses snake_case; the client's `JSONDecoder` uses `keyDecodingStrategy = .useDefaultKeys` (i.e. relies on explicit `CodingKeys`, not automatic snake-case conversion) — keep that convention when adding fields.
- Error mapping: `APIError` (Data) → `DomainError` (Domain) happens exclusively in `WeatherRepositoryImpl.toDomainError()`. Don't let `APIError` leak past the repository boundary.
- `AppConfig.Weather.apiKey`/`baseURL` read from `Info.plist` and `fatalError()` if missing/invalid — this is intentional fail-fast behavior for a build-time misconfiguration (a missing xcconfig value), not something to soften with optional fallbacks.
- **Known debt, do not extend**: `APIClient.request` currently `print()`s the decoding type and the full raw JSON response body on every call. This is a pre-existing debug leftover. Don't add more `print`-based request/response logging elsewhere, and don't treat this as license to log sensitive data (e.g. location coordinates) in new code.

## 7. API Usage / Rate Limiting (WeatherAPI Free Plan)

This project uses a **free WeatherAPI.com plan**. This constrains what's acceptable to build:

- Minimize the number of API requests. Never poll on a timer unless a feature explicitly requires it and the user has confirmed that trade-off.
- Avoid duplicate requests for the same query (e.g. don't re-fetch on every keystroke — debounce search input if adding live search).
- Reuse an already-fetched response for the current screen state instead of re-requesting (e.g. don't fetch weather and forecast twice if one already succeeded and only the other needs a retry).
- Do not use endpoints/parameters that require a paid WeatherAPI tier (e.g. historical data, extended forecast beyond what the free plan allows, air quality/alerts if gated).
- If a requested feature needs a WeatherAPI capability unavailable on the free plan, **stop and explain the limitation** before implementing a workaround or a paid-tier call.
- Never hard-code an API key in source. The only sanctioned path is `Config.xcconfig` → `Info.plist` build substitution → `AppConfig.Weather.apiKey`.

## 8. Configuration & Secrets

- `Config.xcconfig` — **not tracked in git** (excluded via `.gitignore`, confirmed absent from git history). Holds the real `WEATHER_API_KEY` and `WEATHER_BASE_URL`. Never commit this file, never print/log its contents, never paste its contents into commit messages, PR descriptions, or chat output.
- `Config.xcconfig.example` — tracked, placeholder values only (`WEATHER_API_KEY = YOUR_API_KEY_HERE`). Keep this in sync with whatever keys `Config.xcconfig` actually needs, but only with placeholder values.
- `Info.plist` — has `WEATHER_API_KEY`/`WEATHER_BASE_URL` entries that resolve to `$(WEATHER_API_KEY)`/`$(WEATHER_BASE_URL)` build settings, which come from the xcconfig via `baseConfigurationReference` on the Debug/Release build configurations.
- `AppConfig.swift` (`App/AppConfig.swift`) — the only code that should read these two `Info.plist` keys. Everything else should get the key/URL through this type.
- Gotcha: `Config.xcconfig`'s base-URL line uses `$()` inside the `https://` scheme to stop xcconfig's parser from treating `//` as a comment start. If you ever hand-edit that file, preserve that escaping or the build setting will silently truncate.
- Never expose secrets in Swift source, git history, `Readme.md`/`CLAUDE.md`, tests, logs, or screenshots.

## 9. UI Rules

- UIKit only. Do not introduce SwiftUI unless the user explicitly asks for it.
- The screen is built from a mix of one storyboard (`Presentation/Weather/View/Base.lproj/WeatherViewController.storyboard`, providing `@IBOutlet`s and the base layout) plus a substantial amount of programmatic UIKit added in `WeatherViewController.setupProgrammaticViews()` (detail card, forecast card/table, condition/region labels). Follow this existing split rather than moving everything to one style.
- Colors: use `AppColors` (`Core/Constants/Colors.swift`) — dynamic `UIColor { traits in ... }` values that already handle light/dark mode. Don't hardcode new `UIColor` literals for text/surfaces on the weather screen; add a new `AppColors` case if a new color is needed.
- Theming: `AppTheme`/`WeatherTheme` (day/night) drive the background image (`day_image`/`night_image` in `Assets.xcassets`). Reuse this mapping for any new weather-condition-driven visuals rather than inventing a parallel system.
- Dark mode / trait changes: the existing pattern is `registerForTraitChanges([UITraitUserInterfaceStyle.self])` (iOS 17+ API, consistent with the real min-iOS of 26.0) to reapply colors — follow this pattern in any new view/cell that needs to react to appearance changes (see `ForecastCell.registerTraitObserver()` for the per-cell version).
- Accessibility/Dynamic Type: current code uses fixed `UIFont.systemFont(ofSize:weight:)` throughout, not Dynamic Type-scaling fonts. This is existing behavior, not a rule to actively work around — but don't make it worse by hardcoding even more one-off font sizes than necessary; prefer reusing existing label styles.
- Loading/error states are modeled as `WeatherState`/`ForecastState` cases and rendered via existing mechanisms: `showErrorToast(_:)` for transient errors, `showLocationPermissionAlert()` for permission issues, `UIActivityIndicatorView` (`forecastLoadingIndicator`) for the forecast card. Reuse these rather than adding new alert/toast styles.
- Reusable components: `ForecastCell` is the only custom reusable cell — extend it rather than duplicating its layout code for similar list rows.

## 10. Error Handling Rules

- Preserve the existing pipeline: `APIError` (Data) → `DomainError` (Domain, framework-free) → `DomainError.message` (Presentation, `DomainError+Presentation.swift`) → shown via `WeatherState.error(String)`/`ForecastState.error`.
- Presentation code must only ever show `DomainError.message` (or `.permissionDenied` handling) to the user — never a raw `Error.localizedDescription` or an underlying `URLError`/`DecodingError`.
- No force unwraps for anything that can plausibly fail at runtime (network data, user input, optional API fields). The codebase currently has none in application logic; keep it that way. `fatalError()` is reserved for genuine programmer/build-configuration errors (missing xcconfig values, failed storyboard instantiation), not for handleable runtime conditions.
- Don't add `print()`-based error handling in new code. The existing `print()` calls in `APIClient` and `CoreLocationService` (§6, and `CoreLocationService.locationManager(_:didFailWithError:)`) are known debt — don't copy the pattern elsewhere, and feel free to note it if asked to touch those files, but don't do a drive-by cleanup unless asked.
- Never expose implementation details (stack traces, raw JSON, HTTP status codes) in user-facing UI.

## 11. Testing Rules

- **There is currently no test target in this project** (`project.pbxproj` has one `PBXNativeTarget`; the shared scheme has `shouldAutocreateTestPlan = YES` but no testable references, and there is no `*Tests` group anywhere in the tree). Before writing any unit tests, the first step is adding a proper unit test target to the Xcode project — don't assume one exists.
- Once a test target exists, mocking is straightforward because every collaborator is already a protocol: `APIClientProtocol`, `WeatherRepository`, `LocationService`. Write fakes/mocks against these protocols rather than subclassing concrete types.
- Repository tests: exercise `WeatherRepositoryImpl` against a fake `APIClientProtocol` to verify `APIError → DomainError` mapping.
- Use case tests: exercise `FetchCurrentWeatherUseCase`/`FetchForecastUseCase` against a fake `WeatherRepository`.
- ViewModel tests: exercise `WeatherViewModel` against fake use cases and a fake `LocationService`, asserting on the published `weatherState`/`forecastState` sequences.
- Never make real network calls to WeatherAPI in tests, and never use the real API key (from `Config.xcconfig`) in test code — tests must run against fakes/mocks only, both for determinism and to avoid burning free-plan request quota (§7).

## 12. Git Rules

- `Config.xcconfig` must never be committed (already correctly gitignored — keep it that way; if you ever see it staged, unstage it and flag it rather than committing).
- `project.pbxproj` is a required, hand-meaningful file (no SPM manifest exists) — changes to it when adding/removing files are expected and should be committed, not avoided.
- Keep commits focused on the requested change; don't bundle unrelated refactors or drive-by fixes of the known issues in §13 into an unrelated feature commit.
- Don't rewrite git history or force-push unless explicitly asked.
- Follow the existing lightweight flow visible in history (feature branches merged via PR into `main`); don't invent a different branching model.

## 13. Build Rules — VERY IMPORTANT

There is one project, one scheme, no workspace with content:

- **Project**: `Climora.xcodeproj` (no `.xcworkspace` with real content to prefer)
- **Scheme**: `Climora`
- **Configuration**: `Debug` for iteration, `Release` for archive validation
- **Destination**: an iOS Simulator (no signing team configured, so device destinations will fail to codesign in this environment)

Deterministic build command confirmed to work in this environment:

```bash
xcodebuild -project Climora.xcodeproj -scheme Climora \
  -destination 'platform=iOS Simulator,name=iPhone 17,OS=26.5' \
  -configuration Debug build
```

(Substitute an available simulator from `xcodebuild -project Climora.xcodeproj -scheme Climora -showdestinations` if `iPhone 17`/`OS=26.5` isn't installed.)

Rules:
1. After any non-trivial code change, build with the command above (or the equivalent for whatever destination is available).
2. Fix all compiler errors, syntax errors, type errors, and concurrency/actor-isolation errors before considering the task done.
3. Fix warnings that your change introduced. Pre-existing warnings unrelated to your change are not something to silently fix mid-task (see §18 — smallest appropriate change).
4. Rebuild after every fix; repeat until `** BUILD SUCCEEDED **`.
5. Do not report a task complete on a red build, and do not just say "there's a build error" — investigate the actual compiler output and fix it.
6. The build already includes a SwiftLint run-script phase (`swiftlint --config .swiftlint.yaml || true`) — it currently reports 0 violations across 26 files. It will not fail the build on its own (`|| true`), so treat any new SwiftLint warnings in the build log as something to fix, not something the build will catch for you.
7. Distinguish **CODE ERROR** (compiler diagnostics pointing at your change) from **ENVIRONMENTAL ERROR** (e.g. requested simulator/OS not installed, missing signing identity for a device destination, Xcode/toolchain issue) — report environmental errors as such rather than attempting code changes to work around them.

## 14. Validation After Major Changes

For any significant change:

1. Build (per §13).
2. If a test target exists by then, run its tests (`xcodebuild test` with the same project/scheme).
3. If the build or tests fail: investigate → fix → rebuild → repeat until green. Do not stop after the first failure.
4. Only then consider the change complete.

## 15. Don't Break Existing Functionality

- Before modifying `WeatherRepository`, `APIClientProtocol`, or `LocationService`, check every conformer and every call site — `AppContainer` wires concrete types to these protocols by hand, with no factory/DI-framework indirection, so a signature change requires updating `AppContainer` plus the concrete implementation plus the protocol.
- Preserve public shapes (protocol method signatures, `WeatherViewModel`'s public API) unless the task requires changing them; if you do change them, update every call site in the same change and rebuild.
- Don't rewrite the existing Clean Architecture/MVVM split "because MVI/TCA/etc. would be theoretically nicer" — this is a deliberate, working architecture (see `Readme.md`'s own description, corroborated by reading the code).

## 16. Dependency Rules

The project currently has **zero third-party dependencies** — everything is built on Apple frameworks (UIKit, Combine, CoreLocation, Foundation, URLSession). Before adding any dependency:

- Is it actually necessary, or can `URLSession`/Combine/Foundation already do this (as they currently do for everything)?
- Does it work with a min deployment target of iOS 26.0?
- Is it actively maintained and free of licensing concerns?
- Does it meaningfully reduce complexity for a one-screen app, or just add a dependency for its own sake?

Given the app's small scope, the bar for adding a dependency should be high — prefer Apple frameworks.

## 17. Code Style

Derived from the actual source:

- `final class` for concrete implementation types (`APIClient`, `WeatherRepositoryImpl`, `FetchCurrentWeatherUseCase`, `CoreLocationService`, `WeatherViewModel`, `ForecastCell`). Non-final only where a type is intentionally subclassed by UIKit machinery (`WeatherViewController` itself is `class`, not `final`, since it's instantiated via storyboard/`Self`-returning factory).
- Protocol-first for every injected dependency: `APIClientProtocol`, `WeatherRepository`, `LocationService`, `APIRequest`. New collaborators that cross a layer boundary should follow this pattern.
- `// MARK: -` section comments are used consistently to divide files (e.g. `// MARK: - Errors`, `// MARK: - Private Helpers`) — keep using them in new/edited files of similar size.
- `enum` used for pure namespacing with no cases (`AppConfig`, `Constants`), and as real value types with cases for state/error modeling (`WeatherState`, `ForecastState`, `DomainError`, `APIError`, `EndPoint`).
- Access control: most types default to `internal` (no explicit `public`, single-module app); dependencies inside a type are `private let`/`private lazy var`.
- Large view controllers are split by concern via extensions in separate files (`WeatherViewController+Alerts.swift`, `WeatherViewController+Delegates.swift`) rather than one large file — follow this when a view controller grows.
- Trailing commas in multiline array/argument literals are enforced by SwiftLint's opt-in `trailing_comma` rule (`mandatory_comma: true`) — include them.
- File header comments (`//  FileName.swift`, author, date) appear on older files; newer files (e.g. `ForecastDTO.swift`, `WeatherRepositoryImpl.swift`) omit them. Either is acceptable; don't mass-add or mass-remove headers as a drive-by change.

## 18. Refactoring Rules

1. Understand the current implementation and why it's shaped the way it is (check this file's architecture notes first).
2. Identify the specific problem being solved.
3. Explain the proposed improvement and its trade-offs before making a broad change.
4. Make the smallest change that addresses the problem — don't refactor unrelated code while implementing a feature or fixing a bug.
5. Build (§13) immediately after.
6. Verify behavior (manually via simulator, and via tests once a test target exists).

## 19. Decision-Making Rule

If a requested approach is technically inferior, architecturally inconsistent with the Clean Architecture/MVVM split above, unnecessarily complex, or contradicts established Swift/iOS best practices:

1. Stop before implementing it as-is.
2. Explain the specific problem with the requested approach.
3. Explain the recommended alternative, grounded in this codebase's existing patterns.
4. Explain the trade-offs.
5. Ask for confirmation if the change would materially alter the architecture (e.g. introducing SwiftUI, a new DI framework, Core Data, or collapsing the layer separation).

Making the code compile is not sufficient — changes should hold up as professional iOS engineering, consistent with what's already here.

---

## Appendix: Known Issues Discovered During Analysis (2026-09-04)

These are pre-existing, not something to silently fix while working on unrelated tasks — but they're worth knowing about and flagging if you touch the relevant file:

1. **Readme.md says "iOS 17.0+"**, but the target-level `IPHONEOS_DEPLOYMENT_TARGET` is actually `26.0` (project-level is `13.0`, but the target-level override wins). The Readme should eventually be corrected.
2. **`APIError.rateLimitExceeded.errorDescription`** reads `"GitHub API rate limit exceeded. Please try again later."` — a copy-paste leftover; this app talks to WeatherAPI, not GitHub.
3. **`APIClient.request`** unconditionally `print()`s the decoding type and the full raw JSON response body on every network call — a debug leftover left in production code.
4. **`CoreLocationService.locationManager(_:didFailWithError:)`** only `print()`s the error; there's no user-facing handling for a location fetch failure beyond the separate permission-denied path.
5. **No test target exists** in the Xcode project at all.

## Appendix: Baseline Build Result (2026-09-04)

```
xcodebuild -project Climora.xcodeproj -scheme Climora \
  -destination 'platform=iOS Simulator,name=iPhone 17,OS=26.5' \
  -configuration Debug build
```

Result: **BUILD SUCCEEDED**. SwiftLint run-script phase reported 0 violations across 26 files. No application code was modified to achieve this — this is the actual current state of `main`.
