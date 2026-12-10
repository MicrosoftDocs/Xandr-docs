---
author: subramaniank
title: iOS SDK upgrade guide
description: Review the changes required when upgrading between major iOS SDK versions.
ms.custom: ios-sdk
ms.date: 12/09/2026
ms.service: publisher-monetization
ms.subservice: mobile-sdk
ms.author: subramaniank
---

# iOS SDK upgrade guide

Follow the sections that apply to your current SDK version, starting with the oldest upgrade you're crossing. For installation steps, see [iOS SDK integration instructions](ios-sdk-integration-instructions.md).

## SDK 9 to 10

- **CocoaPods distribution ends.** Remove the `AppNexusSDK` pod and adapter subspecs, run `pod install`, and switch to [Swift Package Manager](ios-sdk-integration-instructions.md#swift-package-manager), Carthage, or direct XCFramework downloads. Don't keep duplicate SDK binaries from the old installation.
- **Google mediation moves to a separate SPM package.** Update `mobile-sdk-ios-spm` to 10.0.0 and select `AppNexusSDK`. If you use Google mediation, add its [separate package](mediate-with-ios.md). Facebook CSR and Vungle already use separate packages.
- **SmartAdServer mediation is no longer supported.** The adapter isn't published with SDK v10.x.
- **For Carthage or manual installations**, update the SDK and its Open Measurement dependency together, and replace the resource bundle where applicable. See [Installation instructions](ios-sdk-integration-instructions.md#alternative-installation-methods).

Existing public SDK APIs and imports remain unchanged in this major version upgrade.

## SDK 8 to 9

Starting with SDK 9.0, releases are distributed as compiled frameworks; source updates are no longer published on GitHub. Replace source-based integrations with a binary installation. Carthage users must use the binary manifest URLs rather than the source repository. See [iOS SDK integration instructions](ios-sdk-integration-instructions.md).

Existing public SDK APIs and imports remain unchanged in this major version upgrade.

CocoaPods remained available for SDK 9.x, but isn't available for SDK 10.x.

## SDK 7 to 8

Starting with SDK 8.0, initialize `XandrAd` before any other SDK operations or ad requests. Requests made without initialization fail with an exception. See [iOS SDK initialization](ios-sdk-initialization-v8-0.md).

### Removed APIs and alternatives

Replace any removed APIs your app uses:

| Class | Removed property or method | Alternative property or method |
|:---|:---|:---|
| `ANBannerAdView` | `externalUid` | `ANSDKSettings.publisherUserId` |
| `ANBannerAdView` | `adType` | `ANAdResponseInfo.adType` |
| `ANBannerAdView` | `creativeId` | `ANAdResponseInfo.creativeId` |
| `ANBannerAdView` | `countImpressionOnAdReceived` | N/A |
| `ANBannerAdView` | `- (void)setAllowNativeDemand:(BOOL)nativeDemand withRendererId:(NSInteger)rendererId;` | `ANBannerAdView.shouldAllowNativeDemand`<br>`ANBannerAdView.nativeAdRendererId` |
| `ANInterstitialAd` | `externalUid` | `ANSDKSettings.publisherUserId` |
| `ANInterstitialAd` | `adType` | `ANAdResponseInfo.adType` |
| `ANInterstitialAd` | `creativeId` | `ANAdResponseInfo.creativeId` |
| `ANInstreamVideoAd` | `externalUid` | `ANSDKSettings.publisherUserId` |
| `ANInstreamVideoAd` | `adType` | `ANAdResponseInfo.adType` |
| `ANInstreamVideoAd` | `creativeId` | `ANAdResponseInfo.creativeId` |
| `ANMultiAdRequest` | `externalUid` | `ANSDKSettings.publisherUserId` |
| `ANMultiAdRequest` | `adType` | `ANAdResponseInfo.adType` |
| `ANMultiAdRequest` | `creativeId` | `ANAdResponseInfo.creativeId` |
| `ANExternalUserId` | `source` | `ANUserId.source` |
| `ANExternalUserId` | `userId` | `ANUserId.userId` |
| `ANExternalUserId` | `- (nullable instancetype)initWithSource:(ANExternalUserIdSource)source userId:(nonnull NSString *)userId;` | `ANUserId.initWithANUserIdSource:(ANUserIdSource)source userId:(nonnull NSString *)userId;` |
| `ANNativeAdRequest` | `adType` | `ANAdResponseInfo.adType` |
| `ANNativeAdRequest` | `externalUid` | `ANSDKSettings.publisherUserId` |
| `ANNativeAdResponse` | `creativeId` | `ANAdResponseInfo.creativeId` |
| `ANSDKSettings` | `HTTPSEnabled` | N/A |
| `ANSDKSettings` | `externalUserIdArray` | `ANSDKSettings.userIdArray` |
| `ANSDKSettings` | `useAdnxsSimpleDomain` | N/A |
| `ANSDKSettings` | `countImpressionOn1PxRendering` | N/A |
| `ANTargetingParameters` | `externalUid` | N/A |
