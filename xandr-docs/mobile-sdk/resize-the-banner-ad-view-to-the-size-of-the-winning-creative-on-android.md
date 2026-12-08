---
author: rgaritta
title: Resize the Banner Ad View to the Size of the Winning Creative on Android
description: Resize the banner ad view on Android to the size of the winning creative using methods for height and width retrieval.
ms.custom: android-sdk
ms.date: 10/22/2025
ms.service: publisher-monetization
ms.subservice: mobile-sdk
ms.author: v-garittar
---

# Resize the banner ad view to the size of the winning creative on Android

When you win a bid, you might want to resize the banner ad view to the size of the winning creative.

To retrieve the height and width of the winning creative, use the `getCreativeHeight` and `getCreativeWidth` methods.

## Methods
The following methods are supported in this feature:

| Method | Description |
|:---|:---|
| `getCreativeWidth()` | Retrieve the width of the creative for the banner ad view. |
| `getCreativeHeight()` | Retrieve the height of the creative for the banner ad view. |

## Example

```
BannerAdView bav = new BannerAdView(this);
bav.getCreativeWidth();
bav.getCreativeHeight();
```
