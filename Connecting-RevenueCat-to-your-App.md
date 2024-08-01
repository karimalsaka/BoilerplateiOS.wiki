After adding your iOS app to your RevenueCat project, go to `MyApp.swift`. Uncomment line 9 and plug in your API Key into the `Purchases.configure(withAPIKey:)` call.

Next, go to `PurchasesManager`. You'll notice some lines have been commented out, this is to allow the project to build without crashing due to not passing a valid RevenueCat API key in the step above. Delete everything in the file and replace it with the following code:

```
import Foundation
import RevenueCat

enum PurchasesError: Error {
    case userCancelledPurchase
    case unknownPurchasesError
}

final class PurchasesManager: NSObject {
    static let shared = PurchasesManager()
    let purchases = Purchases.shared
    
    private override init() {}

    func loginUser(uid: String) async throws {
        let (_, _) = try await Purchases.shared.logIn(uid)
    }

    @discardableResult
    func getSubscriptionStatus() async -> Bool {
        let customerInfo = try? await Purchases.shared.customerInfo()
        let isUserSubscribed = customerInfo?.entitlements["premium"]?.isActive == true
        return isUserSubscribed
    }

    func showManageSubscriptions() async throws {
        try await purchases.showManageSubscriptions()
    }
}
```


Below is RevenueCat's guide to connecting your App Store Connect to RevenueCat's service.

[In-App Purchase Key Configuration | In-App Subscriptions Made Easy – RevenueCat](https://www.revenuecat.com/docs/service-credentials/itunesconnect-app-specific-shared-secret/in-app-purchase-key-configuration)

Once that's complete, create a Paywall on the RevenueCat website (By going to `Paywalls` under `Monetization Tools` in the side menu). Now run your app and your log in, you're paywall will appear the first time you land on the home screen!

---
[Previous: Apple Tracking Transparency](Apple-Tracking-Transparency) | [Next: Understanding the coordinator](Understanding-the-coordinator-pattern-for-navigation)
