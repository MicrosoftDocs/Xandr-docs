---
author: rgaritta
title: Network Relationship Diagram
description: The network relationship diagram shows the relationships between Ad Networks' API services, except for the profile object.
ms.date: 10/22/2025
ms.service: publisher-monetization
ms.subservice: digital-platform-api
ms.author: v-garittar
---

# Network relationship diagram

Below is a diagram outlining the relationships between some of the core API services for Ad Networks. You'll note that this mimics the User Interface setup with the exception of the profile object. On the back end, campaigns are created through a combination of a profile object, which includes targeting information, and a campaign object, which includes start and end dates, budget, and associated creatives.

:::image type="content" source="media/network-relationship.png" alt-text="Diagram that outlines the relationships between some of the core API services for Ad Networks.":::

Details for each of the API services displayed above can be found on their respective documentation UI pages:

- [Member Service](./member-service.md)
- [Publisher Service](./publisher-service.md)
- [Site Service](./site-service.md)
- [Placement Service](./placement-service.md)
- [Advertiser Service](./advertiser-service.md)
- [Line Item Service](./line-item-service.md)
- [Campaign Service](./campaign-service.md)
- [Profile Service](./profile-service.md)
- [Creative Service](./creative-service.md)
