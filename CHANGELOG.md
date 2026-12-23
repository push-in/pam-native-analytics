# Changelog

## Unreleased

### Documentation

- README: the PAM Native row of the requirements table says 1.53.1 to < 2.0.0, the range of
  `pam-native.plugin.json`. It said 1.0.0 to < 2.0.0, so a project on an older core read that the
  plugin was compatible and Composer and `pam` refused it (push-in/pam-team#147).

## 0.1.2 - 2026-12-14

- Android: the plugin requires `androidx.datastore:datastore-preferences` 1.2.1 (and so the whole
  DataStore group). `firebase-common` 22.2.0 brings 1.1.7, whose
  `libdatastore_shared_counter.so` ends its RELRO segment off a 16 KB boundary, so
  `pam mobile build` warned about RELRO on 16 KB page devices for every app with this plugin.
  The 1.2.1 library passes the check. Nothing changes in the plugin's API or behaviour.

## 0.1.1 - 2026-11-17

- Android 7.0/7.1 support: the plugin declares minSdk 24 and every newer Android API it uses has a version check and fallback. Requires PAM Native 1.53.1 or later.

## 0.1.0 - 2026-10-27

- `Analytics::setConsent()`, `setCollectionEnabled()`, `logEvent()` and
  `setScreen()` over Firebase Analytics on Android (Kotlin) and iOS (Swift,
  FirebaseAnalyticsCore through SPM).
- No advertising identifiers on either platform. Collection starts disabled.
  Without Firebase configuration every call is a silent no-op.
- Checked against firebase-ios-sdk 12.17.0 (`FirebaseAnalyticsCore` exists and
  links `GoogleAppMeasurementCore`, without IdentitySupport) and the Android
  `FirebaseAnalytics.setConsent(Map<ConsentType, ConsentStatus>)` API.
- Documented the IDFA conflict with `pam-native-firebase` (its
  `FirebaseAnalytics` product brings IDFA support back on iOS).
- Declares `WAKE_LOCK`, which `FirebaseAnalytics.getInstance` needs (Android lint
  `MissingPermission`).
- Compiled against the PAM Native host build: Kotlin with lint as errors, and
  Swift for the iOS Simulator with firebase-ios-sdk 12.17.0 (no IdentitySupport
  or AdSupport linked).
