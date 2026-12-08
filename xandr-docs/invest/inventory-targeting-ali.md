---
ms.author: v-garittar
author: rgaritta
title: Microsoft Invest - Inventory Targeting (ALI)
description: In this article, learn the different categories of inventory you can target and how to target or exclude specific categories.
ms.date: 10/28/2023
---

# Microsoft Invest - Inventory targeting (ALI)

If you selected **Managed** under **Supply Strategy** (in the **Basic Setup** section of the line item), you can target or exclude the following inventory:

- [Universal Categories](#target-universal-categories)
- [Custom Categories](#target-custom-categories)
- [Direct Inventory](direct-inventory-targeting-ali.md)

To target specific inventory, open the **Inventory & Brand Safety** section. Then select **Edit** next to **Managed Inventory**. Use these settings to limit the inventory your line item will target.

## Universal and custom categories

- **Universal:** Universal categories are defined by Microsoft Advertising. When Microsoft Advertising reviews inventory, we apply these categories based on the inventory's content. For example, a car dealership placement group would be assigned to the "Autos & Vehicles" category. Sellers can apply universal categories when self-reviewing inventory as well.
- **Custom:** Custom categories are defined by sellers. Sellers create these and apply them to slices of their inventory to package their inventory for specific buyers to target.

### Target universal categories

By default, your line item will target all universal categories. However, you can narrow your targeting to include or exclude specific universal categories.

1. On the **Universal Categories** tab, include or exclude universal categories.
    - The **Categories** lists shows all top-level universal categories defined by Microsoft Advertising. You can either include or exclude top-level categories or drill into a category to view its child categories.
    - The **Sub-Categories** list shows all child universal categories in the context of their parent categories. You can either include or exclude sub-categories. Note that when you exclude a top-level category, its sub-categories are not available for further inclusion or exclusion.

    > [!IMPORTANT]
    > When targeting more than one universal category, the categories have an OR relationship. For example, if you target the "News" and "Finance" categories, you will bid on inventory that is in either category. The inventory does not need to be in both categories.

1. Select **Add**.

### Target custom categories

By default, your line item will target all custom categories. However, you can narrow targeting to include or exclude specific custom categories that you have applied to your own placement groups and/or placements for direct buying as well as custom categories that other sellers have exposed to you for third-party buying.

1. On the **Custom Categories** tab, include or exclude custom categories.

    > [!IMPORTANT]
    > When targeting more than one custom category, the categories have an OR relationship. For example, if you include "Custom Category 1" and "Custom Category 2", you will bid on inventory that is in either category. The inventory does not need to be in both categories.

1. Select **Add**.

## Related topics

- [Augmented Line Items (ALI)](augmented-line-items-ali.md)
- [Basic Buy-side Setup Procedures](basic-buy-side-setup-procedures.md)
- [Buy-Side Targeting](buy-side-targeting.md)
- [Create an Augmented Line Item](create-an-augmented-line-item-ali.md)
- [Create an Insertion Order](create-an-insertion-order.md)
- [Deal Targeting (ALI)](deal-targeting-ali.md)
- [Object Hierarchy](object-hierarchy.md)
