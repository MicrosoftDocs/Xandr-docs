---
author: rgaritta
title: Config Service
description: Learn about the Configuration service, their REST API, parameters, JSON requests, and responses with thorough examples.
ms.date: 4/7/2026
ms.service: publisher-monetization
ms.subservice: digital-platform-api
ms.author: v-garittar
---

# Configuration Service

Once inventory has been [Integrated with Prebid Server Premium (PSP)](../monetize/integrate-with-psp.md), [Cross-Partner Settings](../digital-platform-api/cross-partner-settings-service.md) have been reviewed, and [Demand partners](../digital-platform-api/demand-partner-service.md) have been enabled, inventory must be mapped to demand partners via PSP configurations. These mappings allow PSP to send bid requests with demand partners’ parameters so the partners can identify the inventory and better represent it to their buyers, increasing yield and honoring publisher settings such as floors and ad quality.

- Each configuration targets a portion of publisher inventory in Monetize by using one or more dimensions—such as placement, placement group, publisher, geography, inventory type, or key-value.
- Each configuration includes one or more demand partners the publisher would like to bid on the inventory
- Each demand partner specifies the required and optional parameters they want to receive in their [open-source Prebid Server Go adapter](https://docs.prebid.org/dev-docs/pbs-bidders.html), which are surfaced in PSP. These allow the partner to match the bid request to objects in their platform
- Publishers fill out demand partner parameters with values mapped to objects in each partner’s platform, typically another supply-side platform (SSP)

## Demand partner requirements

All demand partners the publisher would like to bid on the inventory defined in a PSP configuration must be added to the same configuration. Before creating the first set of configurations, review requirements with each of the planned PSP demand partners to determine a mapping strategy. Some partners pull information dynamically from the bid request (ad size, geographic location, language, etc.) while others may require separate parameter mappings, and in turn, PSP configurations. If a demand partner requires very granular mapping to objects in their platform, that will determine how other partners are mapped and how many configurations are required. The better a demand partner can identify the inventory (either through the bid request or static Prebid parameters), the more information they can provide to their buyers, increasing publisher revenue.

Demand partner parameters can be found:

- In the PSP configuration service, as detailed below, or [within the UI](../monetize/add-edit-or-delete-a-psp-configuration.md) itself.
- [On the Prebid site](https://docs.prebid.org/dev-docs/pbs-bidders.html) which provides full context and details.
- In the [PSP demand partner schema service](demand-partner-schema-service.md).

The documentation below describes how to create and manage configurations via API. Configurations can also be managed [through the UI](../monetize/add-edit-or-delete-a-psp-configuration.md).

## REST API

| HTTP Method | Endpoint | Description |
|:---|:---|:---|
| `GET` | [https://api.appnexus.com/prebid/config](https://api.appnexus.com/prebid/config) | Return all of the Prebid configurations. |
| `GET` | [https://api.appnexus.com/prebid/config/{prebidSettingsId}](https://api.appnexus.com/prebid/config/{prebidSettingsId}) | Return specific Prebid configurations. |
| `POST` | [https://api.appnexus.com/prebid/config](https://api.appnexus.com/prebid/config) | Add a new Prebid configuration. |
| `PUT` | [https://api.appnexus.com/prebid/config/{prebidSettingsId}](https://api.appnexus.com/prebid/config/{prebidSettingsId}) | Update an existing Prebid configuration. |
| `PATCH` | [https://api.appnexus.com/prebid/config/{prebidSettingsId}](https://api.appnexus.com/prebid/config/{prebidSettingsId}) | Update a portion of the existing Prebid configurations. |
| `DELETE` | [https://api.appnexus.com/prebid/config/{prebidSettingsId}](https://api.appnexus.com/prebid/config/{prebidSettingsId}) | Delete an existing Prebid configuration. |

### GET

Returns all Prebid configurations for the caller's member. Results are returned as JSON.

#### Parameters

| Property | Scope | Type | Description |
|:---|:---|:---|:---|
| `status_filter` | string | Optional | Filter results based on whether a configuration is enabled or disabled. Pass the `status_filter` argument in the query and set the value to either *enabled* or *disabled*. |

#### Example call using curl with status filter arguments

```
curl --header "Content-Type: application/json" https://api.appnexus.com/prebid/config?status_filter=enabled
```

#### Example call using curl to return a specific configuration

Append the configuration ID as the last component of the URL.

```
curl --header "Content-Type: application/json"https://api.appnexus.com/prebid/config/{prebidSettingsId}
```

#### Responses

A successful response will return JSON containing the member's cross-partner settings and all of their PSP configurations. Including a specific `prebidSettingsId` in the query string will lead to a response containing only that configuration.

| Property | Type | Description |
|:---|:---|:---|
| `bidder_timeout_ms` | integer | This is defined in the [cross-partner-settings service](cross-partner-settings-service.md). |
| `configs` | array | Container with the configs objects for the member or a specific configuration object. For items contained in a configuration object, see the [configuration properties](#config-properties) table below. |
| `deleted` | integer | Indicates if the object has been deleted. Permitted values are: <br>`0` = active, <br>`1` = deleted |
| `demand_partner_settings` | array | The demand partner properties. For the items contained in the `demand_partner_settings` object, see the [demand partner settings](#demand-partner-settings) table below. |
| `id` | integer |  - When the request does not specify a `prebidSettingsId`, the first ID in the response represents the unique [cross-partner settings ID](cross-partner-settings-service.md) for the member. The [configs object](#config-properties) includes the id values of each configuration. <br> - When the request specifies a `prebidSettingsId`, that will be the unique identifier in the response. This id is referred to as prebid_settings_id in other endpoints of this API. |
| `last_modified` | string | The most recent modification date of the configuration object. |
| `last_modified_by` | string | The user who made the last modification to the configuration object. |
| `member_id` | integer | The ID of the member associated with the configurations. |
| `price_granularity` | object | Defines the CPM price buckets into which demand partner bids will be grouped in the ad server. See the [price granularity](#price-granularity) table below. Object is managed via the [cross-partner-settings service](cross-partner-settings-service.md).|
| `total_configs` | integer | The number of configurations returned. |

### Demand partner settings

| Property | Type | Description |
|:---|:---|:---|
| `bid_cpm_adjustment` | float | A multiplier value applied to the Demand Partner's CPM bid price to adjust how the bids compete in the auction. See the [Demand Partner Service](demand-partner-service.md) for more information. |
| `enabled` | integer | Indicates if the demand partner has been enabled or disabled. Permitted values are:<br>`1`= enabled, <br>`0`= disabled |
| `id` | integer | The id for the demand partner settings. |
| `name` | string | The name of the demand partner. See the [Demand Partner Service](demand-partner-service.md) for more information.|

### Config properties

| Property | Type | Description |
|:---|:---|:---|
| `deleted` | integer | Indicates that the configuration object is not available for use but its data is still viewable. Permitted values are: <br>`0` = active, <br>`1` = deleted |
| `demand_partner_config_params` | array | A container with the demand partner's adapter parameters and the values they will receive in bid requests from PSP. For items contained in the `demand_partner_config_params` object, see the [demand partner configs properties](#demand-partner-configs-properties) table below. |
| `enabled` | integer | Indicates if the configuration is enabled or disabled. Permitted values are:<br>`1`= enabled, <br>`0`= disabled |
| `id` | integer | This ID is referred to as `prebid_settings_id` in other endpoints of the API.|
| `last_modified` | string | The most recent modification date of the configuration. Formatted as date-time. |
| `last_modified_by` | string | The user who made the last modification to the configuration object.|
| `member_id` | integer | The ID of the member associated with the configurations.|
| `name` | string | The name of the configuration. |
| `targeting_level_code` | integer | The type of object associated with the configuration: <br> - `4` line item/targeting profile|
| `targeting_id` | integer | The identifier of the object that the configuration is associated with (for example, a line item). Requests are sent to demand partners when the bid request matches the targeting of the line item or profile. The line item must be a 'psp' subtype, created by the [PSP campaign objects service](campaign-object-service.md), which automatically creates and links the line item to the profile.|
| `targeting_metadata` | object | Includes modifiers for the targeting object. For details about the items contained in the `targeting_metadata` object, see the [Targeting Metadata Properties](#targeting-metadata-properties) table. The `targeting_metadata.priority` field is required. |
|`psp_profile`|object|The `profile` object defines the inventory targeting attributes used to match bid requests to PSP configurations.<br><br>The profile is either:<br>1. Automatically generated when using the PSP UI, or  <br>2. Created based on user input through the `psp-campaign-objects` API. <br><br>To modify a profile, use the [`psp-campaign-objects`](campaign-object-service.md) API. The configuration service returns the `psp_profile` object in `GET` responses only.|

### Targeting metadata properties

| Property | Type | Description |
|:---|:---|:---|
| `priority` | integer | Each auction uses one PSP configuration and its set of demand partner parameters. <br> When multiple configurations match an auction: <br> &nbsp; - The configuration with the highest user-defined *Priority* is selected. <br> &nbsp; - If multiple configurations share the same *Priority*, the one with the higher (more recent) ID is used.|

### Demand partner configs properties

| Property | Type | Description |
|:---|:---|:---|
| `deleted` | integer | Indicates that the configuration object is not available for use but its data is still viewable. Permitted values are: <br>`0` = active, <br>`1` = deleted |
| `enabled` | integer | Indicates if the Demand Partner has been enabled or disabled. For more information, see the [Demand Partner Service](demand-partner-service.md).<br>Permitted values are:<br>`1`= enabled, <br>`0`= disabled |
| `id` | integer | The id of the parameter mappings for the specific demand partner. |
| `last_modified` | string | The most recent modification date of the `demand_partner_config`. |
| `last_modified_by` | string | The person who made the last modifications to the `demand_partner_config`. |
| `member_id` | integer | The member_id associated with the `demand_partner_config`. |
| `name` | string | The [Prebid bidder name](../monetize/prebid-server-premium-demand-partner-integrations.md) for the Demand Partner. |
| `params` | object | The partner-specific parameters and mapped values. For more information, see the [Demand Partner Params Service](prebid-demand-partner-params-service.md). |
| `prebid_settings_id` | integer | The ID of the configuration which can contain multiple demand partner parameter mappings. |

### Price granularity

Price granularity defines the CPM price buckets into which demand partner bids will be grouped in the ad server. This is defined in the [Cross-Partner Settings Service](cross-partner-settings-service.md).

| Property | Type | Description |
|:---|:---|:---|
| `currency_code` | string | A string containing the desired currency code for price bucket calculations. It must be part of the [Microsoft-approved list of currencies](../monetize/currency-support.md). |
| `label` | string | The type of scale as defined in [Prebid documentation](https://docs.prebid.org/adops/price-granularity.html) (low, medium, high, auto, dense, custom). See the [cross-partner-settings service](cross-partner-settings-service.md).|
| `precision` | integer | The number of decimal places to which the price is rounded. The default is two decimal places, so a price of 2.1234 would be rounded to 2.12. |
| `ranges` | object | Container object describing the price granularity range. |
| `ranges.max` | integer | The maximum length of the range. |
| `ranges.increment` | float | The amount to increment through the range. |

### Profile

The `profile` object contains the inventory targeting attributes used to match bid requests to PSP configurations.

The profile is:
- Automatically generated when using the PSP UI, or  
- Created from user input through the `psp-campaign-objects` API.

To update a profile, use the [`psp-campaign-objects`](campaign-object-service.md) API. The configuration service returns the `psp_profile` object in `GET` responses only.

| Property | Type | Description |
|:---|:---|:---|
| `psp_profile` | object | Determines which publisher bid requests trigger the PSP configuration. For structure and details, see the [profile service](profile-service.md) documentation. This object is created and updated through the PSP UI or the `psp-campaign-objects` service. |

### Pagination

The number of responses can be limited by passing the `num_elements` argument. Which element to start viewing can be set through the `start_element` argument.

| Property | Type | Description |
|:---|:---|:---|
| `num_elements` | int | How many elements to return. For example, start at object # 4 and return 3 objects, or # 4, 5, 6. |
| `start_element` | int | The number at which to start counting. |

#### Example call to limit to fifteen results and to start the results at the tenth element

The elements returned will be indexed from the 10th through the twenty-fifth.

```
GET https://api.appnexus.com/prebid/config?num_element=15&start_element=10
```

#### Example response

```

{
  "id": 450,
  "member_id": 13859,
  "bidder_timeout_ms": 500,
  "price_granularity": {
    "label": "Auto",
    "currency_code": "USD",
    "precision": 2,
    "ranges": [
      {
        "max": 5,
        "increment": 0.05
      },
      {
        "max": 10,
        "increment": 0.1
      },
      {
        "max": 20,
        "increment": 0.5
      }
    ]
  },
  "deleted": 0,
  "last_modified_by": "user123",
  "last_modified": "2024-08-21T16:37:24.000Z",
  "demand_partner_settings": {
    "appnexus": {
      "id": 2045,
      "bid_cpm_adjustment": 0.7,
      "enabled": 1
    },
    "openx": {
      "id": 2065,
      "bid_cpm_adjustment": 1,
      "enabled": 0
    },
    "ix": {
      "id": 2106,
      "bid_cpm_adjustment": 0.9,
      "enabled": 1
    },
    "adform": {
      "id": 2110,
      "bid_cpm_adjustment": 1,
      "enabled": 1
    }
  },
  "total_configs": 2,
  "configs": [
    {
      "id": 87053,
      "member_id": 13859,
      "name": "ConfigName1",
      "targeting_level_code": 4,
      "targeting_id": 25172737,
      "enabled": 1,
      "targeting_metadata": {
        "priority": 10
      },
      "deleted": 0,
      "last_modified_by": "user123",
      "last_modified": "2024-07-17T18:17:56.000Z",
      "demand_partner_config_params": [
        {
          "id": 619584,
          "member_id": 13859,
          "prebid_settings_id": 87053,
          "name": "ix",
          "params": {
            "size": null,
            "siteId": "yyy.com"
          },
          "enabled": 1,
          "deleted": 0,
          "last_modified_by": "user123",
          "last_modified": "2024-07-17T18:36:40.000Z"
        }
      ],
      "psp_profile": {
        "id": 147870841,
        "description": "",
        "country_action": "include",
        "supply_type_action": "include",
        "advertiser_id": 11125655,
        "created_on": "2025-10-23 18:02:50",
        "country_targets": [
          {
            "id": 59,
            "name": "Germany",
            "code": "DE",
            "active": true
          },
          {
            "id": 233,
            "name": "United States",
            "code": "US",
            "active": true
          }
        ],
        "supply_type_targets": [
          "mobile_app",
          "mobile_web",
          "web"
        ],
        "ad_type_targets": [
          {
            "id": 2,
            "name": "video"
          }
        ],
        "placement_targets": [
          {
            "id": 36707024,
            "action": "include",
            "name": "Placement Name 1",
            "deleted": 0,
            "site_id": 7908985,
            "site_name": "Placement Group 1",
            "publisher_id": 2545613,
            "publisher_name": "Publisher 1"
          }
        ]
      }
    },
    {
      "id": 87784,
      "member_id": 13859,
      "name": "ConfigName2",
      "targeting_level_code": 4,
      "targeting_id": 25175861,
      "enabled": 1,
      "targeting_metadata": {
        "priority": 10
      },
      "deleted": 0,
      "last_modified_by": "user123",
      "last_modified": "2024-07-31T21:34:34.000Z",
      "demand_partner_config_params": [
        {
          "id": 619080,
          "member_id": 13859,
          "prebid_settings_id": 87784,
          "name": "openx",
          "params": {
            "unit": "3456",
            "platform": null,
            "delDomain": "abc.com",
            "customFloor": null,
            "customParams": null
          },
          "enabled": 0,
          "deleted": 0,
          "last_modified_by": "user123",
          "last_modified": "2024-08-21T21:10:28.000Z"
        },
        {
          "id": 619081,
          "member_id": 13859,
          "prebid_settings_id": 87784,
          "name": "ix",
          "params": {
            "size": null,
            "siteId": "abc.com"
          },
          "enabled": 1,
          "deleted": 0,
          "last_modified_by": "user123",
          "last_modified": "2024-07-17T18:36:06.000Z"
        },
        {
          "id": 625915,
          "member_id": 13859,
          "prebid_settings_id": 87784,
          "name": "adform",
          "params": {
            "inv": null,
            "mid": "1414158",
            "mname": null,
            "priceType": null
          },
          "enabled": 1,
          "deleted": 0,
          "last_modified_by": "user123",
          "last_modified": "2024-07-17T18:36:09.000Z"
        }
      ],
      "psp_profile": {
        "id": 147870841,
        "description": "",
        "country_action": "include",
        "supply_type_action": "include",
        "advertiser_id": 11125655,
        "created_on": "2025-10-23 18:02:50",
        "country_targets": [
          {
            "id": 59,
            "name": "Germany",
            "code": "DE",
            "active": true
          },
          {
            "id": 233,
            "name": "United States",
            "code": "US",
            "active": true
          }
        ],
        "supply_type_targets": [
          "mobile_app",
          "mobile_web",
          "web"
        ],
        "ad_type_targets": [
          {
            "id": 2,
            "name": "video"
          }
        ],
        "placement_targets": [
          {
            "id": 36707024,
            "action": "include",
            "name": "Placement Name 2",
            "deleted": 0,
            "site_id": 7908985,
            "site_name": "Placement Group 2",
            "publisher_id": 2545613,
            "publisher_name": "Publisher 2"
          }
        ]
      }
    }
  ]
}
       
```

### POST

Enables the creation of a new configurations object.
The `demand_partner_config_params.enabled` field must not be included in any requests to this service. The value is inherited from the status of the partner in the [demand partner service](demand-partner-service.md).

 > [!NOTE]
 > Media type selections are no longer defined in the configuration service. Use the [PSP campaign object service's](campaign-object-service.md) `ad_type_targets` array to define those values.

#### Example call using curl

```
curl -d @config.json -X POST --header "Content-Type: application/json" 'https://api.appnexus.com/prebid/config'
```

#### POST: Parameters

| Property | Type | Scope | Description |
|:---|:---|:---|:---|
| `demand_partner_config_params` | array | Required | A container with the demand partner's adapter parameters and the values they will receive in bid requests from PSP. For items contained in the `demand_partner_config_params` object, see the [demand partner configs properties](#post-demand-partner-configs-properties) table below.|
| `enabled` | integer | Required | Indicates whether the configuration is enabled or disabled. Permitted values are:<br>`1`= enabled, <br>`0`= disabled |
| `name` | string | Required | The name of the configuration. |
| `targeting_id` | integer | Required | The identifier of the object that the configuration is associated with (for example, a line item). Requests are sent to demand partners when the bid request matches the targeting of the line item or profile. The line item must be a 'psp' subtype, created by the [PSP campaign objects service](campaign-object-service.md), which automatically creates and links the line item to the profile.|
| `targeting_metadata` | object | Optional | Includes modifiers for the targeting object. See the [Targeting Metadata Properties](#targeting-metadata-properties) table for items contained in the `targeting_metadata` object. `targeting_metadata.priority` is required. |

#### POST: Demand partner configs properties

| Property | Type | Scope | Description |
|:---|:---|:---|:---|
| `name` | string | Required | The [Prebid bidder name](../monetize/prebid-server-premium-demand-partner-integrations.md) for the Demand Partner. |
| `params` | object | Required | The partner-specific parameters and mapped values. For more information, see the [Demand Partner Params Service](prebid-demand-partner-params-service.md). |

#### POST: Targeting metadata properties

| Property | Type | Scope | Description |
|:---|:---|:---|:---|
| `priority` | integer | Required | Each auction uses one PSP configuration and its set of demand partner parameters. <br> When multiple configurations match an auction: <br> &nbsp; - The configuration with the highest user-defined *Priority* is selected. <br> &nbsp; - If multiple configurations share the same *Priority*, the one with the higher (more recent) ID is used. |

#### Example JSON request

```

{
    "name": "ConfigName1",
    "targeting_id": 22378872,
    "enabled": 0,
    "targeting_metadata": {
        "priority": 20
    },
    "demand_partner_config_params": [
        {
            "id": 1718542,
            "member_id": 13859,
            "name": "appnexus",
            "params": {
                "placement_id": 123456
            }
        }
    ]
}
            
```

#### Response

A successful response will return the new configuration object.

#### POST: Example JSON response

```
{
    "id": 196038,
    "member_id": 13859,
    "name": "ConfigName1",
    "targeting_level_code": 4,
    "targeting_id": 22378872,
    "enabled": 1,
    "targeting_metadata": {
        "priority": 20
    },
    "deleted": 0,
    "last_modified_by": "user123",
    "last_modified": "2024-08-22T21:24:40.000Z",
    "demand_partner_config_params": [
        {
            "id": 1718542,
            "member_id": 13859,
            "prebid_settings_id": 196038,
            "name": "appnexus",
            "params": {
                "placement_id": 123456
            },
            "enabled": 1,
            "deleted": 0,
            "last_modified_by": "user123",
            "last_modified": "2024-08-22T21:24:40.000Z"
        }
    ]
}
                
```

### PUT

Overwrite an existing Prebid configuration. Include the `prebidSettingsId` as the last component of the URL path. Pass the update information as JSON in the body of the request.

The `demand_partner_config_params.enabled` field must not be included in any requests to this service. The value is inherited from the status of the partner in the [demand partner service](demand-partner-service.md).

#### PUT: Example call using curl

```
curl -d @config-update.json -X PUT --header "Content-Type: application/json https://api.appnexus.com/prebid/config/{prebidSettingsId}
```

#### PUT: Example JSON request

```
{
    "name": "ConfigName1",
    "targeting_id": 22378872,
    "enabled": 0,
    "targeting_metadata": {
        "priority": 20
    },
    "demand_partner_config_params": [
        {
            "id": 1718542,
            "member_id": 13859,
            "prebid_settings_id": 196038,
            "name": "appnexus",
            "params": {
                "placement_id": 123456
            }
        }
    ]
}
```

#### PUT: Response

Returns a Prebid configuration object.

### PATCH

Partially update an existing Prebid configuration. Include the `prebidSettingsId` as the last component of the path. Pass the update information as JSON in the body of the request. The request must include a top-level `config` object that contains the other elements to be updated.

The `demand_partner_config_params.enabled` field must not be included in any requests to this service. The value is inherited from the status of the partner in the [demand partner service](demand-partner-service.md).

#### PATCH: Example call using curl

```
curl -d @config-update.json -X PATCH --header "Content-Type: application/json https://api.appnexus.com/prebid/config/{prebidSettingsId}
```

#### PATCH: Example JSON request

```
{
    "config": {
        "enabled": 0
    }
}
```

#### PATCH: Response

Returns a Prebid configuration object.

### DELETE

Delete an existing Prebid configuration. Include the `prebidSettingsId` as the last component of the path.

#### DELETE: Example call using curl

```
curl -X DELETE https://api.appnexus.com/prebid/config/{prebidSettingsId}
```

#### DELETE: Response

On success, the configuration indicated will be returned as a JSON object with the deleted property set to `1`. It will no longer be available within the system. All sub-objects will also be deleted.

## Related topics

- [PSP Campaign Objects Service](campaign-object-service.md)
- [Demand Partner Schema Service](demand-partner-schema-service.md)
- [Demand Partner Service](demand-partner-service.md)
- [Prebid Demand Partner Params Service](prebid-demand-partner-params-service.md)
- [Ad Sizes Service](ad-sizes-service.md)
- [Media Type Service](media-type-service.md)
- [Cross-Partner Settings Service](cross-partner-settings-service.md)
- [Create a New PSP Configuration](../monetize/create-a-psp-configuration.md)
- [Prebid Server Premium Demand Partner Integrations](../monetize/prebid-server-premium-demand-partner-integrations.md)
- [Common Issues and Best Practices](../monetize/psp-common-issues-and-best-practices.md)
