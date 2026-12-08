---
ms.author: v-garittar
author: rgaritta
title: Data Service
description: In this article, understand what data service is and the various features and functions associated with it.
ms.service: publisher-monetization
ms.subservice: yield-analytics-api
ms.date: 10/28/2023
---

# Data service

## Overview

The Yield Analytics Data API exposes functionality for searching of available data and configs from within the Yield Analytics environment.

## Content types

The Service REST API is currently designed to support the following content type:

- JSON - using `Content-type: application/json`

Selecting the desired content type is a choice the API developer should make on a case by case basis. API functionality is symmetrical across content types. API developers may specify the desired content type in the HTTP GET or POST method parameters or via their AJAX or HTTP client library.

## Error checking and status codes

API developers should check the HTTP response codes returned from the service REST API to detect errors propagated from API calls. Successful calls to the service will result in 200 range response codes. 400 and 500 range http responses denote errors. The specific response codes and text will likely undergo change during BETA development of the API, however, the ranges will not.

## Security

The service API exposes application data in a secure manner. Use of API functionality is restricted to authenticated users and is exposed over secure transport protocols. Access to the API must take place within the following context:

## Authentication
For more information on authentication, see [Yield Analytics API - Authentication Process](api-authentication.md)

<!--
- **Example cURL authentication**

  Authentication occurs by passing credentials via http headers on each request.

  ```
  - username: curl -H "username:username"
  - password: curl -H "password:password"
  ```

- **Example HTTPS authentication**

  ```
  GET /api/v1/rest/
  HTTPS/1.1
  Host: yieldanalytics.xandr.com
  Accept: application/xml, application/json
  Content-Type: application/json
  username: {{username}}
  password: {{password}}      
  ```
- **HTTPS authentication response**
The request returns a token that remains valid for 2 hours. We suggest using "-b cookies -c cookies" in the POST request to store the token in a cookie.

```
$ curl -b cookies -c cookies -X POST -d @auth 'https://api.appnexus.com/auth'  
{  
   "response": {  

          "status": "OK",  

          "token": "h20hbtptiv3vlp1rkm3ve1qig0",  

          "dbg_info": {  

                ...  

        }  
    } 
} 
```

> [!NOTE]
> - 'Authorization' is set to "No Auth"; the settings below are to be placed in the 'Headers' tab.
-->

## Confidentiality

Confidentiality is maintained by using Secure Socket Layer based communication to interact with the Yield Analytics API. API developers should prefer use of HTTPS over HTTP insecure communication whenever possible. Consult your HTTP Client library on how to enable HTTP over SSL when developing outside of a web browser context.

## Host

```
https://api.appnexus.com/imf/
```


## Paths

### Get alias columns

```
GET /api/v1/rest/data/aliasColumns
```

- **Description**

  Get request to read a collection of alias columns.

- **Parameters**
  
  | Type | Name | Description | Required | Schema |
  |---|---|---|---|---|
  | HeaderParameter | username | Your username for accessing the Yield Analytics API | true | string |
  | HeaderParameter | password | Your password for accessing the Yield Analytics API | true | string |

- **Responses**
  
  | HTTP Code | Description | Schema |
  |---|---|---|
  | 200 | OK | [AliasColumns](#aliascolumns) |

- **Consumes**

  application/json

- **Produces**

  - application/xml
  - application/json

- **Tags**

  Data Resource

- **Example cURL request**

  ```
  $ curl 'https://api.appnexus.com/imf/v1/rest/data/aliasColumns' -i -H 'Content-Type: application/json' -H 'Accept: application/json' -H 
  'username: {{username}}' -H 'password: {{password}}'
  ```

- **Example HTTP request**

  ```
  GET /api/v1/rest/data/aliasColumns HTTP/1.1
  Content-Type: application/json
  Accept: application/json
  username: {{username}}
  password: {{password}}
  Host: https://api.appnexus.com/imf/
  ```

- **Example HTTP response**

  ```
  HTTP/1.1 200 OK
  Content-Type: application/json;charset=UTF-8
  Content-Length: 187

  {
    "aliasColumns" : [ {
      "aliasKey" : "TARGET_OVERLAPPING_PRODUCT",
      "dateSourceType" : "TARGET"
    }, {
      "aliasKey" : "BOOKED_VALUE",
      "dateSourceType" : "ORDER_LINE"
    } ]
  }
  ```

### Get alias functions

```
GET /api/v1/rest/data/aliasFunctions
```

- **Description**

  Get request to read a collection of alias functions.

- **Parameters**
  
  | Type | Name | Description | Required | Schema |
  |---|---|---|---|---|
  | HeaderParameter | username | Your username for accessing the Yield Analytics API | true | string |
  | HeaderParameter | password | Your password for accessing the Yield Analytics API | true | string |

- **Responses**

  | HTTP Code | Description | Schema |
  |---|---|---|
  | 200 | OK | [AliasFunctions](#aliasfunctions) |

- **Consumes**

  application/json

- **Produces**

  - application/xml
  - application/json

- **Tags**

  Data Resource

- **Example cURL request**

  ```
  $ curl 'https://api.appnexus.com/imf/v1/rest/data/aliasColumns' -i -H 'Content-Type: application/json' -H 'Accept: application/json' -H 
  'username: {{username}}' -H 'password: {{password}}'
  ```

- **Example HTTP request**

  ```
  GET /api/v1/rest/data/aliasColumns HTTP/1.1
  Content-Type: application/json
  Accept: application/json
  username: {{username}}
  password: {{password}}
  Host: https://api.appnexus.com/imf/
  ```

- **Example HTTP response**

  ```
  HTTP/1.1 200 OK
  Content-Type: application/json;charset=UTF-8
  Content-Length: 187

  {
    "aliasColumns" : [ {
      "aliasKey" : "TARGET_OVERLAPPING_PRODUCT",
      "dateSourceType" : "TARGET"
    }, {
      "aliasKey" : "BOOKED_VALUE",
      "dateSourceType" : "ORDER_LINE"
    } ]
  }
  ```

### Get consumption filters

```
GET /api/v1/rest/data/consumptionFilters
```

- **Description**

  Get request to read a collection of consumption filters.

- **Parameters**
  
  | Type | Name | Description | Required | Schema |
  |---|---|---|---|---|
  | HeaderParameter | username | Your username for accessing the Yield Analytics API | true | string |
  | HeaderParameter | password | Your password for accessing the Yield Analytics API | true | string |

- **Responses**

  | HTTP Code | Description | Schema |
  |---|---|---|
  | 200 | OK | [ConsumptionFilters](#consumptionfilters) |

- **Consumes**

  application/json

- **Produces**

  - application/xml
  - application/json

- **Tags**

  Data Resource

- **Example cURL request**

  ```
  $ curl 'https://api.appnexus.com/imf/v1/rest/data/consumptionFilters' -i -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'username: {{username}}' -H 'password: {{password}}'
  'Accept: application/json' -H 'username: {{username}}' -H 'password: {{password}}'
  ```

- **Example HTTP request**

  ```
  GET /api/v1/rest/data/consumptionFilters HTTP/1.1
  Content-Type: application/json
  Accept: application/json
  username: {{username}}
  password: {{password}}
  Host: https://api.appnexus.com/imf/
  ```

- **Example HTTP response**

  ```
  HTTP/1.1 200 OK
  Content-Type: application/json;charset=UTF-8
  Content-Length: 82

  {
    "consumptionFilters" : [ "CONSUMPTION_TYPE", "INVENTORY_CLASS", "PRIORITY" ]
  }
  ```

## Definitions

### AliasColumn

A JSON object to hold the request for AliasColumn.

| Name | Required | Schema |
|---|---|---|
| aliasKey | false | string |
| dateSourceType | false | string |

### AliasColumns

A JSON object to hold the request for AliasColumns.

| Name | Required | Schema |
|---|---|---|
| aliasColumns | false | [AliasColumn](#aliascolumn) array |

### AliasFunction

A JSON object to hold the request for AliasFunction.

| Name | Required | Schema |
|---|---|---|
| inputs | false | string array |
| name | false | string |

### AliasFunctions

A JSON object to hold the request for AliasFunctions.

| Name | Required | Schema |
|---|---|---|
| aliasFunctions | false | [AliasFunction](#aliasfunction) array |

### ConsumptionFilters

A JSON object to hold the request for ConsumptionFilters.

| Name | Required | Schema |
|---|---|---|
| consumptionFilters | false | string array |

## Related topic

- [Yield Analytics API](yield-analytics-api.md)
