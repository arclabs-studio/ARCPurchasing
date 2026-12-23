# ``ARCPurchasing``

In-App Purchase management for ARC Labs Studio apps.

## Overview

ARCPurchasing provides a unified, protocol-based interface for managing in-app purchases. It ships two providers behind the same API: StoreKit 2 in this module, and RevenueCat in the `ARCPurchasingRevenueCat` product. Each app chooses one.

### Key Features

- **Protocol-based abstraction** for testability and future provider support
- **Two providers**: native StoreKit 2, or RevenueCat via `ARCPurchasingRevenueCat`
- **Analytics events** for tracking purchase funnels
- **Swift 6 compliant** with strict concurrency
- **SwiftUI ready** via `@Observable`

## Getting Started

Configure the purchase manager on app launch:

```swift
import ARCPurchasing

let config = PurchaseConfiguration(entitlementIdentifiers: ["premium"])
let provider = StoreKit2ProviderFactory.make(productIDs: ["com.app.premium_monthly"])

try await ARCPurchaseManager.shared.configure(with: config, provider: provider)
```

## Topics

### Essentials

- ``ARCPurchaseManager``
- ``PurchaseConfiguration``

### Products

- ``PurchaseProduct``
- ``ProductType``
- ``SubscriptionPeriod``
- ``IntroductoryOffer``

### Transactions

- ``PurchaseResult``
- ``PurchaseTransaction``

### Entitlements

- ``Entitlement``
- ``EntitlementPeriodType``
- ``SubscriptionStatus``

### Errors

- ``PurchaseError``

### Protocols

- ``PurchaseProviding``
- ``ProductProviding``
- ``TransactionProviding``
- ``EntitlementProviding``

### Analytics

- ``PurchaseAnalytics``
- ``PurchaseEvent``
- ``DefaultPurchaseAnalytics``

### Providers

- ``StoreKit2ProviderFactory``
- ``StoreKit2Provider``
