---
author: subramaniank
title: Android SDK upgrade guide
description: Review the changes required when upgrading between major Android SDK versions.
ms.custom: android-sdk
ms.date: 12/09/2026
ms.service: publisher-monetization
ms.subservice: mobile-sdk
ms.author: subramaniank
---

# Android SDK upgrade guide

Follow the sections that apply to your current SDK version, starting with the oldest upgrade you're crossing. For installation steps, see [Android SDK integration instructions](android-sdk-integration-instructions.md).

## SDK 9 to 10

- **In-stream video is now in the core SDK.** Remove `appnexus-instreamvideo`, including transitive dependencies and manually added AARs, and use:

  ```gradle
  implementation 'com.appnexus.opensdk:appnexus-sdk:10.0.0'
  ```

  Keeping the standalone artifact with SDK 10.x causes duplicate-class build failures.
- **SmartAdServer mediation is no longer supported.** The adapter isn't published with SDK v10.x.

Existing public SDK APIs and imports remain unchanged in this major version upgrade.

## SDK 8 to 9

Starting with SDK 9.0, releases are distributed as compiled AARs through Maven Central; source updates are no longer published on GitHub. Replace source-based integrations with the Maven dependency described in [Android SDK integration instructions](android-sdk-integration-instructions.md).

Existing public SDK APIs and imports remain unchanged in this major version upgrade.

## SDK 7 to 8

Starting with SDK 8.0, initialize `XandrAd` before any other SDK operations or ad requests. Requests made without initialization fail with an exception. See [Android SDK initialization](android-sdk-initialization-v8-0.md).

### Removed APIs and alternatives

Replace any removed APIs your app uses:

| Class | Removed API | Alternative API |
|:---|:---|:---|
| `ANNativeAdResponse` | `isOpenNativeBrowser()` | `getClickThroughAction()` |
| `ANNativeAdResponse` | `openNativeBrowser(boolean openNativeBrowser)` | `setClickThroughAction(ANClickThroughAction clickThroughAction)` |
| `VideoAd` | `getOpensNativeBrowser()` | `getClickThroughAction()` |
| `VideoAd` | `setOpensNativeBrowser(boolean opensNativeBrowser)` | `setClickThroughAction(ANClickThroughAction clickThroughAction)` |
| `VideoAd` | `setExternalUid(String externalUid)` | `SDKSettings.setPublisherUserId(String publisherUserId)` |
| `VideoAd` | `getExternalUid()` | `SDKSettings.getPublisherUserId()` |
| `VideoAd` | `getCreativeId()` | `ANAdResponseInfo.getCreativeId()` |
| `ANMultiAdRequest` | `getExternalUid()` | `SDKSettings.getPublisherUserId()` |
| `ANMultiAdRequest` | `setExternalUid(String externalUid)` | `SDKSettings.setPublisherUserId(String publisherUserId)` |
| `BannerAdView` | `loadAdOffscreen()` | `loadAd()` |
| `BannerAdView` | `getOpensNativeBrowser()` | `getClickThroughAction()` |
| `BannerAdView` | `setOpensNativeBrowser(boolean opensNativeBrowser)` | `setClickThroughAction(ANClickThroughAction clickThroughAction)` |
| `BannerAdView` | `setExternalUid(String externalUid)` | `SDKSettings.setPublisherUserId(String publisherUserId)` |
| `BannerAdView` | `getExternalUid()` | `SDKSettings.getPublisherUserId()` |
| `BannerAdView` | `getCreativeId()` | `ANAdResponseInfo.getCreativeId()` |
| `BannerAdView` | `getAdType()` | `ANAdResponseInfo.getAdType()` |
| `BannerAdView` | `setAllowNativeDemand(boolean enabled, int rendererId)` | `setAllowNativeDemand(boolean)`<br>`setRendererId(int rendererId)` |
| `BannerAdView` | `setCountImpressionOnAdLoad(boolean enabled)` | N/A |
| `BannerAdView` | `getCountImpressionOnAdLoad()` | N/A |
| `InterstitialAdView` | `loadAdOffscreen()` | `loadAd()` |
| `InterstitialAdView` | `getOpensNativeBrowser()` | `getClickThroughAction()` |
| `InterstitialAdView` | `setOpensNativeBrowser(boolean opensNativeBrowser)` | `setClickThroughAction(ANClickThroughAction clickThroughAction)` |
| `InterstitialAdView` | `setExternalUid(String externalUid)` | `SDKSettings.setPublisherUserId(String publisherUserId)` |
| `InterstitialAdView` | `getExternalUid()` | `SDKSettings.getPublisherUserId()` |
| `InterstitialAdView` | `getCreativeId()` | `ANAdResponseInfo.getCreativeId()` |
| `InterstitialAdView` | `getAdType()` | `ANAdResponseInfo.getAdType()` |
| `NativeAdRequest` | `getOpensNativeBrowser()` | `getClickThroughAction()` |
| `NativeAdRequest` | `setOpensNativeBrowser(boolean opensNativeBrowser)` | `setClickThroughAction(ANClickThroughAction clickThroughAction)` |
| `NativeAdRequest` | `setExternalUid(String externalUid)` | `SDKSettings.setPublisherUserId(String publisherUserId)` |
| `NativeAdRequest` | `getExternalUid()` | `SDKSettings.getPublisherUserId()` |
| `NativeAdResponse` | `getCreativeId()` | `ANAdResponseInfo.getCreativeId()` |
| `SDKSettings` | `useHttps(boolean useHttps)` | N/A. HTTPS is used by default. |
| `SDKSettings` | `isHttpsEnabled()` | N/A |
| `SDKSettings` | `setExternalUserIds(Map<ANExternalUserIdSource,String> externalUserIds)` | `setUserIds(List<ANUserId> userIdList)` |
| `SDKSettings` | `getExternalUserIds()` | `getUserIds()` |
| `SDKSettings` | `setAllowUsingSimpleDomain(boolean allow)` | N/A |
| `SDKSettings` | `setCountImpressionOn1pxRendering(boolean enable)` | N/A |
| `SDKSettings` | `getCountImpressionOn1pxRendering()` | N/A |
| `Clog` | `clogged` (variable) | N/A |
| `ANExternalUserIdSource` (enum) | | `ANUserId.Source` |
