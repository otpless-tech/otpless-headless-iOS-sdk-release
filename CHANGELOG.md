## 4.0.0 (17th December 2026)
### Breaking changes
- OtplessBM now ships as a prebuilt, static binary (`OtplessBM.xcframework`) instead of source code. The public API is unchanged.
- Minimum iOS version is now **15.0** (was 13.0).
- Minimum Xcode version is now **26.6**.
- Swift Package Manager: Facebook and Google login now need our add-on products. Adding the Facebook or Google SDK package to your app is no longer enough: add `OtplessBMFacebook` and/or `OtplessBMGoogle` next to `OtplessBM` (they bring in the Facebook / Google SDKs).
- CocoaPods: a pod of your own that depends on OtplessBM must set `static_framework = true`.

### Changes
- CocoaPods subspecs are unchanged (`OtplessBM/Core`, `OtplessBM/FacebookSupport`, `OtplessBM/GoogleSupport`).
- When Facebook or Google support is missing, the error now names both the CocoaPods subspec and the Swift Package Manager product to add.
- All public enums are `@frozen`: a `switch` over them needs no `@unknown default`, in Swift 5 and Swift 6 language mode.
- SDK debug logs appear in your app's debug builds and the Simulator, and are off in App Store, TestFlight and ad-hoc builds.
- `OtplessEventIO` is built into the binary and is no longer a separate dependency.
- Swift Package Manager now includes Apple's privacy manifest (`PrivacyInfo.xcprivacy`); CocoaPods already did.

