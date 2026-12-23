# 💳 ARCPurchasing

![Swift](https://img.shields.io/badge/Swift-6.0-orange.svg)
![Platforms](https://img.shields.io/badge/Platforms-iOS%20%7C%20macOS%20%7C%20watchOS%20%7C%20tvOS%20%7C%20visionOS-blue.svg)
![License](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-orange.svg)
![Version](https://img.shields.io/badge/Version-1.1.0-blue.svg)

**In-App Purchase management for ARC Labs Studio apps**

Protocol-based | StoreKit 2 or RevenueCat | Analytics ready | Swift 6 compliant

---

## Overview

ARCPurchasing provides a unified, protocol-based interface for managing in-app purchases across all ARC Labs Studio applications. It ships two interchangeable providers behind the same API:

- **StoreKit 2** (default, recommended) — native, zero third-party dependencies
- **RevenueCat** — full RevenueCat SDK integration via the `ARCPurchasingRevenueCat` companion product

You can migrate from RevenueCat to StoreKit 2 (or vice versa) by changing a single line at configure time. The paywall UI and consumer code remain unchanged.

### Key Features

- **Protocol-based abstraction** — Clean separation between interface and implementation
- **Two providers** — Native StoreKit 2 or RevenueCat, selectable at configure time
- **Backend-ready** — `appAccountToken` plumbing + signed JWS payload for server-side verification
- **Analytics events** — Track purchase funnel with custom or built-in analytics
- **Swift 6 compliant** — Strict concurrency with Sendable types
- **Tested** — Swift Testing suite in `Tests/`; its mocks are internal to the test target

---

## Requirements

- **Swift:** 6.0+
- **Platforms:** iOS 17.0+ / macOS 14.0+ / watchOS 10.0+ / tvOS 17.0+ / visionOS 1.0+
- **Xcode:** 16.0+
- **Dependencies:** ARCLogger (core); RevenueCat SDK 5.0+ (only if using `ARCPurchasingRevenueCat`)

---

## Installation

### Swift Package Manager

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/arclabs-studio/ARCPurchasing", from: "1.0.0")
]
```

Then link the products you need:

| Product | When to link |
|---------|-------------|
| `ARCPurchasing` | **Always** — core API + StoreKit 2 provider |
| `ARCPurchasingUI` | If you use the bundled `ARCPaywallView` |
| `ARCPurchasingRevenueCat` | Only if you use the RevenueCat provider |
| `ARCPurchasingRevenueCatUI` | Only if you use RevenueCat's Customer Center view |

Apps on the StoreKit 2 path do not pull `purchases-ios` at all.

Or in Xcode: File > Add Package Dependencies and enter the repository URL.

---

## Usage

### Choosing a Provider

The package is **fully provider-agnostic**. The shared `PurchaseConfiguration` carries only cross-backend concerns (userID, entitlement identifiers, debug logging, entitlement mapper). Backend-specific knobs live on each provider's factory.

#### StoreKit 2

```swift
import ARCPurchasing

let config = PurchaseConfiguration(
    entitlementIdentifiers: ["premium"],
    entitlementMapper: { _ in "premium" }   // optional: group products into one entitlement
)

let provider = StoreKit2ProviderFactory.make(
    productIDs: ["com.app.premium_monthly", "com.app.premium_yearly"]
)

try await ARCPurchaseManager.shared.configure(with: config, provider: provider)
```

#### RevenueCat

```swift
import ARCPurchasing
import ARCPurchasingRevenueCat

let config = PurchaseConfiguration(entitlementIdentifiers: ["premium"])

// Read the key from xcconfig or build configuration; never hardcode it
let provider = RevenueCatProviderFactory.make(apiKey: revenueCatAPIKey)

try await ARCPurchaseManager.shared.configure(with: config, provider: provider)
```

Swapping providers is a one-line change at the factory call site — every other touchpoint in the app stays the same.

### Common operations (provider-agnostic)

```swift
// Check entitlement
let hasPremium = await ARCPurchaseManager.shared.hasEntitlement("premium")

// Fetch and purchase a product
let products = try await ARCPurchaseManager.shared.fetchProducts(for: ["com.app.premium_monthly"])
if let product = products.first {
    let result = try await ARCPurchaseManager.shared.purchase(product)

    switch result {
    case .success(let transaction):
        print("Purchased: \(transaction.productID)")
        // Forward signed payload to your backend when the provider surfaces one.
        if let jws = transaction.jwsRepresentation {
            await myBackend.verifyTransaction(jws: jws)
        }
    case .cancelled:
        print("User cancelled")
    case .pending:
        print("Awaiting approval")
    default:
        break
    }
}
```

### Backend verification

Providers that expose a signed App Store payload populate `PurchaseTransaction.jwsRepresentation` on every successful purchase. Forward it verbatim to your backend (e.g., a Vapor app) to call Apple's `VerifyTransaction` endpoint server-side — no further setup needed.

To correlate purchases with backend user accounts on the StoreKit 2 path, pass an `appAccountTokenProvider` to the factory:

```swift
let provider = StoreKit2ProviderFactory.make(
    productIDs: ["com.app.premium_monthly"],
    appAccountTokenProvider: { currentUser?.appAccountToken }
)
```

The returned UUID is attached to every purchase and surfaces in App Store Server Notifications.

### SwiftUI Paywall

`ARCPurchasingUI` provides a fully custom, configurable paywall — no RevenueCat dashboard required.

```swift
import ARCPurchasingUI

// Present as a sheet
.presentARCPaywall(
    isPresented: $showPaywall,
    configuration: PaywallConfiguration(
        headerLabel: "MY APP PREMIUM",
        title: "Unlock the full\nexperience",
        subtitle: "Everything you need, nothing you don't",
        iconName: "star.circle.fill",
        features: [
            .init(highlightedText: "Unlimited access",
                  description: "to all premium features"),
            .init(highlightedText: "No ads",
                  description: "clean, distraction-free experience"),
        ],
        highlightedProductID: "com.app.premium.yearly",
        lifetimeProductID: "com.app.premium.lifetime",
        lifetimeSubtitle: "One-time purchase · Limited offer",
        ctaButtonTitle: "Start Premium",
        termsOfServiceURL: tosURL,
        privacyPolicyURL: privacyURL
    ),
    theme: .darkBurgundy   // or .lightGold, or a custom PaywallTheme
)

// Auto-present only when user lacks the entitlement
.presentARCPaywallIfNeeded(
    entitlement: "premium",
    configuration: config,
    theme: .darkBurgundy
)

// Embed directly
ARCPaywallView(configuration: config, theme: .lightGold)
```

#### Themes

Two built-in theme presets match the reference designs:

| Preset | Background | Accents |
|--------|-----------|---------|
| `.darkBurgundy` | Deep burgundy (#541311) | Gold |
| `.lightGold` | Warm gold | Dark burgundy |

Build a custom theme by constructing `PaywallTheme` directly and passing any `Color` values you need.

#### Xcode Previews and Demo Apps

Pass `previewProducts` to render the paywall without a store connection:

```swift
ARCPaywallView(
    configuration: config,
    theme: .darkBurgundy,
    previewProducts: ARCPaywallView.previewMockProducts  // built-in mock products
)
```

#### Features

- Savings badges auto-calculated ("SAVE 42%") from monthly price baseline
- Lifetime product rendered as a separate full-width dashed card
- Restore Purchases, Terms, Privacy links built in (App Store requirement)
- Analytics tracked automatically via `PurchaseEvent`

---

### SwiftUI Integration (manual)

```swift
import SwiftUI
import ARCPurchasing

struct SubscriptionView: View {
    @State private var purchaseManager = ARCPurchaseManager.shared
    @State private var products: [PurchaseProduct] = []

    var body: some View {
        VStack {
            if purchaseManager.subscriptionStatus?.isSubscribed == true {
                Text("You're subscribed!")
            } else {
                ForEach(products) { product in
                    Button("\(product.displayName) - \(product.displayPrice)") {
                        Task {
                            _ = try await purchaseManager.purchase(product)
                        }
                    }
                    .disabled(purchaseManager.isPurchasing)
                }
            }
        }
        .task {
            products = (try? await purchaseManager.fetchProducts(
                for: ["com.app.premium_monthly", "com.app.premium_yearly"]
            )) ?? []
        }
    }
}
```

### Custom Analytics

```swift
import ARCPurchasing

final class FirebasePurchaseAnalytics: PurchaseAnalytics {
    func track(_ event: PurchaseEvent) async {
        switch event {
        case .purchaseCompleted(let productID, let price, let currency, let transactionID):
            // Track to Firebase, Amplitude, etc.
            Analytics.logEvent("purchase", parameters: [
                "product_id": productID,
                "price": price,
                "currency": currency
            ])
        default:
            Analytics.logEvent(event.name, parameters: nil)
        }
    }
}

// Use custom analytics
try await ARCPurchaseManager.shared.configure(with: config,
                                              provider: provider,
                                              analytics: FirebasePurchaseAnalytics())
```

---

## Architecture

```
ARCPurchasing/                  (core — zero RevenueCat dependency)
├── Core/                       # Manager and configuration
├── Protocols/                  # Abstraction layer
├── Models/                     # Domain models
├── Providers/StoreKit2/        # Native StoreKit 2 provider
└── Analytics/                  # Event tracking

ARCPurchasingUI/                (custom SwiftUI paywall — provider-agnostic)
ARCPurchasingRevenueCat/        (RevenueCat provider — opt-in)
ARCPurchasingRevenueCatUI/      (RevenueCat Customer Center view — opt-in)
```

### Protocol Design

The package uses a protocol-oriented design for testability and future provider support:

```swift
// Main protocol composes sub-protocols
protocol PurchaseProviding: ProductProviding, TransactionProviding, EntitlementProviding

// Sub-protocols for specific concerns
protocol ProductProviding     // Fetch products and offerings
protocol TransactionProviding // Purchase and restore
protocol EntitlementProviding // Check entitlements
```

---

## API Reference

### ARCPurchaseManager

The main entry point for all purchase operations.

| Property | Type | Description |
|----------|------|-------------|
| `isConfigured` | `Bool` | Whether the manager is configured |
| `currentEntitlements` | `[Entitlement]` | Active entitlements |
| `subscriptionStatus` | `SubscriptionStatus?` | Current subscription state |
| `isPurchasing` | `Bool` | Whether a purchase is in progress |
| `isRestoring` | `Bool` | Whether a restore is in progress |

| Method | Description |
|--------|-------------|
| `configure(with:provider:analytics:)` | Initialize with configuration, provider and optional analytics |
| `fetchProducts(for:)` | Fetch products by identifiers |
| `fetchOfferings()` | Fetch all offerings |
| `purchase(_:)` | Purchase a product |
| `syncPurchases()` | Sync purchases made outside the app |
| `restorePurchases()` | Restore previous purchases |
| `hasEntitlement(_:)` | Check for specific entitlement |
| `track(_:)` | Send a `PurchaseEvent` to the configured analytics |
| `refreshState()` | Reload entitlements and subscription status |
| `identify(userID:)` | Identify the current user |
| `logOut()` | Log out current user |

### PurchaseResult

Represents the outcome of a purchase operation:

- `.success(PurchaseTransaction)` - Purchase completed
- `.cancelled` - User cancelled
- `.pending` - Awaiting approval
- `.requiresAction(String)` - Action needed
- `.restored` - Purchases restored
- `.unknown` - Unknown result

### PurchaseError

Domain errors for purchase operations:

- `.notConfigured` - Provider not configured
- `.invalidConfiguration(String)` - Invalid configuration
- `.productNotFound(String)` - Product not found
- `.fetchProductsFailed(String)` - Product fetch failed
- `.purchaseFailed(String)` - Purchase failed
- `.userCancelled` - User cancelled
- `.paymentPending` - Payment awaiting approval
- `.purchaseNotAllowed` - Purchases not allowed on this device
- `.entitlementVerificationFailed(String)` - Entitlement verification failed
- `.networkError(String)` - Network error
- `.timeout` - Request timeout
- `.unknown(String)` - Unknown error

---

## Testing

The package's own suite uses mocks in `Tests/ARCPurchasingTests/Mocks/`. They are internal to the test target and not shipped in any product: apps mock their own purchasing seam, or write a test double that conforms to `PurchaseProviding`. Example from the package's suite:

```swift
import Testing
@testable import ARCPurchasing

@Suite("Purchase Tests")
struct PurchaseTests {

    @Test("Purchase completes successfully")
    func purchaseCompletes() async throws {
        let mockProvider = MockPurchaseProvider()
        mockProvider.purchaseResult = .success(PurchaseTransaction.mock())

        let product = PurchaseProduct.mock()
        let result = try await mockProvider.purchase(product)

        #expect(result.isSuccess)
        #expect(mockProvider.purchaseCalled)
    }
}
```

---

## ✅ Best Practices

### Configuration

- **Configure early**: Call `ARCPurchaseManager.shared.configure(with:provider:)` in `App.init`, before any view appears.
- **Separate API keys by environment** (RevenueCat provider): Use xcconfig files or build configurations to inject the RevenueCat API key. Never hardcode it in source.
- **Debug logging**: Enable `debugLoggingEnabled` only in DEBUG builds — it logs sensitive purchase data.

```swift
@main
struct MyApp: App {
    init() {
        Task {
            let config = PurchaseConfiguration(entitlementIdentifiers: ["premium"])
            let provider = StoreKit2ProviderFactory.make(productIDs: ["com.app.premium_monthly"])
            try await ARCPurchaseManager.shared.configure(with: config, provider: provider)
        }
    }
}
```

### Entitlement Design

- **Use a single `"premium"` entitlement** rather than per-feature entitlements. This keeps entitlement checking simple and makes it easy to restructure which features are included in premium tiers without changing code.
- Define the entitlement identifier as a constant in your app to avoid typos.

### Error Handling

- **Handle all `PurchaseResult` cases**: `.success`, `.cancelled`, `.pending`, `.requiresAction`, `.restored`, and `.unknown`.
- Show user-friendly messages for `PurchaseError` — use the built-in `localizedDescription` and `recoverySuggestion`.
- Track purchase failures via `PurchaseAnalytics` to identify systemic issues.

### UI

- **Always include a Restore Purchases button** — it is required by App Store Review Guidelines §3.1.1. `ARCPaywallView` includes this automatically.
- Show loading states while `isPurchasing` or `isRestoring` is `true` — disable purchase buttons to prevent duplicate taps.
- Use `ARCPaywallView` with `PaywallConfiguration` and `PaywallTheme` for a fully custom, code-driven paywall. Pass `previewProducts` for Xcode Previews and demo builds.
- Use `.presentARCPaywallIfNeeded(entitlement:configuration:)` as a single-line entitlement gate on any view.

### Security

- API keys belong in xcconfig, not source code.
- Validate entitlements server-side for high-value content.
- Do not cache entitlement state locally beyond the session — always call `hasEntitlement(_:)` which reflects the live state of the configured provider.

---

## 📋 App Revenue Checklist

Use this checklist before submitting a new app or adding IAP to an existing one.

### Pre-Development
- [ ] App Store Connect products created (subscriptions, consumables, or non-consumables)
- [ ] Products in "Ready to Submit" state in App Store Connect
- [ ] RevenueCat project configured with entitlements and offerings (RevenueCat provider only)
- [ ] Entitlement identifier agreed upon and documented

### Implementation
- [ ] `ARCPurchaseManager.configure()` called in `App.init` before any view appears
- [ ] RevenueCat API key stored in xcconfig, not hardcoded (RevenueCat provider only)
- [ ] All `PurchaseResult` cases handled in the purchase flow
- [ ] Restore Purchases accessible from paywall and/or Settings
- [ ] Loading state shown while `isPurchasing == true`
- [ ] Error messages user-friendly (use `PurchaseError.recoverySuggestion`)
- [ ] `PurchaseAnalytics` implementation wired to your analytics provider
- [ ] Unit tests written against the app's own purchasing seam (`MockPurchaseProvider` is internal to this package's tests)

### Pre-Launch
- [ ] Full purchase flow tested in sandbox on device (not just simulator)
- [ ] Restore flow tested in sandbox
- [ ] App Store screenshot for IAP submitted to App Store Connect (if required)
- [ ] Auto-renewal disclosure visible on paywall
- [ ] Restore Purchases button visible on paywall
- [ ] Terms of Service and Privacy Policy links on paywall
- [ ] App Store Review Guidelines §3.1 compliance verified
- [ ] Localized pricing reviewed for key markets (US, EU, JP, BR, IN)

### Post-Launch
- [ ] RevenueCat Dashboard monitored for first 7 days post-launch (RevenueCat provider only)
- [ ] Trial-to-paid conversion baseline measured
- [ ] Churn rate monitored weekly
- [ ] First A/B test for pricing or paywall copy planned

---

## Example App

See `Examples/ARCPurchasingDemoApp/` for a standalone demo Xcode project demonstrating:

- Product fetching and display
- Purchase flow with loading states
- Entitlement checking
- Subscription status display
- Restore purchases

Follow the setup instructions in the [Example README](Examples/ARCPurchasingDemoApp/README.md).

---

## 📄 License

**PolyForm Noncommercial License 1.0.0** © 2025–2026 ARC Labs Studio.

Source-available. Free for non-commercial use (research, study, hobby, evaluation). **Commercial use requires a separate license** — contact `arclabs.studio@gmail.com`.

ARC Labs Studio's own commercial products are covered by an internal use grant — see [INTERNAL-USE.md](INTERNAL-USE.md).

See [LICENSE](LICENSE) for the full license text.

---

## 🤝 Contributing

Contributions are welcome! Please open an issue or pull request on GitHub.

---

<div align="center">

**[ARC Labs Studio](https://github.com/arclabs-studio)** | Made with care

</div>
