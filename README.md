# OTPLESS iOS Headless SDK

The OTPLESS iOS Headless SDK lets you add passwordless authentication (OTP, magic link, WhatsApp, silent network authentication, social logins and passkeys) to your iOS app with your own user interface.

The SDK is distributed as a prebuilt, static binary (`OtplessBM.xcframework`).

For the full integration guide, see the [OTPLESS iOS Headless SDK documentation](https://otpless.com/docs/frontend-sdks/app-sdks/ios/new/headless/headless).

## Requirements

- **iOS 15.0** or later
- **Xcode 26.6** or later

## Installation

### Swift Package Manager

1. In Xcode, choose **File > Add Package Dependencies…**
2. Enter the repository URL:

   ```
   https://github.com/otpless-tech/otpless-headless-iOS-sdk-release
   ```

3. Choose **Exact Version** `4.0.0` (or **Up to Next Major Version** from `4.0.0`).
4. Add the products your app needs:

   | Product | Add it when |
   |---|---|
   | `OtplessBM` | always (the SDK) |
   | `OtplessBMFacebook` | you use native Facebook login (brings in the Facebook SDK) |
   | `OtplessBMGoogle` | you use native Google sign-in (brings in Google Sign-In) |

### CocoaPods

Add the SDK to your `Podfile`:

```ruby
# Core only
pod 'OtplessBM/Core', :git => 'https://github.com/otpless-tech/otpless-headless-iOS-sdk-release.git', :tag => '4.0.0'

# Optional: native Facebook login and/or Google sign-in
pod 'OtplessBM/FacebookSupport', :git => 'https://github.com/otpless-tech/otpless-headless-iOS-sdk-release.git', :tag => '4.0.0'
pod 'OtplessBM/GoogleSupport', :git => 'https://github.com/otpless-tech/otpless-headless-iOS-sdk-release.git', :tag => '4.0.0'
```

Then run:

```bash
pod install
```

OtplessBM is a static framework. If a pod of your own depends on OtplessBM, set `s.static_framework = true` in its podspec.

## Integration

1. **Configure `Info.plist`**

   ```xml
   <key>CFBundleURLTypes</key>
   <array>
       <dict>
           <key>CFBundleURLSchemes</key>
           <array>
               <string>otpless.YOUR_APP_ID_IN_LOWERCASE</string>
           </array>
           <key>CFBundleTypeRole</key>
           <string>Editor</string>
           <key>CFBundleURLName</key>
           <string>otpless</string>
       </dict>
   </array>
   <key>LSApplicationQueriesSchemes</key>
   <array>
       <string>whatsapp</string>
       <string>otpless</string>
       <string>gootpless</string>
       <string>com.otpless.ios.app.otpless</string>
       <string>googlegmail</string>
   </array>
   ```

   Replace `YOUR_APP_ID_IN_LOWERCASE` with your App ID from the OTPLESS dashboard, in lowercase.

2. **Handle the redirect** in your `AppDelegate`:

   ```swift
   func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
       if Otpless.shared.isOtplessDeeplink(url: url) {
           Task(priority: .userInitiated) {
               await Otpless.shared.handleDeeplink(url)
           }
       }
       return true
   }
   ```

3. **Initialise the SDK** and set the response delegate:

   ```swift
   import OtplessBM

   class YourViewController: UIViewController, OtplessResponseDelegate {
       override func viewDidLoad() {
           super.viewDidLoad()
           Otpless.shared.initialise(withAppId: "YOUR_APP_ID", vc: self)
           Otpless.shared.setResponseDelegate(self)
       }

       func onResponse(_ response: OtplessResponse) {
           // Handle the authentication response
       }
   }
   ```

   Replace `YOUR_APP_ID` with your App ID from the OTPLESS dashboard.

See the [documentation](https://otpless.com/docs/frontend-sdks/app-sdks/ios/new/headless/headless) for starting authentication, the response types, and the Facebook / Google setup.

## Facebook and Google login

Native Facebook login and Google sign-in are optional add-ons (`OtplessBMFacebook` / `OtplessBMGoogle` in Swift Package Manager, `OtplessBM/FacebookSupport` / `OtplessBM/GoogleSupport` in CocoaPods). Without the add-on, the SDK returns an error saying which product or subspec to add.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

See [LICENSE](LICENSE).
