## 4.0.1 (28th December 2026)
### Fixes
- **The Facebook SDK can now be version 17, 18 or 19** (was 17 only). With 4.0.0, Swift Package Manager failed with "Dependencies could not be resolved" in any app that also needs Facebook SDK 18 or 19 (for example through `facebook_app_events`), even if the app doesn't use `OtplessBMFacebook`.
- **Google Sign-In can now be version 9 or 10** (was 9 only). With 4.0.0, Swift Package Manager also failed to resolve in apps that use Firebase 13 or need Google Sign-In 10, even if the app doesn't use `OtplessBMGoogle`.

### Changes
- **OtplessBM 4.x is available through Swift Package Manager only.** The `OtplessBM.podspec` in the 4.0.0 GitHub repo is removed. Apps on CocoaPods stay on 3.1.1.
- The "Facebook / Google support not installed" errors now name only the Swift Package Manager product to add.

### Notes
- **Use Facebook SDK 19.1.0 or newer if you are on 18.1.0 or later.** Facebook SDK 18.1.0 to 19.0.1 has a bug, fixed by Facebook in 19.1.0, that can stop an app from launching on iOS 17 and 18 after an App Store update ([facebook-ios-sdk #3997](https://github.com/meta/facebook-ios-sdk/issues/3997)). Check the `facebook-ios-sdk` version in your app's `Package.resolved`.

No public API changes.

## 4.0.0 (18th December 2026)
### Breaking changes
- OtplessBM now ships as a prebuilt, static binary (`OtplessBM.xcframework`) instead of source code. The existing public API is unchanged.
- Minimum iOS version is now **15.0** (was 13.0).
- Minimum Xcode version is now **26.6**.
- Swift Package Manager: Facebook and Google login now need our add-on products. Adding the Facebook or Google SDK package to your app is no longer enough: add `OtplessBMFacebook` and/or `OtplessBMGoogle` next to `OtplessBM` (they bring in the Facebook / Google SDKs).
- CocoaPods: a pod of your own that depends on OtplessBM must set `static_framework = true`.

### Features
- **Outbound SMS SIM binding.** When SMS binding is enabled for your app in the OTPLESS dashboard and the backend answers a phone sign-in with `SIM_BINDING`, the SDK runs the flow inside the normal `start(withRequest:)` call: your app gets `INITIATE` (`authType: SIM_BINDING`), the SDK opens the message composer with a one-time token, then `DELIVERY_STATUS` and `ONETAP` (or a `VERIFY` error with `errorCode`, `authType` and `retryable`). Nothing changes for apps without SMS binding enabled.
- **iOS 27 SIM check.** New public API: `checkSimBinding()` returns `bound`, `notBound` or `unknown` (with a reason) for the number the SDK last bound; `requestNumberStatusPermission(phoneNumber:)` asks Apple's permission to check a number; `setSimBindingListener(intervalSeconds:listener:)` / `removeSimBindingListener()` report changes; `setUpiEntitlementDeclared(_:)` declares the UPI Device Validation entitlement. Before iOS 27 these answer `SIM_CHECK_NOT_SUPPORTED`. Switching a line off in Settings doesn't change the result; removing the SIM or eSIM does.
- **OTP with SIM bind (`OTP_BIND`, iOS 27)**: with a code sent on the `OTP_BIND` delivery channel, the SDK settles Apple's permission to check the number before your app is told to show the OTP screen; with SMS binding enabled, intents also carry a device context so the backend can route iOS flows.

### Fixes
- A transaction the backend ended as `FAILED` is no longer reported as a sign-in: the app gets `AUTH_TERMINATED` with the backend's reason instead of `ONETAP`.
- The status poll always ends with an answer (a refused status call or a timeout ends with `AUTH_TERMINATED`) instead of leaving the app waiting.

### Changes
- CocoaPods subspecs are unchanged (`OtplessBM/Core`, `OtplessBM/FacebookSupport`, `OtplessBM/GoogleSupport`).
- When Facebook or Google support is missing, the error now names both the CocoaPods subspec and the Swift Package Manager product to add.
- All public enums are `@frozen`: a `switch` over them needs no `@unknown default`, in Swift 5 and Swift 6 language mode.
- SDK debug logs appear in your app's debug builds and the Simulator, and are off in App Store, TestFlight and ad-hoc builds.
- `OtplessEventIO` is built into the binary and is no longer a separate dependency.
- Swift Package Manager now includes Apple's privacy manifest (`PrivacyInfo.xcprivacy`); CocoaPods already did.

### Notes
- Includes the features of the source SDK up to 3.2.0 (SMS SIM binding, the iOS 27 SIM check). The binary is iOS-only.
