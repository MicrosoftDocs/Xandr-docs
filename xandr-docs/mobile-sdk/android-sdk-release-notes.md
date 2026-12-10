---
author: rgaritta
title: Android SDK Release Notes
description: Explore Android SDK releases, discover release versions, announcements, improvements, bug fixes, deprecated APIs, in the latest release notes.
ms.date: 12/09/2026
ms.service: publisher-monetization
ms.subservice: mobile-sdk
ms.author: v-garittar
---

# Android SDK release notes

## 10.0.0
*Released: December 9, 2026*

### Announcements

+ Starting with SDK v10.0.0, all in-stream video functionality is included in the core `appnexus-sdk` artifact. The standalone `appnexus-instreamvideo` artifact is no longer published.

For migration steps, see the [Android SDK upgrade guide](android-sdk-upgrade-guide.md#sdk-9-to-10).

### Improvement/Bug Fixes
+ 11305896: Include Instream-Video in core SDK and retire the standalone artifact.
+ 11384156: Removed the deprecated SmartAdServer integration from builds and releases.

## 9.15.0
*Released: November 4, 2026*

### Announcements

This will be the final major release in the SDK v9.x series. The next major release will be SDK v10.0.0.

The Smart Ad Server mediation SDK is being deprecated and will no longer be supported. For details, see the [Android SDK upgrade guide](android-sdk-upgrade-guide.md#sdk-9-to-10).

> [!IMPORTANT]
> The standalone Android In-Stream Video SDK artifact is deprecated as of SDK 9.15.0. The `appnexus-instreamvideo` artifact will no longer be published separately after SDK 9.15.x. Beginning with SDK 10.0.0, all in-stream video functionality will be included in the core `appnexus-sdk` artifact. Applications upgrading to 10.0.0 must remove their `appnexus-instreamvideo` dependency. Existing `com.appnexus.opensdk.instreamvideo` APIs and imports will remain unchanged.

### New Feature
+ 11237886: Add Additional Consent v2 support to IAB TCF/GDPR.

### Improvement/Bug Fixes
+ 11237946: Upgraded Open Measurement SDK to v1.6.11.
+ 11387203: Skip automatic downloads of HTTP and invalid native image URLs.
+ 11164809: Fixed incorrect banner video player sizing on Android and iOS.
+ 11228850: Prevent duplicate impression callbacks for multiple trackers.
+ 11110669: Pause banner auto-refresh while detached.
+ 11178965: Added SDKSettings.setOMIDOptimizationEnabled(), SDKSettings.isOMIDOptimizationEnabled() and deprecated NativeAdSDK OMID boolean overloads.

## 9.14.0
*Released: August 27, 2026*

### New Feature
+ 10947763: Added an in-app install experience for supported app store ad clicks.
+ 10904454: Added COPPA flag support to signal COPPA-applicable ad requests.
+ 10904371: Added interstitial video completion callback API (complete/skip/error).

### Improvement/Bug Fixes
+ 11096400: Upgraded Facebook Audience Network SDK to v6.22.0.
+ 11068149: Prevent banner video autoplay outside the viewport.

## 9.13.0
*Released: June 10, 2026*

### New Feature
+ 10578599: Tapping a video ad now pauses or resumes playback instead of triggering a click-through. Added `ANVideoPlayerSettings.shouldClickBehaviorPausePlay(boolean)` to control this; defaults to `true`, pass `false` to keep the previous click-through behavior.

### Improvement/Bug Fixes
+ 10604973: Fixed banner video ads auto-resuming after a user-initiated pause.
+ 10677247: Added a debug logging option for OMID obstructions.

## 9.12.0
*Released: March 18, 2026*

### New Features
+ 10424605: Video player's bottom progress/controlbar now always visible. Added a new setting option (shouldForceControlBarVisible) to control it.
+ 10447642: Upgraded Facebook Audience Network dependency to 6.21.0.​

## 9.11.1
*Released: March 2, 2026*

### Improvement/Bug Fixes

+ 10434704: Roll back OMSDK to v1.4.9 to fix R8 minification issue.
  
## 9.11.0
*Released: February 17, 2026*

### New Feature

+ 10385727: Following methods are now available in `ANAdResponseInfo`:
  - `isSov()`
  - `getMediaSubtypeId()`
  - `getMediaTypeId()`
  - `getBrandCategoryId()`
  - `getDealId()`
  - `isRoadblock()`

 

### Improvement/Bug Fixes

+ 10314529: OMSDK updated to  v1.6.2.

## 9.10.1
*Released: January 29, 2026*

### Improvement/Bug Fixes

+ 10330091: Fixed telemetry data issues for Android Interstitial ads.
+ 10319084: Resolved missing video controls and progress bar in Interstitial Video ads, and added a default video poster image.

## 9.10.0
*Released: January 12, 2026*

### New Feature

+ 10173606: Enhancement that adds bulk custom keyword support to address performance issues.
+ 10149666: Added Publisher Provided ID (PPID) support for Google Mediation.


### Improvement/Bug Fixes
+ 10145721: Add Device Screen Information to ut/v3 Request.

## 9.9.0
*Released: September 22, 2025*

### New Feature
+ 9736030: Enhanced Native Ads tracking: Introduced support for third-party OMID trackers and OpenRTB event tracking for `event:555, method:2`

### Improvement/Bug Fixes
+ 8869891: Refactored Video Ads implementation and transitioned to using `webview-ads-app`.
  
## 9.8.0
*Released: September 3, 2025*

### New Feature
+ 9096087: `NativeAdRequest` now supports OpenRTB Native Ads spec v1.2, allowing for more flexible and standardized ad request/response.

### Improvement/Bug Fixes
+ 9680558: Updated Google Mediation SDK to v24.5.0.

## 9.7.0
*Released: August 5, 2025*

### New Feature
+ 9624022: The video frameworks array has been updated, and both OMID and VPAID frameworks are now indicated as supported in the Ad request.
+ 9656363: SDK now supports disabling WebView text zoom via new API: `SDKSettings.disableWebViewTextZoom(true)`.

### Improvement/Bug Fixes
+ 9572782: Fixed NPE in `CSRNativeBannerController` `onAdImpression`.
+ 9613972: Crash fix when `BannerAdView` is destroyed during click load.

## 9.6.0
*Released: July 4, 2025*

### New Feature

+ 5721216: Added Top-Level custom keyword support. New API introduced `addCustomKeywordsTopLevel(key,value)` in `VideoAd`, `BannerAdView`, `NativeAdRequest` and `InterstitialAdView`.

### Improvement/Bug Fixes
+ 5721103: Facebook SDK was upgraded to v6.20.0.
+ 5495138: Remove Device Model from Telemetry data.
+ 5730490: Fixed NPE in `CSRNativeBannerController`.
  
## 9.5.0
*Released: April 2, 2025*

### Improvement/Bug Fixes

- **9160938**: Roll back OMSDK to v1.4.9 to fix an NPE on `isDeviceLocked`.  
- **9171077**: Update and add support for new ImpBus endpoints used by the SDK to improve functionality and performance.  

## 9.4.1
*Released: March 14, 2025*

### Improvement/Bug Fixes

- 9119900: Updated ProGuard rules with `keeppackagenames` to ensure package names are preserved and not scrambled.

## 9.4.0
*Released: March 12, 2025*

### Improvement/Bug Fixes

- 8846449: Updated OMSDK to v1.5.2.  
- 6036342: Improved 1px-in-view logic for impression.  
- 8925245: Fixed `onAdImpression` callback issue for **BannerVideo**.  
- 8058249: Fixed issue with Video Replay in **BannerVideo**.  
- 8069325: Fixed unhandled events in **BannerAdView**.  
- 8524834: Updated support for two-click native ads. Publishers can now pass null as clickable views, and impressions will be tracked only once.
- 8743618: Updated Google Mediation SDK to v24.0.0.  

## 9.3.0
*Released: January 30, 2025*

### New Feature

- 7666962: Vungle CSR support for Interstitial video ads. For more information, see [Vungle demand for Android](vungle-demand-for-android.md).  

### Improvement/Bug Fixes

- 8613201: Updated SDK behavior—if `GDPRApplies` is false, the SDK no longer applies `ConsentString` or `PurposeConsent`.  

## 9.2.0
*Released: November 6, 2024*

### Improvement/Bug Fixes

- 8345772: Added support for [GPID (Global Placement Id)](android-sdk-code-samples-set-gpid.md).  

## 9.1.0
*Released: September 26, 2024*

### New Feature

- 7667039: Support for VAST Video Ads in Interstitial Ad Unit.  

## 9.0.1
*Released: August 6, 2024*

### Improvement/Bug Fixes

- 7812193: Fixed a `StackOverflowError` crash that occurred when the native ad failed.  

## 9.0.0
*Released: June 12, 2024*

### New Feature

- 6015104: Added new parameter `enableOMIDOptimization` to `NativeAdSDK.registerTracking()` methods. See [Listen to native ad events on Android](listen-to-native-ad-events-on-android.md).  

### Improvement/Bug Fixes

- 7390161: Fixed Banner auto-refresh when `OnAdFailed()` occurs.  
- 7390147: Fixed OMID `AdEvents` error messages on auto-refresh.  

## 8.11
*Released: February 15, 2024*

### Announcement

This marks the final minor release within SDK v8.x. Looking ahead, SDK v9.0 will be our next major release. As previously announced, we will discontinue the practice of releasing source code updates for iOS and Android Mobile SDKs on Github. It's important to note that this is not a deprecation of our SDKs; rather, it pertains to the open-source aspect as we transition our Android and iOS Mobile SDKs to private repositories. There will be no disruptive changes from v8.x to v9.0, although it's worth noting that any future functional enhancements will be exclusively developed within the v9.x series.

### New feature

- 6273926 - [Support for Digital Services Act (DSA)](sdk-privacy-for-android.md)

### Improvement bug fixes

- 6273738 - Fixed HTML ad that automatically open image resources in an external browser.

## 8.10
*Released: January 10, 2024*

### New feature

- 6029394 Added support for setting content language in Ad Request. New API introduced in SDKSettings setContentLanguage(String contentLanguage)
- 6014990 Changed Internal Error to Network error for applicable cases and provided additional failure message

### Improvement/Bug fixes

- 6015110 Upgraded OMSDK from 1.4.8 to 1.4.9 (Microsoft namespace)

### Mediation partner updates

- 5622337 Upgraded Facebook Audience Network SDK from 6.13.7 to 6.16.0

## 8.9
*Released: October 18, 2023*

### New feature

- 5664325 Added new parameters to SDKSettings.init() for flexibility in pre-fetching webviews. This can improve app launch performance

### Improvement/Bug fixes

- 5663106 Upgraded OMSDK from 1.4.2 to 1.4.8

### Mediation partner updates

- 5622329 Upgraded Google AdMob SDK from 21.3.0 to 22.3.0
- 5622334 Upgraded Smart Ad Server SDK from 7.17.0 to 7.23.0

## 8.8
*Released: August 22, 2023*

### New features

- MS-5349 Enabled lazy loading for banner native rendering

### Improvement/Bug fixes

- MS-5371 Added additional information for INVALID_REQUEST code error messages

## 8.7
*Released: July 6, 2023*

### New features

- MS-5206 Added support for setting player size and getting video creative width and height for BannerVideo. New API introduced in BannerAdView - `setPortraitBannerVideoPlayerSize(AdSize)`, `setLandscapeBannerVideoPlayerSize(AdSize)`, `setSquareBannerVideoPlayerSize(AdSize)`, `getBannerVideoCreativeWidth()`, `getBannerVideoCreativeHeight()`

### Improvement/Bug fixes

- MS-5295 Fixed ad rendering issue on scrolling/recyclerview
- MS-5332 Update to AAID fetch logic

## 8.6.1
*Released: June 7, 2023*

### Improvement/Bug fixes

- MS-5321 Fixed ArrayIndexOutOfBoundsException in XandrAd.init()

## 8.6
*Released: April 6, 2023*

### Improvement/Bug fixes

- MS-5199 Upgrade Gradle Plugin from 5.4.1 to 8.0.2
- MS-5306 Fixed NullPointerException while using loadAdFromVAST for Video

### Mediation partner updates

- MS-5297 Upgraded Facebook Audience Network SDK from 6.12.0 to 6.13.7

## 8.5
*Released: March 7, 2023*

### Improvement/Bug fixes

- MS-5237 Moved request / response details to debug level log
- MS-5060 Fixed media buttons in full screen Banner Outstream Video
- MS-5258 Fixed NullPointerException for Interstitial ad media type

## 8.4
*Released: February 10, 2023*

### Improvement/Bug fixes

- MS-5106 & MS-5143 Banner load time performance improvements
- MS-5228 Fix for MRAID related performance issue ([Android SDK Initialization v8.0](android-sdk-initialization-v8-0.md))
- MS-5229 Added missing equals/hashcode for ANUserId ([Github #78](https://github.com/appnexus/mobile-sdk-android/pull/78))

## 8.3.0
*Released: December 20, 2022*

### Improvement/Bug fixes

- MS-5208, MS-5215 Upgraded OMSDK from 1.3.31 to 1.4.2

### Mediation partner updates

- MS-5210 Upgraded Google AdMob SDK from 20.6.0 to 21.3.0

## 8.2
*Released: December 1, 2022*

### Improvement/Bug fixes

- MS-5172 Support for Global Privacy Platform (GPP) ([SDK Privacy for Android](sdk-privacy-for-android.md))
- MS-5132 Add a boolean to notify success / failure for XandrAd InitListener ([Github #74](https://github.com/appnexus/mobile-sdk-android/issues/74)) ([Android SDK Initialization v8.0](android-sdk-initialization-v8-0.md))
- MS-5024 Updated ProGuard settings ([Github #65](https://github.com/appnexus/mobile-sdk-android/issues/65))
- MS-5190 NullPointerException while using loadAdFromVAST for BannerAdView

### Mediation partner updates

- MS-5195 Upgraded Facebook Audience Network SDK from 6.5.0 to 6.12.0

## 8.1
*Released: October 7, 2022*

### Improvement/Bug fixes

- MS-5080 Enable support for high impact media type creatives in BannerAdView

## 8.0.1
*Released: August 17, 2022*

### Improvement/Bug fixes

- MS-5050 Bug fixes, minor improvements and some memory leaks fixes as listed below.
  - Used updated API for fetching UserAgent
  - Destroyed WebView after fetching UserAgent (< JELLY_BEAN_MR1)
  - Fixed Memory Leak in AdSessionContext
  - Fixed Memory Leak in VisibilityDetector
  - Removed callbacks after destroy()
  - Removed check for APIs over HONEYCOMB (as current minSdkVersion is 14)
  - Removed usage of ScheduledExecutorService for single AdRequest
  - Stopped async response for cancelled Ad request
  - Used Application context for fetching ConnectionManager to avoid leaks
  - Updated ProGuard rules

## 8.0
*Released: July 28, 2022*

### Announcements

We have completed the removal of the APIs referenced in the 7.21 release. Note that there are breaking changes to some APIs, particularly the initialization methods required before making ad calls. For more information, see the [SDK initialization guide](android-sdk-initialization-v8-0.md).

### Improvement/Bug fixes

- MS-5011 Updated impression counting methodology. Please see our new [Impression Counting Methodology Guide](updated-impression-counting-mechanism-mobile-sdk-v8-0-and-above.md).
- MS-5054 Fixed ANR issue related to visibility detector
- MS-5007 Removed all discontinued mediation adapters
- MS-5014 Upgraded to OMSDK v1.3.31

## 7.22
*Released: May 17, 2022*

### Announcements

This will be the last major release in SDK v7.x series.
The next major release will be SDK v8.0 which will include some breaking changes as proposed in Intent to Implement's listed below along with other changes.

1. Xandr SDK v8.0 Removal Notice for Deprecated APIs ([Github #71](https://github.com/appnexus/mobile-sdk-android/issues/71))
2. Xandr will be moving toward counting "Viewable Impressions - for Direct-Sold Inventory" ([Github #72](https://github.com/appnexus/mobile-sdk-android/issues/72))

### Improvement/Bug fixes

- MS-4793 Added permission for AD_ID to fetch AAID on Android 13+
- MS-4999 Removed the RendererID-deprecation notice
- MS-5008 Added onAdImpression callback for the Banner and Interstitial Ads ([Android SDK Ad Units](android-sdk-ad-units.md))

### Mediation partner updates

- MS-4871 Upgraded Google Play Services Ads SDK from 20.1.0 to 20.6.0
- MS-4870 Upgraded Smart Ad Server SDK from 7.10.0 to 7.17.0
- MS-4872 Discontinued support for Facebook SDK mediation Adapter

## 7.21
*Released: March 31, 2022*

### Announcements

We intend to remove all the deprecated APIs listed below in Xandr SDK v8.0. If you are using any of the below APIs we request to migrate to their equivalent. Do reach out to [Microsoft Advertising Customer Support Portal](https://support.ads.microsoft.com) on questions or concerns.

| Class | Method(s) |
|--|--|
| ANNativeAdResponse | isOpenNativeBrowser(), openNativeBrowser(boolean openNativeBrowser) |
| VideoAd | getOpensNativeBrowser(), setOpensNativeBrowser(boolean opensNativeBrowser), setExternalUid(String externalUid), getExternalUid(), getCreativeId() |
| ANMultiAdRequest | getExternalUid(), setExternalUid(String externalUid) |
| BannerAdView | loadAdOffscreen(), getOpensNativeBrowser(), setOpensNativeBrowser(boolean opensNativeBrowser), getExternalUid(), setExternalUid(String externalUid), getCreativeId(), getAdType(),setAllowNativeDemand(boolean enabled, int rendererId) |
| InterstitialAdView | loadAdOffscreen(), getOpensNativeBrowser(), setOpensNativeBrowser(boolean opensNativeBrowser), getExternalUid(), setExternalUid(String externalUid), getCreativeId(), getAdType() |
| NativeAdRequest | getOpensNativeBrowser(), setOpensNativeBrowser(boolean opensNativeBrowser), getExternalUid(), setExternalUid(String externalUid), getRendererId(), setRendererId(int rendererId) |
| NativeAdResponse | getCreativeId() , setCreativeId(String creativeId) |
| SDKSettings | useHttps(boolean useHttps), isHttpsEnabled(), setExternalUserIds(Map<ANExternalUserIdSource,String> externalUserIds), getExternalUserIds(), setAllowUsingSimpleDomain(boolean allow) |
| Clog | clogged (Variable) |
| ANExternalUserIdSource (enum) | |

### Improvement/Bug fixes

- MS-4705 Memory leak caused by AdWebView ([Github #57](https://github.com/appnexus/mobile-sdk-android/issues/57))
- MS-4880 Exposed API for exiting from full screen banner video ([API for Exiting Banner Video from Fullscreen](api-for-exiting-banner-video-from-fullscreen.md))
- MS-4953 Added support for passing Publisher/Extended User Id via `ANSDKSetting.setUserIds(List<ANUserId> userIdList)`. ([User ID(s) Mapping on Android](user-id-s-mapping-on-android.md))
- MS-4972 Fixed issue with the increase in sdk size while building apk
- MS-4982 Added Android 11+ support for sdk related package visibility

### Deprecated APIs

- setExternalUserIds and getExternalUserIds methods in SDKSettings class and ANExternalUserIdSource enum are deprecated, use setUserIds and getUserIds in SDKSettings class and ANUserId class instead

## 7.20
*Released: February 2, 2022*

### Improvement/Bug fixes

- MS-4946 Optimized SDK logging for OMID SDK ([Github #68](https://github.com/appnexus/mobile-sdk-android/pull/68))
- MS-4947 Updated README file ([Github #49](https://github.com/appnexus/mobile-sdk-android/pull/49))

#### Fixed

- MS-4916 Rendering issue with certain video creatives
- MS-4933 NullPointerException thrown for empty tags in server response
- MS-4943 NullPointerException thrown in RequestManager for certain scenarios

## 7.19.1
*Released: November 16, 2021*

### Improvement/Bug fixes

- MS-4911 Addressed an issue (introduced in 7.18) with native impression tracking that prevented certain native creatives from firing multiple impression trackers.
- MS-4847 Improved impression tracking methodology for Native Ads, trackers to be fired on Render ([Android SDK](android-sdk.md))

#### Fixed

- MS-4758 Issue with expandsToFitScreenWidth for Lazy Load Banner
- MS-4879 ConcurrentModificationException in UTAdRequest

## 7.18
*Released: September 30, 2021*

### New features

- MS-4710 Make bid price available as part of AdResponseInfo ([Ad Response Info Class for Android](ad-response-info-class-for-android.md))

### Bug fixes

#### Fixed

- MS-4811 Issue with MAR.stop() api when used with enabled background threading ([Github #58](https://github.com/appnexus/mobile-sdk-android/issues/58))
- MS-4850 Memory Leak caused by VisibilityDetector

## 7.17
*Released: August 31, 2021*

### New features

- MS-4838 TTL SDK expiry listener logic for Index Exchange
- MS-4840 TTL SDK expiry listener logic for for InMobi

### Bug fixes

#### Fixed

- MS-3471 Memory Leak in InterstitialAdView
- MS-4831 Intermittent issue when loadLazyAd is called from background thread
- MS-4832 NullPointerException being thrown in certain MRAID implementations ([Github #66](https://github.com/appnexus/mobile-sdk-android/issues/66))
- MS-4833 NullPointerException being thrown while firing the Impression trackers in certain scenarios
- MS-4834 Issue with too many broadcast receivers getting registered, leading to performance degradation

## 7.16
*Released: August 6, 2021*

### Bug fixes

#### Fixed

- MS-4705 Memory leak caused by AdWebView ([Github #57](https://github.com/appnexus/mobile-sdk-android/issues/57))
- MS-4809 NullPointerException while processing the AdResponse ([Github #64](https://github.com/appnexus/mobile-sdk-android/issues/64))
- MS-4810 Performance issues while firing Impression tracker ([Github #63](https://github.com/appnexus/mobile-sdk-android/issues/63))
- MS-4811 Issue with ANMultiAdRequest.stop() ([Github #58](https://github.com/appnexus/mobile-sdk-android/issues/58))
- MS-4823 Issue caused by ANBackgroundThread initialization with Multi Ad Requests

## 7.15
*Released: June 29, 2021*

### New feature

- MS-4749 Add support for Unified ID 2.0 (UID2) ([User ID(s) Mapping on Android](user-id-s-mapping-on-android.md))
- MS-4760 Added support for Google Additional Consent field
- MS-4772 Exposed API in ANMultiAdRequest to stop the Ad Request ([Multi Ad Request for Android](multi-ad-request-for-android.md))

### Mediation partner updates

- MS-4779 Upgraded Google Play Services Ads SDK from 19.7.0 to 20.1.0
- MS-4781 Upgraded Facebook SDK from 6.2.0 to 6.5.0
- MS-4783 Upgraded Smart Ad Server SDK from 7.6.1 to 7.10.0

### Improvements/Bug fixes

- MS-4766 Updated Open Measurement SDK to v1.3.20
- MS-4794 Disabled autoplay for HTML5 Banner Video Ads
- MS-4796 Fixed an issue with Ad text being sent with unescaped single quotes ([Github #61](https://github.com/appnexus/mobile-sdk-android/issues/61))
- MS-4797 Disabled autoDismissDelay when the Interstitial Ad is interacted ([Github #62](https://github.com/appnexus/mobile-sdk-android/issues/62))

## 7.14
*Released: May 26, 2021*

### New feature

- MS-4684 Added flexibility to not fetch User Agent and AAID when calling SDKSettings.init() to improve app launch performance
- MS-4711 Exposed API in Native Custom element to support clickUrl and clickFallbackUrl for Native Ad ([Listen to Native Ad Events on Android](listen-to-native-ad-events-on-android.md))

### Improvements/Bug fixes

- MS-4746 Fixed an issue with Google Mediation adapter not sending multiple values for the same key
- MS-4747 Added initialization check before fetching Bidder Token from Facebook SDK

## 7.13.1
*Released: May 18, 2021*

### Improvements/Bug fixes

- MS-4716 Blocked selection of non-supported 3GPP video type for rendering

## 7.13
*Released: April 28, 2021*

### New feature

- MS-4693 Added support for Cookieless domain requests

## 7.12
*Released: April 19, 2021*

### Improvements/Bug fixes

- MS-4704 Added support for OMID containerGeometry and onScreenContainerGeometry for Instream & OutStream Video Ads
- MS-4727 Added support for custom assets in Native Assembly Renderer

## 7.11
*Released: March 25, 2021*

### Improvements/Bug fixes

- MS-4685 Added API to disable tracking cookies during auction.
- MS-4714 Added improvements to Ad Expiry events for Native Ads.
- MS-4699 Added Accept-Language parameter in the HTTP header for Ad Request.

## 7.10
*Released: February 23, 2021*

### New feature

- MS-4659, MS-4674 Added support for User Id from external sources(Criteo, NetID, LiverRamp, The Trade Desk) ([User ID(s) Mapping on Android](user-id-s-mapping-on-android.md))

### Improvements/Bug fixes

- MS-4671 Added minimum threshold of 100ms for callSetMraidRefreshFrequency
- MS-4679 Fixed ad load issue ([Github #59](https://github.com/appnexus/mobile-sdk-android/issues/59))

### Deprecated APIs

- setExternalUid and getExternalUid methods in NativeAdRequest, VideoAd, BannerAdView, and InterstitialAdView classes are deprecated, use setPublisherUserId and getPublisherUserId in SDKSettings instead ([User ID(s) Mapping on Android](user-id-s-mapping-on-android.md))

## 7.9
*Released: January 28, 2021*

### New feature

- MS-4388 Support to disable passing device IDs in bid requests

### Mediation partner updates

- MS-4663 Upgraded Google AdMob SDK from 19.5.0 to v19.7.0

### Improvements/Bug fixes

- MS-3911 Fetch SDK Version Dynamically in ad request

## 7.8.2
*Released: December 21, 2020*

### Improvements/Bug fixes

- MS-4622 Fixed an Ad load issue with Last Look (Second Price)

## 7.8.1
*Released: December 15, 2020*

### Improvements/Bug fixes

- MS-4598 Fixed an issue with BannerAdView that was causing Ads to be reloaded when BannerAdView was toggled on and off screen
- MS-4620 Added null check for adListener for LazyLoad ([Github #55](https://github.com/appnexus/mobile-sdk-android/pull/55))

## 7.8
*Released: December 4, 2020*

### New feature

- MS-4387 Added support to pass traffic source and external inventory codes in Ad Request ([Support for External Inventory Code and Traffic Source Code on Android](support-for-external-inventory-code-and-traffic-source-code-on-android.md))
- MS-4567 Added support for overriding Country and Zip Codes ([Support for Overriding Country Codes and Zip Codes on Android](support-for-overriding-country-codes-and-zip-codes-on-android.md))

### Mediation partner updates

- MS-4591 Upgraded Facebook SDK to v6.2.0
- MS-4493 Upgraded Google AdMob SDK to v19.5.0

### Improvements/Bug fixes

- MS-4598 Fixed issue for BannerAdView with ReactNative FlatList

## 7.7.1
*Released: October 26, 2020*

### Improvements/Bug fixes

- MS-4575 Updated getCreativeHeight() and getCreativeWidth() to return mediation creative ad size

## 7.7
*Released: October 8, 2020*

### New feature

- MS-4412 Added support for listening to Ad Expiry events for Native Ads ([Listener for onAdAboutToExpire on Android](listener-for-onadabouttoexpire-on-android.md))
- MS-4449 Added support for setting test flags to bypass request filtering (for testing purposes only) ([Set Test Mode for Android](set-test-mode-for-android.md))
- MS-4459 AuctionId information is now available through AdResponseInfo class

### Mediation partner updates

- MS-4418 Discontinued support for Amazon, inMobi, Millennial Media and Mopub adapters ([Github Intent to Implement #52](https://github.com/appnexus/mobile-sdk-android/issues/52))
- MS-4419 Facebook SDK v6.1.0
- MS-4423 SmartAd Server SDK v7.6.1
- MS-4499 Google AdMob SDK v19.4.0

### Improvements/Bug fixes

- MS-4550 Updated GDPR logic. Now priority will be given to IAB TCF2.0 strings

## 7.6
*Released: August 27, 2020*

### New feature

- MS-4232 Added support for executing the Ad request on background thread ([Background Threading on Android](background-threading-on-android.md))
- MS-4361 Added onAdImpression callback for the Native Ads ([Listen to Native Ad Events on Android](listen-to-native-ad-events-on-android.md))
- MS-4463 Support for Open Measurement SDK Open RTB Signals
- MS-4473: Added support for forcing creative Ids in Ad request for test/debug purposes

### Mediation partner upgrade

- MS-4499 Google AdMob SDK v19.3.0

## 7.5.1
*Released: August 6, 2020*

### Improvements/Bug fixes

MS-4464 Fixed crashes with OMID in v7.5

## 7.5
*Released: August 5, 2020*

### New features

- MS-4384 Added support for Auction timeout ([Set the Auction Timeout for Android](set-the-auction-timeout-for-android.md))

### Improvements/Bug fixes

- MS-4233: Updated Open Measurement SDK to v1.3.7
- MS-4360: Ad ResultCode is now a class instead of enum - this fixes issue with result codes getting overridden for concurrent Ad requests

## 7.4.1
*Released: July 15, 2020*

### Improvements/Bug fixes

- MS-4440: Fixed issue with empty TCF 2.0 purpose consent string

## 7.4
*Released: June 29, 2020*

### New feature

- MS-4214 Added (optional) support for lazy loading of AdUnits ([Lazy Load for Android](lazy-load-for-android.md))

### Improvements/Bug fixes

- MS-4231 Added support to respect timeout set in Console
- MS-4284 Implemented support for MRAID 3.0 audioVolumeChange event
- MS-4290 Added support to get Custom Keywords in the JavaScript layer via ANJAM
- MS-4337 Added support to disable Banner demand for BannerAdView
- MS-4381 Fixed MRAID re-sizing issue
- MS-4404 Fixed GDPR reset method to clear Purpose Consent

## 7.3.1
*Released: May 8, 2020*

### Improvements/Bug fixes

- MS-4342 Fixed issue with User Agent string not being passed for Native Ad requests

## 7.3
*Released: April 30, 2020*

### New feature

- MS-4266 Enable OMID SDK support for "friendly obstructions"

### Improvements/Bug fixes

- MS-4294 Fixed Ad Load block when used with MAR
- MS-4287 Support MAR instance initialization without Publisher ID

## 7.2
*Released: March 26, 2020*

### Improvements/Bug fixes

- MS-4200: Support IAB Europe Transparency & Consent Framework v2.0
- MS-4267: All network calls will be made only using secure endpoint

## 7.1
*Released: March 5, 2020*

### New feature

- MS-3956 Added ANAdResponseInfo to return associated data with Ad response
- MS-4075 Added Client Side Rendering for FB mediated Ads.

### Mediation partner upgrade

- MS-4209 Google AdMob SDK v18.3.0

### Improvements/Bug fixes

- MS-3581 InApp Browser Redesign
- MS-3882 Added option to include "publisher_id" in Ad request
- MS-4166 Fixed VideoAd OMID session tracker firing bug

## 7.0
*Released: January 23, 2020*

### New features

- MS-3885 Added support for Multi Ad Request (MAR) ([Multi Ad Request for Android](multi-ad-request-for-android.md))

## 6.2
*Released: December 9, 2019*

### New features

- MS-4097 California Consumer Privacy Act (CCPA) Support ([SDK Privacy for Android](sdk-privacy-for-android.md))

### Bug fixes

- MS-4127 Implemented ssl error handling ([Github #48](https://github.com/appnexus/mobile-sdk-android/issues/48))
- MS-4051 Added error code to identify frequent ad refresh
- MS-4095 Updated OMID partner name
- MS-4086 Fixed OMID Pause multiple calls during application background state

## 6.1.1
*Released: October 29, 2019*

### New features

- MS-4019: Added new API to get SDK Version in SDKSettings.

### Improvements/Bug fixes

- MS-4079: Fixed incorrect percentageInView when OMID geometryChange event is called.

## 6.1
*Released: October 3, 2019*

### New features

- MS-4019: Added new API to Pause/Resume VideoAd ([Show Instream Video Ads on Android](show-instream-video-ads-on-android.md))

### Mediation partner upgrades

- Smart Server SDK v7.2.0
- FacebookAd SDK v5.5.0 (has breaking changes, please look at Mediation Docs - [Mediate with Android SDK](mediate-with-android-sdk.md), for updated integration instruction)
- Google AdMob SDK v18.2.0

### Improvements/Bug fixes

- MS-3976: Fixed escape character breaking VideoAd load
- MS-3989: Upgraded to OMSDK v1.2.19
- MS-4060: Added getCurrentAppOrientation support for MRAID

## 6.0
*Released: August 28, 2019*

### Mediation partner upgrades

- Mopub SDK v5.8.0
- InMobi SDK v8.2.0
- GooglePlay SDK v18.1.1
- SmartAdServer SDK v7.1.1

### Bug fixes/Improvements

- Open Measurement SDK is now supported only on phones running Android Kitkat and above (MS-3962, MS-3978, [Github #43](https://github.com/appnexus/mobile-sdk-android/issues/43))

## 5.5.1
*Released: August 12, 2019*

### Bug fixes/Improvements

- MS-3958: Added Security check to see if it's a valid HTTP URL before loading it.

## 5.5
*Released: July 10, 2019*

### New features

- MS-3778: Added new API to get Video Orientation for BannerVideo and Video Ads

### Mediation partner upgrades/changes

- Removed support for following mediation Adaptor
  - AdColony SDK
  - AdMarvel SDK
  - Chartboost SDK
  - Vdopia SDK
  - Vungle SDK
  - Yahoo SDK

### Bug fixes/Improvements

- MS-3790: Fixed viewability issue

## 5.4
*Released: June 5, 2019*

### New features

- MS-3730: Support Rendering for Banner Native ads

### Mediation partner upgrades/changes

- MS-3814: Updated the deprecated APIs of the Google mediation adapter

### Bug fixes/Improvements

- MS-3800: Added new API to enable publishers to configure skip options for video player

## 5.3
*Released: May 1, 2019*

### New features

- MS-3712: Resize BannerAd API for Mediation ads
- MS-3789: Ability to customize Video Player Options

### Mediation partner upgrades

- MS-3803: Upgraded Google AdMob adapter SDK v17.2.0

### Bug fixes/Improvements

- MS-3784: Improved Open Measurement Event(Session Finish) for BannerAds
- MS-3790: Fixed rendering issue with Banner creative
- MS-3807: Removed unused themes ([Github #41](https://github.com/appnexus/mobile-sdk-android/issues/41))
- MS-3809: Fixed disk read violation issue ([Github #40](https://github.com/appnexus/mobile-sdk-android/issues/40))
- MS-3812: Fixed crashes with Interstitial Ads

## 5.2
*Released: April 3, 2019*

### New features

- MS-3720: Open Measurement SDK support for Native Ads

## 5.1.2
*Released: March 20, 2019*

### Bug fixes

- MS-3763: Do not allow BannerAdView/InterstitialAdView to load an Ad if initialized with ApplicationContext.(ActivityContext is required)

## 5.1.1
*Released: February 26, 2019*

### New features

- MS-3220: Added Countdown Timer to Interstitial Ads

### Bug fixes

- MS-3755: Fixed Assertion Error that occurred while initializing Settings

## 5.1
*Released: January 31, 2019*

### Mediation partner upgrades/changes

- Updated Google AdMob adapter to support UnifiedNativeAd and MediaView requirements
- Upgraded Smart Server SDK v7.0

### Bug fixes

- MS-3375: Force load mraid.js locally to fix MRAID 3.0 viewability issue
- MS-3577: Hide WebChromeClient's custom view if destroy is called on Banner
- MS-3607: Fixed an issue with BannerAd's where AdWebView was getting garbage collected too soon preventing onAdLoaded from getting called.

## 5.0
*Released: December 6, 2018*

### New features

- Universal Tags version 3, including support for Native ad objects
- Support for Native Video
- Open Measurement SDK support for video ads (MS-3388)

### Mediation partner upgrades

- Remove support for Rubicon SDK (MS-3682)

### Bug fixes

- Catch "Out of Memory" exceptions (MS-3192, MS-3582)
- Resolve problems with Interstitial display caused by use of Flavors (MS-3668)

## 4.12
*Released: October 31, 2018*

### New features and Bug fixes

- MS-3606: Updated Smart Adapter to v6.10
- MS-3495: Updated Google Play Ad Adapter (AdMob & DFP) to v16.0.0
- MS-3634: Added new APIs that expose additional description (`desc2`) and main image size for Native Ads
- MS-3439: Added the option to send content_url string in Google Mediation requests; use key: `content_url`
- MS-3583: Ability to pass second_price value to Google DFP Banner Ads.

    *Beta release - please contact your Account Manager for more information about this feature.

## 4.11.2
*Released: August 28, 2018*

- MS-3401: Added an API for enabling/disabling the location access to the creative.
- MS-3406: Updated the Mobile Vast Player.

## 4.11.1
*Released: August 9, 2018*

- MS-3470: Fixed NullPointerException in OM Banner HTML Ad Session
- MS-3457: Fixed NullPointerException in AdFetcher observed in v4.10

## 4.11
*Released: August 3, 2018*

- MS-3199: Added impression count api for Mediated Native creatives
- MS-3444: Added api to restrict allowed media types for Banner Ad
- MS-3292: Fixed NullPointerException in BannerAdView, observed with v4.8.1
- MS-3411: Fixed memory-leak with AdWebView
- MS-3427: Changed the default values for shouldLoadIcon and shouldLoadImage to false

## 4.10
*Released: June 28, 2018*

- MS-3234: Open Measurement SDK Support for HTML Banner Ad's
- MS-3354: Fix for duplicate adLoad when loaded offScreen

## 4.9
*Released: June 19, 2018*

- MS-3083 -- Native for Banner Ad View
- MS-3115 -- Function to set external user id in the SDK for user syncing
- MS-3279 -- Expose click-through URL for banner, native, interstitial & video
- Update Facebook SDK to v4.28.2.

## 4.8.1
*Released: May 24, 2018*

- MS-3262,MS-3272 - WebView loadUrl NPE fix.
- Update InMobi SDK to v7.1.0

## 4.8
*Released: May 10, 2018*

- MS-3221 - GDPR support for SDK
- MS-3188 - Android Interstitial Crash.

## 4.7
*Released: April 12, 2018*

- MS-2113 -- Support autocollapse of interstitials
- MS-3178 -- Implement exposureChange event

## 4.6
*Released: February 26, 2018*

- MS-3024 -- MultiFormat Banner + Video.
- MS-3096 -- getCreativeId() new API for BannerAdView, InterstitialAdView, VideoAd and NativeAdResponse
- MS-3179 -- Fixed NullPointerException in RequestManager

## 4.5
*Released: January 24, 2018*

### Updates

- MS-3087 -- Pre-Roll Placement Video Completion Tracker Not Firing Consistently
- MS-3172 -- Typecasting issue in getAdPlayElapsedTime()

## 4.4
*Released: December 20, 2017*

### Updates

- MS-3097 -- Instream Video new API's to provide info on the video creatives loaded & playing

## 4.3
*Released: November 22, 2017*

- MS-3081 Fixed memory leak issue with Native SDK and Mediation Adapters
- MS-3089 Fixed NullPointerException in continueWaterfall
- MS-3090 Fixed Millenial Media SDK crashes due to receiving callbacks in background thread
- Update Facebook SDK to v4.26.1.

## 4.2
*Released: October 19, 2017*

- MS-3079 Milennial Media SDK causing app crashes in Android
- MS-2862 Support newly added standard fields on the native creative object

## 4.1
*Released: October 10, 2017*

- MS-3070 Upgraded AdMob and fixed Memory leak issue with ad expiry handler in admob mediation
- Updated Rubicon to 6.3.2
- Updated Facebook to 4.26.0

## 4.0
*Released: September 25, 2017*

- MS-2964 migrate from /mob to /ut/v2 endpoint in SDK
- MS-2898 Request with size bigger than the available space should be possible

## 3.5
*Released: August 3, 2017*

- Update AdColony SDK to v3.1.2
- MS-3018 setResizeAdToFitContainer fails when BannerAdView width/height is 0

## 3.4
*Released: July 7, 2017*

- Update Facebook SDK to v4.24.0.

## 3.3
*Released: June 13, 2017*

- Support for VPAID.
- MS-2986 Fix MRAID case where request for portrait orientation resulted in reverse portrait.
- MS-3012 Crash in one-off cases of Android v4.3 where evaluateJavaScript() is not properly supported.
- MS-3013 Crash where internal utility failed to return proper result.

## 3.2
*Released: May 10, 2017*

- MS-2999 Renamed mraid.js to avoid conflicts with other SDK's in the app.
- MS-3011 Fixed Fatal crash IllegalArgumentException in android v4.x
- Added debug options for Instream SDK
- Updated Mediated SDKs
Rubicon SDK updated to 6.3.0

## 3.1
*Released: March 15, 2017*

- MS-2853 Updated ANJAM to update position on the fly
- MS-2957 Fixed a crash with setOrientationProperties in MRAID
- Fixed ut/v2 custom keywords
- Updated Mediated SDKs
Facebook SDK update to 4.20.0

## 3.0
*Released: February 21, 2017*

- MS-2826 Mobile Instream SDK
- MS-2914 Removed provider information from Admarvel mediation adapter AndroidManifest.xml
- Updated Mediated SDKs
InMobi SDK update to 6.1.0

## 2.16
*Released: February 21, 2017*

- MS-2839 Fixed Anjam and sdk communication for creative served in iframe
- MS-2841 Add a "ping" feature to the SDK without anjam.js injection
- MS-2840 New mediation adapter, SmartAdServer Banner and Interstitial for Android
- MS-2852 Added support for placements that accept both native and banner creatives 1x1 for Native.
- Updated Mediated SDKs
MillennialMedia SDK update to 6.3.1
GooglePlay SDK update to 10.0.1

## RC 2.15.1
*Released: November 22, 2016*

- MS-2789 Removed registerActivityLifecycleCallbacks from Google Banner Mediation.
- MS-2794 Removed deprecated methods setAdHeight and setAdWidth from BannerAdView
- MS-2819 Support multiple sizes on BannerAdView. New API introduced `setAdSizes(ArrayList<AdSize> adSizes)`.
- MS-2831 Fixed SDK crashes.

## RC 2.15
*Released: September 22, 2016*

- MS-2581 Added HTTPS support for SDK. New API introduced SDKSettings.useHttps(true).
- MS-2708 Fixed bugs in MutableContextWrapper implementation.
- MS-2710 Removed dependency on Legacy Apache library and moved to java.net.
- MS-2730 Fixed context leak in loadAdOffscreen implementation.
- Updated Mediated SDKs
  - AdColony SDK update to 2.3.6
  - Amazon SDK update to 5.8.1
  - Chartboost SDK update to 6.5.1
  - FaceBook SDK update to 4.15.0
  - GooglePlay SDK update to 9.4.0
  - InMobi SDK update to 5.3.1
  - MillennialMedia SDK update to 6.3.0
  - MoPub SDK update to 4.8.0
  - Vungle SDK update to 4.0.2
  - Yahoo Flurry SDK update to 6.4.2

## RC 2.14
*Released: August 23, 2016*

- MS-2631 Support for new AdSizes in FaceBook banner mediation
- MS-2586 WebView security improved.
- MS-2539 Added onAdCollapse event for Ad dismiss using back button.
- MS-2125 MoPub Native mediation has now been fixed.
- MS-2017 ANJAM JS improved postMessage handling.
- MS-2011 AdWebView context updated with MutableContextWrapper.
- MS-1890 MRAID JS improved event firing.
- Updated Mediated SDKs
  - FaceBook SDK update to 4.14.1

## RC 2.13
*Released: June 27, 2016*

- MS-2332 Fixed interstitial FullScreen videoplayer issue
- MS-2383 MRAID CustomClose
- MS-2324 Prepend viewport to HTML ads
- MS-2382 MRAID number validation changes.
- Thirdparty cookies are now enabled on AdWebview.
- Updated Mediated SDKs
  - FaceBook SDK update to 4.12.1

## RC 2.12
*Released: June 10, 2016*

- MS-2319 Allowed creative to trigger MRAID open click through even when MRAID not enabled in SDK.
- MS-2290 Handled VideoEnabledWebChromeClient crash
- MS-2289 Fixed resizeToFitContainer expanding too much logic.

## RC 2.11
*Released: May 27, 2016*

- MS-2242 Added Facebook AdChoices icon and url to the nativeElements

    Also added NativeAd object of Facebook,InMobi and Yahoo to the nativeElements object
- Gradle Release Automation
- MS-2307 Full Screen interstitial orientation support.
- Updated Mediated SDKs
  
  - FaceBook SDK update to 4.11.0
  - GooglePlay SDK update to 9.0.0
  - MillennialMedia SDK update to 6.1.0
  - MoPub SDK update to 4.6.1
  - Vungle SDK update to 3.3.5
  - Yahoo Flurry SDK update to 6.3.1

## RC 2.10
*Released: April 19, 2016*

- Fix gradle build settings
- MS-2136 Dismiss interstitial on click
- MS-2034 Resize Ad for BannerAdview

## RC 2.9.1
*Released: April 6, 2016*

- MS-2101 Bug fix in AdWebView
- MS-2016 Fixed the AdSize issue in onLayout method of BannerAdview

## RC 2.9
*Released: February 5, 2016*

- MS-1813 AdMarvel Integration - Banner and Interstitial ads
- MS-2030 AdMob Integration - Native ads
- MS-1819 Rubicon Integration - Banner ads
- MS-2046 Handle RejectedExecutionException to fix a one-off crash
- MS-2047 Handle PackageManagerException when System Webview gets updated while using the app
- Updated Mediated SDKs
  - Facebook 4.9.0 - banner, interstitial, native
  - InMobi 5.2.0 - banner, interstitial, native
  - MoPub 4.3.0 - banner, interstitial (Removed the native mediation temporarily due to incompatibility issues)
  - GooglePlay 8.4.0 - banner, interstitial, native

## RC 2.8
*Released: November 20, 2015*

- MS-1702 Support for requesting ads with inventory code and member id
- MS-1745 Update unit tests for inventory code and member id
- Supported networks:
  - AdColony 2.3.0, interstitial, native
  - Amazon 5.6.20, banner, interstitial
  - Chartboost 5.5.3, interstitial
  - Facebook 4.7.0, banner, interstitial, native
  - Google Play services 7.8.0, only depend on the ads library now, DFP/AdMob banner, interstitial
  - InMobi 5.0.0, banner, interstitial, native
  - MM Media 6.0.0, banner, interstitial
  - MoPub 3.13.0, banner, interstitial, native
  - Vdopia lw1.5, banner, interstitial
  - Vungle 3.3.2, interstitials
  - Yahoo Flurry 6.1.0 banner, interstitial, native

## RC 2.7.1
*Released: November 3, 2015*

- MS-1688 InMobi mediation adapters upgraded to support InMobi SDK 5.0.0
- MS-1669 MoPub SDK update to 3.13.0
- MS-1424 Millennial Media mediation adapters upgraded to support MMSDK 6.0.0
- Supported networks:
  - AdColony 2.3.0, interstitial, native
  - Amazon 5.6.20, banner, interstitial
  - Chartboost 5.5.3, interstitial
  - Facebook 4.7.0, banner, interstitial, native
  - Google Play services 7.8.0, only depend on the ads library now, DFP/AdMob banner, interstitial
  - InMobi 5.0.0, banner, interstitial, native
  - MM Media 6.0.0, banner, interstitial
  - MoPub 3.13.0, banner, interstitial, native
  - Vdopia lw1.5, banner, interstitial
  - Vungle 3.3.2, interstitials
  - Yahoo Flurry 6.1.0 banner, interstitial, native

## RC 2.6
*Released: October 9, 2015*

- MS-1627 Bug fix for concurrency modification in RequestParams
- MS-1629 Bug fix for using comma as decimal points when user sets certain languages
- MS-1619 Bug fix for DFP banner impression logging
- MS-1592 Bug fix for InterstitialAdView not passing back onAdCollapsed
- Supported networks:
  - AdColony 2.3.0, interstitial, native
  - Amazon 5.6.20, banner, interstitial
  - Chartboost 5.5.3, interstitial
  - Facebook 4.7.0, banner, interstitial, native
  - Google Play services 7.8.0, only depend on the ads library now, DFP/AdMob banner, interstitial
  - InMobi 4.5.5, banner, interstitial, native
  - MM Media 5.4.0, banner, interstitial
  - MoPub 3.11.0, banner, interstitial, native
  - Vdopia lw1.5, banner, interstitial
  - Vungle 3.3.2, interstitials
  - Yahoo Flurry 6.1.0 banner, interstitial, native

## RC 2.5
*Released: September 1, 2015*

- MS-1512 NPE fix in AdRequest
- MS-1426 Change interstitial timeout from 60 seconds to 4.5 minutes
- MS-1383/1494 Pro-guard settings fix
- MS-1391 fix gradle build issue
- Supported networks:
  - AdColony 2.2.2, interstitial, native
  - Amazon 5.6.20, banner, interstitial
  - Chartboost 5.5.3, interstitial
  - Facebook 4.5.1, banner, interstitial, native
  - Google Play services 7.8.0, only depend on the ads library now, DFP/AdMob banner, interstitial
  - InMobi 4.5.5, banner, interstitial, native
  - MM Media 5.4.0, banner, interstitial
  - MoPub 3.11.0, banner, interstitial, native
  - Vdopia lw1.5, banner, interstitial
  - Vungle 3.3.1, interstitials
  - Yahoo Flurry 6.0.0 banner, interstitial, native

## RC 2.4
*Released: August 6, 2015*

- MS-1370 AdColony totation fix
- MS-1307 AdFetcher refactor
- MS-1326 AdWebView bug fix to support Android lollipop webview
- MS-1320 Yahoo Flurry mediation, banner, interstitial, native, version 5.6.0
- Supported networks:
  - AdColony 2.2.2, interstitial, native
  - Amazon 5.6.20, banner, interstitial
  - Chartboost 5.3.0, interstitial
  - Facebook 4.4.1, banner, interstitial, native
  - Google Play services 7.5.0, only depend on the ads library now, DFP/AdMob banner, interstitial
  - InMobi 4.5.5, banner, interstitial, native
  - MM Media 5.4.0, banner, interstitial
  - MoPub 3.9.0, banner, interstitial, native
  - Vdopia lw1.5, banner, interstitial
  - Vungle 3.3.1, interstitials
  - Yahoo Flurry 5.6.0 banner, interstitial, native

## RC 2.3.1
*Released: July 6, 2015*

- MS-1350 fix native ad response expiration time

## RC 2.3
*Released: June 17, 2015*

- MS-1225 Legacy AdMob/DFP adapter update
- MS-1135 AdColony In-feed video phase 1
- Removed SDK unnecessary dependency on google play services
- Supported networks:
  - AdColony 2.2.2, interstitial, native
  - Amazon 5.6.20, banner, interstitial
  - Chartboost 5.4.1, interstitial
  - Facebook 4.2.0, banner, interstitial, native
  - Google Play services 7.5.0, only depend on the ads library now, DFP/AdMob banner, interstitial
  - InMobi 4.5.5, banner, interstitial, native
  - MM Media 5.4.0, banner, interstitial
  - MoPub 3.8.0, banner, interstitial, native
  - Vdopia lw1.5, banner, interstitial
  - Vungle 3.3.0, interstitials

## RC 2.2
*Released: May 15, 2015*

- MS-1145 Separate invalid networks based on media type
- MS-1110 Chartboost interstitial mediation
- MS-953 InMobi native, banner, interstitial mediation
- MS-952 Detect user interaction on webview
- MS-1075 Vungle interstitial video mediation
- MS-1074 AdColony interstial mediation
- MS-1076 1080 Vdopia mediation, banner and interstitial

## RC 2.1
*Released: March 11, 2015*

- MS-857 MS-920 MS-866 AN native response, click handling, cookie management
- MS-874 offline impression tracking
- MS-914 MoPub native ad adapter
- MS-915 update mediated SDKs, MoPub 3.2.0->3.3.0, Facebook 3.20->3.22, Amazon 5.4.192->5.4.325, GooglePlay->6.5.876
- MS-890 Bug fix for Facebook native adapter
- MS-927 Mraid compliance creative and bug fixes
- MS-657 Clean up many lint warnings
- MS-808 Remove runtime instance checks, overhaul old interstitial ad queue with new class-based model
- MS-859 Release SDK on Maven
- MS-782 closeButtonHandler made static to avoid potential memory leaks, cleaned up gradle lint
- MS-763 Cleaner string building to minimize memory use
- MS-826 If the impbus ever were to return malformed initcb/resultcb URLs, the SDK now fails gracefully on them
- MS-790 Fix lint error in HTTPGet

## RC 2.0
*Released: November 24, 2014*

- MS-885 Facebook adapter exception handling
- MS-751 by default the android SDK now uses a modal dialog box loading animation during conversion loading.
- MS-846 Removed color attribute from XML interstitial setup because of conflicts with google lollipop libs
- MS-855 refactor of AdFethcer and AdView
- MS-876 Add onActivityResume/Pause/Destroy to AdView, to be called by dev
- MS-876 Fix DFP memory leak
- MS-880 update mediated SDKs, Mopub 3.0.0->3.2.0, Facebook 3.18->3.20, Amazon 5.4.78->5.4.192, GooglePlay->6.1.11
- MS-842 native api public interface
- MS-855 location_precision change

## RC 1.20
*Released: October 6, 2014*

### New public APIs

- `AdView.setLoadsInBackground(boolean)`: Controls the SDK's behavior when an ad is clicked. The default behavior (`true`) is to load the landing page in the background until the initial payload finishes loading and present a fully rendered page to the user. Setting this to `false` will cause the in-app browser to immediately become visible to display the un-rendered landing page. Note that setting to `false` when an ad redirects to the app store may cause the in-app browser to briefly flash on the screen.
- `AdView.destroy()`: Whenever a view's activity or fragment is destroyed the developer must call the `destroy()` method of the view. This must be done in the UI thread.
- `Settings.setLocationDecimalDigits(int digitsAfterDecimal)`: This method will ensure that any location information is rounded to the specified number of digits after the decimal. The nominal resolution of digits after the decimal to distance is 2 digits to ~1 km , 3 digits to ~100m , 4 digits to ~10m.
- `BannerView.setAdAlignment(enum AdAlignment)`: Override the alignment of the ad within its container. The default alignment is `CENTER`. Use this method to align to top left, top center, top right, center left, center, center right, bottom left, bottom center, or bottom right.
- `BannerView.transitionAnimation()`: Add an optional animation for banner transitions. By default, the animation feature is disabled. The developer may choose from 4 transitions with optional animation direction and transition time.

### 3rd Party SDK updates

- Mopub 3.0.0
- Amazon 5.3.22
- Google Play 5.0.89
- FB AudienceNetwork 3.18

### Bug fixes

- Added proguard settings for Google Play, MoPub, Facebook and Millennial. These rules should be in the main applications `proguard-rules.txt` file.
- Minimum API level bumped to 9.
- Stability fixes to catch infrequent exceptions.
- Handle a backwards/forward time synchronization gracefully.

### Notes

To enable Amazon monetization your app must call, somewhere in its initialization path:

```
import com.amazon.device.ads.AdRegistration;
AdRegistration.setAppKey("YOUR_APP_KEY");
```
