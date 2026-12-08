---
author: rgaritta
title: Microsoft Monetize - Invalid Postal and ZIP Codes
description: In this article, learn why certain real ZIP or postal codes can be marked as invalid within the Microsoft Advertising geography targeting system.
ms.date: 10/21/2025
ms.service: publisher-monetization
ms.subservice: microsoft-monetize
ms.author: v-garittar
---

# Microsoft Monetize - Invalid postal and ZIP codes

Certain real ZIP or postal codes can be invalid within the Microsoft Advertising geography targeting system. This happens when [Digital Envoy](https://www.digitalelement.com/), a Microsoft Advertising partner that handles geolocation data, can't recognize a ZIP or postal code's existence because no IP address (internet user) has been associated with it.

Postal codes that don't exist in the system often represent obscure or otherwise small geographical zones with minimal internet activity. Additionally, certain ZIP or postal codes that are in close proximity to or overlap with other ZIP or postal codes may be considered invalid. Digital Envoy constantly updates its postal code database, so a ZIP or postal code's invalid status within the Microsoft Advertising geography targeting system is always subject to change.

## Related topics

- [Postal Code Lists](postal-code-lists.md)
- [Geography Targeting](geography-targeting.md)
- [Additional Geo Restrictions](additional-geo-restrictions-ali.md)
