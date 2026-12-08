---
author: rgaritta
title: Enable Native Assembly for the Server Side
description: Explore server-side Native Assembly in Monetize and create native assemblies for each associated placement to optimize and monetize efficiently.
ms.date: 10/21/2025
ms.service: publisher-monetization
ms.subservice: microsoft-monetize
ms.author: v-garittar
---

# Enable native assembly for the server side

After creating the necessary native assemblies using the **Native Assembly** > **Setup** screen in Monetize, third-party ad server publishers can enable Native Assembly for the server side at the **Publishers** > **Placements** level for each placement that has been associated to a corresponding native assembly. 

> [!NOTE]
> The easiest way to enable server-side Native Assembly is from the Native Assembly renderer edit workflow. You can still use the checkbox on the Inventory Manager edit screen to enable a placement for server-side Native Assembly. 

For more information, see [Configuring a Native Assembly](configuring-a-native-assembly.md).

> [!NOTE]
> The steps outlined here should only be performed by third-party ad server publishers.

1. Navigate to **Publishers** > **Inventory Manager**.
1. Click the number that is displayed in the **Placements** column for the appropriate publisher.
1. Find the corresponding placement by scrolling through the **Placement List**.
1. Click the placement.
1. Click **Full Edit** at the top of the **Placement Details** pane.
1. Scroll down to the **Allowed Media** section.
1. Check the **Native** option.
1. Click **Include** for the **Native** option within the **Search** pane.
1. The **Media Settings** section will expand below **Allowed Media**. Select the **Enable Server-Side Native Assembly** checkbox.
1. Click **Save**.

## Related topic

[Create a Native Assembly](create-a-native-assembly.md)
