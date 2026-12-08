---
author: rgaritta
title: Bidder Info Service
description: In this article, find information about the Bidder Info Service along with an example response.
ms.date: 4/7/2026
ms.service: publisher-monetization
ms.subservice: digital-platform-api
ms.author: v-garittar
---

# Bidder info service

The Bidder Info Service returns the capabilities of each bidder. This includes the platforms, such as app or site, and the mediaTypes, such as banner, that the bidder will bid on. The service also returns a contact email for the bidder maintainer and the current status of the bidder. For more information about available demand partners and their capabilities, see [PSP Demand Partner Integrations](../monetize/prebid-server-premium-demand-partner-integrations.md).

## REST API

| HTTP Method | Endpoint | Description |
|---|---|---|
| `GET` | `https://api.appnexus.com/prebid/bidder-info` | Return all bidder information for this config. |

## Example response

The response is a JSON object containing bidder info objects.

```
{
  "1accord": {
    "status": "ACTIVE",
    "usesHttps": false,
    "maintainer": {
      "email": "tech@nexx360.io"
    },
    "capabilities": {
      "app": {
        "mediaTypes": [
          "banner",
          "video",
          "native",
          "audio"
        ]
      },
      "site": {
        "mediaTypes": [
          "banner",
          "video",
          "native",
          "audio"
        ]
      }
    },
    "aliasOf": "nexx360"
  },
  "triplelift": {
    "status": "ACTIVE",
    "usesHttps": true,
    "maintainer": {
      "email": "prebid@triplelift.com"
    },
    "capabilities": {
      "app": {
        "mediaTypes": [
          "banner",
          "video"
        ]
      },
      "site": {
        "mediaTypes": [
          "banner",
          "video"
        ]
      }
    }
  },
  "pubmatic": {
    "status": "ACTIVE",
    "usesHttps": true,
    "maintainer": {
      "email": "header-bidding@pubmatic.com"
    },
    "capabilities": {
      "app": {
        "mediaTypes": [
          "banner",
          "video",
          "native"
        ]
      },
      "site": {
        "mediaTypes": [
          "banner",
          "video",
          "native"
        ]
      }
    }
  }
}
```

