# 1) Overview
Bold Year is a Flutter mobile app focused on daily guided “micro-actions” across personal growth tracks (mindset, discipline, clarity, etc.), with progress persistence, streak logic, and premium-gated content.

The app follows an MVP approach that favors stability over complexity:
- local-first data (Hive + bundled JSON content)
- Riverpod `StateNotifier` state management
- explicit screen-to-screen navigation with `Navigator`
- a single premium entitlement path via RevenueCat

# 2) Tech Stack
## Core
- Flutter (Dart SDK `^3.10.7`)
- `flutter_riverpod` for app state + dependency injection
- Material 3 UI (`MaterialApp`), plus `google_fonts`

## Content / Data / Storage
- `hive` + `hive_flutter` for local persistence
- `path_provider` included in dependencies (indirectly useful for local storage flows)
- `json_annotation` / `json_serializable` for model serialization support
- `assets/content.json` for bundled tracks/challenges content

## Subscription / Billing
- `purchases_flutter` (RevenueCat SDK)
- Android billing dependency in Gradle: `com.android.billingclient:billing:6.1.0`

## Notifications / Utilities / UI extras
- `flutter_local_notifications`, `timezone`, `flutter_timezone` for daily reminders
- `url_launcher` for opening subscription management and resource links
- `image_picker`, `image_cropper` for profile/avatar editing flows
- `confetti` package is declared (UI celebration package available)

## Package noted but usage not found in `lib/`
- `shared_preferences` is present in `pubspec.yaml`, but direct `SharedPreferences` usage was not found.

# 3) App Architecture
The codebase is organized by feature under `lib/src/features/*` and shared app concerns under `lib/src/core/*`.

Typical module layering:
- `presentation/`: screens, notifiers/controllers, providers
- `domain/`: entities, repository contracts, use cases
- `data/`: datasource/repository implementations

App startup and composition:
- Entry point: `lib/main.dart`
- Core bootstrap: `AppBootstrap.initializeCore()` initializes Hive storage + RevenueCat
- Root app state scope: `ProviderScope`
- Root navigation decision:
  - if `hasOnboarded == false`: intro/onboarding gate
  - else: `MainShellScreen` with 4 tabs (`Home`, `Tracks`, `Tools`, `Profile`)

Navigation style:
- No router package (`GoRouter` etc.) detected
- Imperative `Navigator` + `MaterialPageRoute` navigation

# 4) Data Model & Persistence
## Content model (bundled)
Tracks and challenges are loaded from `assets/content.json`:
- `Track`: id, title, description, lengthDays, `isPremium`, category, imagePath, challenges
- `Challenge`: id, day, title, description, type, templateId, whyItHelps, timeEstimate, materials, resources

Load path:
- `ContentLocalDataSource.loadRaw()` -> `rootBundle.loadString('assets/content.json')`
- `ContentRepositoryImpl.getTracks()` maps JSON into `TrackModel` / `ChallengeModel`
- exposed as `tracksProvider` (`FutureProvider<List<Track>>`)

## User/progress model (persisted)
Hive-backed entities:
- `UserProfile` (`hasOnboarded`, `hasPremium`, points, streak, level, current track/day, etc.)
- `TrackProgress` (active/completed state, current day, completed challenge IDs)
- `BucketListGoal` (dream title, completion state)

Additional persisted values in a generic settings box:
- `lastCompletionDate`
- `completedTodayCount`
- `hasSeenIntro`
- `appVersion`

Persistence strategy:
- `UserProgressNotifier` is source of truth for progress state
- after each mutating action (`toggleChallenge`, `startTrack`, `advanceToNextDay`, onboarding/profile updates, premium flag updates), `_saveState()` persists via repository -> `StorageService`

# 5) Core User Flows
## Onboarding flow
`IntroGateScreen` checks `hasSeenIntro` (storage). After intro pages, user completes profile in `OnboardingScreen`; `completeOnboarding(...)` sets `hasOnboarded=true` in persisted state.

## Main app flow
`MainShellScreen` hosts 4 tabs via `IndexedStack`:
- Home: today’s challenge + quick start + bucket dreams
- Tracks: browse/filter/start/switch tracks
- Tools: templates/utilities, some premium-gated
- Profile: stats, progress, settings, subscription refresh/manage

## Today’s micro-action (selection and completion)
Selection (Home tab):
1. Home reads `tracksProvider` + `userProgressProvider`.
2. `ResolveTodayChallenge` determines status:
   - no active track
   - premium locked
   - track complete
   - ready (returns today’s challenge by matching `currentDay`)
3. If ready, `DailyChallengeCard` opens `ChallengeDetailScreen`.
4. `ShouldAdvanceDay` + `_maybeAdvanceToNextDay()` auto-advances day post-frame when appropriate.

Completion:
1. In `ChallengeDetailScreen`, user taps “Claim Today’s Win”.
2. `CompleteChallenge` calls `UserProgressNotifier.toggleChallenge(...)`.
3. `ToggleChallenge` updates:
   - global completed challenge ID set
   - per-track completed IDs
   - streak and streak bonus points
   - profile points/level
   - `lastCompletionDate` + `completedTodayCount`
4. Updated state is auto-saved to Hive.
5. Optional “Unlock Next Challenge” advances current day.

# 6) RevenueCat Implementation
## Initialization
- Bootstrapped during app startup in `AppBootstrap.initializeCore()` via `InitializeSubscription(RevenueCatService()).call(...)`.
- Android key is configured in code (`androidKey: 'goog_nDOITcBIiFRJfdmQjgVsqhwlevh'`).

## Offerings fetch
- `PremiumPaywallScreen.initState()` triggers `subscriptionNotifier.loadOfferings()`.
- `SubscriptionNotifier` reads offerings from repository -> `RevenueCatService.getOfferings()`.

## Purchase flow
- Paywall CTA calls:
  - `purchasePackage(package)`
  - `syncPurchases()`
  - `getCustomerInfo()`
  - `isPremium(customerInfo)`
- On success, app sets local premium state: `userProgressProvider.notifier.setPremium(true)` and returns to home.

## Entitlement check and product fallback
- Exact entitlement key: `premium` (`RevenueCatService.premiumEntitlementId`).
- `isPremium(...)` returns true if:
  - active entitlement contains `premium`, or
  - active subscription product matches `bold_premium_monthly` (normalized check)

## Premium state sync
- App lifecycle + listener sync in `main.dart`:
  - on app resume -> fetch customer info and update premium state
  - `addCustomerInfoUpdateListener` updates premium reactively
- Profile settings has “Refresh subscription status”, which calls `syncPurchases()` + `getCustomerInfo()` and updates premium state.

## Restore purchases
- `RevenueCatService.restorePurchases()` exists, but a user-facing restore action was **not found** in current UI.
- Recommendation: add a “Restore Purchases” button on `PremiumPaywallScreen` and/or Profile settings.

## UI gating
Premium gating is conditionally rendered using `profile.hasPremium`:
- Track start flow (`TrackSelectionDialog`) blocks premium tracks and routes to paywall
- Home today challenge resolution returns `premiumLocked` for locked active tracks
- Tools list/detail lock premium items and show “Unlock Pro” -> paywall
- Challenge completion on premium tracks is disabled for non-premium users

# 7) Build & Distribution
Confirmed Android build config:
- Application ID: `com.boldyear.app`
- Namespace: `com.boldyear.app`
- Release signing enforced via `android/key.properties`
- Release build type present in `android/app/build.gradle.kts`

Google Play internal testing pipeline documentation was **not found** in repo docs/README (no explicit internal testing runbook, track names, or upload steps found).

Recommended place to add:
- `docs/RELEASE_PROCESS.md` with:
  - `flutter build appbundle --release`
  - Play Console upload steps
  - Internal testing track + tester group process
  - rollout/rollback checklist

# 8) Known Limitations (MVP)
- Restore purchases UI is missing (service method exists, but no exposed screen action found).
- Test coverage is minimal; only the default sample widget test exists and does not reflect current app behavior.
- RevenueCat API keys are currently hardcoded in app bootstrap.
- Data is local-device only (no backend sync/account portability in current implementation).
- Distribution/internal testing operational documentation is not present in repository docs.

# 9) Next Steps
1. Add a visible “Restore Purchases” action on paywall + profile settings.
2. Replace hardcoded subscription keys with environment/config injection.
3. Add focused tests for:
   - `ToggleChallenge` streak/points behavior
   - `ResolveTodayChallenge` status transitions
   - subscription premium sync and UI gating
4. Create `docs/RELEASE_PROCESS.md` for Google Play internal testing and release SOP.
5. Expand analytics/error logging around purchase and entitlement-refresh failure states.
