---
author: rgaritta
title: Digital Platform API - Delivery Destination Service
description: Configure the Delivery Destination service for recurring Amazon S3 report delivery. Set up AWS access, test connections, and manage saved-report schedules.
ms.date: 12/05/2026
ms.service: publisher-monetization
ms.subservice: digital-platform-api
ms.topic: reference
ms.author: v-garittar
---

# Digital Platform API - Delivery Destination service

> [!NOTE]
> This release covers recurring scheduled Amazon S3 report delivery only. Scheduled S3 delivery must be enabled for your account; request access through Support or your Microsoft Advertising account representative.

The Delivery Destination service lets you configure an Amazon S3 location for recurring scheduled report output. Create a destination once, then reference its ID when you configure a saved report with a daily, weekly, or monthly schedule.

The bucket owner's AWS administrator authorizes delivery through an AWS Identity and Access Management (IAM) role and OpenID Connect (OIDC) identity provider. The service exchanges its Microsoft Entra identity for temporary AWS credentials. You do not supply AWS access keys.

Keep these facts in mind about delivery destinations:

- Amazon S3 is currently supported. Azure Blob Storage and OneDrive are not currently available as delivery destinations.
- A destination belongs to the user who creates it. Other users in the same member do not automatically have access.
- Each saved report can reference one cloud destination. Multiple saved reports can reuse a destination.
- Creating a destination does not run a report, create a schedule, or test AWS access.
- Report access permissions still apply. A destination does not grant access to additional report data.
- Updating a destination changes the configuration used by subsequent deliveries that reference it.

> [!IMPORTANT]
> A successful connection test confirms role assumption and access to list object names under the configured S3 prefix. It does **not** read report contents or confirm permission to upload a report. Verify the first scheduled delivery in S3 before relying on recurring delivery.

## Before you begin

You need an API user with permission to run the required report, an existing S3 bucket, and an AWS administrator who can configure IAM and bucket permissions.

Authenticate using the standard Digital Platform API process described in [API authentication](04---api-authentication.md). Use your authorized reporting API user. API authentication is separate from the service's AWS workload identity.

Request account enablement through Support or your Microsoft Advertising account representative. Obtain the following onboarding information from your account team:

| Information | Purpose |
| --- | --- |
| Account enablement confirmation | Confirms that scheduled S3 delivery has been enabled for your account before you configure a destination. |
| API base URL | Identifies the environment in which delivery is enabled. |
| Microsoft Entra issuer URL | Identifies the OIDC provider to trust in AWS. |
| Token audience | The original `aud` claim of the service's Entra token. Use this value for the AWS trust-policy `:oaud` condition. |
| Managed identity client ID | The expected authorized-party (`azp`) claim. AWS uses this as the effective audience for this token shape: the OIDC provider's audience/client-ID list must accept it, and the trust-policy `:aud` condition must match it. |
| Managed identity subject | The exact expected subject (`sub`) claim. |

The bucket owner's AWS administrator supplies the bucket name, AWS Region, allowed object prefix, and delivery role Amazon Resource Name (ARN). If the bucket requires a customer-managed AWS Key Management Service (KMS) key, obtain its ARN and arrange the required key permissions.

> [!NOTE]
> Use the identity values supplied for your environment. Do not substitute your own API user's identity or reuse identity values from a different environment. These identifiers are not secrets; AWS access keys, secret keys, and session tokens are not accepted by this service.

## Set up delivery for an advertiser or your own organization

The user configuring the reporting API does not have to own the destination bucket. For example, you might manage a direct insertion order (IO) for an advertiser and arrange for its performance reports to arrive in the advertiser's S3 bucket. Alternatively, your organization might use the service to transfer its own report data into its own S3 bucket.

| Scenario | Reporting API responsibilities | AWS responsibilities |
| --- | --- | --- |
| Deliver performance reports to an advertiser client | Your reporting team configures the destination and the advertiser-scoped saved report for scheduled delivery using its authorized API user. | The advertiser's AWS administrator prepares the bucket and delivery role, authorizes the supplied Microsoft identity, and confirms receipt. The advertiser does not need to call the reporting API when your team manages those calls. |
| Transfer reports to your organization's own S3 bucket | Your reporting team configures the destination and saved report for scheduled delivery. | Your organization's AWS administrator completes the same bucket and IAM setup. |

In both cases, the destination remains owned by the API user who creates it. Providing a bucket does not make the advertiser the API destination owner or grant it access to your reporting account. You do not need the advertiser's AWS login or access keys.

### Information to request from the bucket owner

Share this checklist with the advertiser or your internal AWS team before configuring the destination:

| Information to request | What to confirm |
| --- | --- |
| S3 bucket name and AWS Region | The existing bucket that should receive reports and its actual Region. A bucket name alone is not enough. |
| Allowed object prefix | The agreed location within the bucket, such as `advertiser-reports/`. Use that prefix in `path_template` and scope the AWS permissions to it. |
| Delivery role ARN | The ARN of the IAM role their AWS administrator creates for this integration. The administrator returns this ARN after completing the initial AWS setup below. |
| Encryption requirements | Whether to use the bucket defaults, request S3-managed encryption, or use a customer-managed KMS key. Obtain the key ARN and arrange key permissions if applicable. |
| Object ownership and ACL requirements | Whether the bucket uses Bucket owner enforced ownership or requires the `bucket-owner-full-control` access control list (ACL). |
| AWS setup and delivery contacts | Who can configure IAM, bucket and key policies, verify the first file, and coordinate later access changes or offboarding. |

Agree separately on the report contents and delivery expectations: advertiser and campaign scope, dimensions and metrics, date range and time zone, file format, naming convention, schedule, and intended end date. These are reporting requirements, not S3 connection settings.

> [!IMPORTANT]
> An S3 bucket or prefix does not filter report data. When sending reports to an advertiser, use the report's supported scope and filters to include only the data intended for that advertiser. Review the scope and filters before enabling the schedule, then verify the first delivered output. As an operational safeguard, use a separate destination for each advertiser handoff and avoid reusing it for unrelated clients.

### Steps for the bucket owner's AWS administrator

Send the administrator the environment-specific Microsoft identity values from [Before you begin](#before-you-begin), the agreed bucket and prefix, and the [Configure AWS access](#configure-aws-access) section of this article. Then coordinate this handoff:

1. **AWS administrator:** Create or reuse the OIDC provider, create the delivery role, and configure the prefix-scoped S3 permissions and any required KMS or ACL permissions. Initially use `pending-destination-id` for the role-session condition. Return the role ARN, bucket, Region, prefix, and agreed encryption and ownership settings to the reporting team.
1. **Reporting team:** Create the delivery destination using those details. Send the returned destination ID to the AWS administrator; do not substitute a report ID or advertiser ID.
1. **AWS administrator:** Replace `pending-destination-id` in the trust policy with that exact destination ID. Do not remove the role-session condition or use a wildcard.
1. **Reporting team and bucket owner:** Run the connection test, then configure the agreed recurring schedule and verify its first delivery with the agreed advertiser scope. Have the bucket owner confirm the expected object arrived and that the contents, format, and location are correct. The connection test alone does not verify upload permission.
1. **Reporting team:** Complete onboarding only after delivery is confirmed. Agree who will monitor subsequent runs and coordinate access revocation when the IO, reporting arrangement, or data transfer ends.

For delivery into your own bucket, the same sequence applies; the handoff is between your reporting and AWS teams rather than between two organizations. Exchange configuration identifiers only, not API authentication material or AWS credentials.

## REST API

`BASE_URL` represents the API base URL supplied during onboarding, including any required service prefix. Confirm the externally exposed base URL with your account team rather than assuming the existing public gateway exposes these routes.

| HTTP Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `BASE_URL/delivery-destination` | Create a delivery destination. |
| `GET` | `BASE_URL/delivery-destination` | List your active delivery destinations. |
| `GET` | `BASE_URL/delivery-destination?id=DESTINATION_ID` | Retrieve a delivery destination. |
| `PUT` | `BASE_URL/delivery-destination?id=DESTINATION_ID` | Replace a destination's mutable configuration. |
| `DELETE` | `BASE_URL/delivery-destination?id=DESTINATION_ID` | Soft-delete a destination, clear its AWS federation settings, and remove its saved-report associations. See [Retention and purge](#retention-and-purge). |
| `POST` | `BASE_URL/delivery-destination/test?id=DESTINATION_ID` | Test role assumption and S3 prefix access. No request body is required. |

`PATCH` is not supported for delivery destinations. The destination ID is a string, not a numeric saved-report ID.

### Query parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | string | Destination ID. Required for `PUT`, `DELETE`, and the connection test. With `GET`, selects a single destination instead of a list. |
| `num_elements` | integer | Maximum list page size. Default: `200`. Allowed range: `0` to `200`. |
| `start_element` | integer | Zero-based list offset. Default: `0`. Must be non-negative. |

Lists exclude deleted destinations and are ordered by last modification, newest first. To paginate, use a positive `num_elements` value and advance `start_element` by that page size until a page contains fewer items than requested. List responses do not include a total count or continuation token. Avoid updating destinations during pagination because updates can change their position in the list.

## JSON fields

Wrap `POST` and `PUT` request fields in a `"delivery-destination"` object. Field names use `snake_case`; the hyphen in the wrapper name is intentional.

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Read-only destination ID assigned by the service. Save the returned value for subsequent requests and the AWS trust policy. |
| `name` | string | Display name. Must be non-blank and no more than 120 characters. **Required on:** `POST`, `PUT`. |
| `provider` | enum | Use `"s3"`. **Required on:** `POST`, `PUT`. |
| `authentication_type` | enum | Use `"aws_web_identity"`. **Required on:** `POST`, `PUT`. |
| `location` | object | S3 bucket and Region. See [Location](#location). **Required on:** `POST`, `PUT`. |
| `aws_federation` | object | Customer-owned AWS IAM role configuration. See [AWS federation](#aws-federation). **Required on:** `POST`, `PUT`. |
| `path_template` | string | Non-blank S3 object key template, including the file name and extension. Do not include `s3://` or the bucket name. See [Path templates](#path-templates). **Required on:** `POST`, `PUT`. |
| `options` | object | Optional encryption, object ACL, and content type settings. See [Options](#options). |
| `user_id` | integer | Read-only owner user ID. |
| `member_id` | integer | Read-only member ID associated with the destination. |
| `created_on` | string | Read-only UTC creation time, formatted as `YYYY-MM-DD HH:MM:SS`. |
| `last_modified` | string | Read-only UTC modification time, formatted as `YYYY-MM-DD HH:MM:SS`. |
| `deleted` | boolean | Read-only soft-deletion state. Deleted destinations are excluded from normal retrieval and listing; this does not mean the retained configuration has been permanently purged. |

The table describes ordinary client access. Do not include owner, timestamp, ID, or deletion fields when creating or updating a destination.

### Location

| Field | Type | Description |
| --- | --- | --- |
| `bucket` | string | S3 bucket name, not a URL or ARN. Use a valid 3-63 character DNS-style name containing lowercase letters, numbers, periods, or hyphens. IP-address-style names are not accepted. **Required on:** `POST`, `PUT`. |
| `region` | string | AWS Region containing the bucket, for example `"us-east-1"`. If omitted, the service uses `"us-east-1"`. Specify the bucket's actual Region explicitly. |

### AWS federation

| Field | Type | Description |
| --- | --- | --- |
| `role_arn` | string | ARN of the IAM role created in your AWS account, for example `arn:aws:iam::123456789012:role/ReportingDelivery`. The role must trust the supplied Microsoft identity and authorize the configured destination. **Required on:** `POST`, `PUT`. |

Do not send a `credentials` object, an `external_id`, or AWS access keys. The supported authentication flow is `AssumeRoleWithWebIdentity`, not access-key authentication.

### Options

| Field | Type | Description |
| --- | --- | --- |
| `encryption` | string | `"AES256"` requests S3-managed server-side encryption. `"aws:kms"` requests KMS encryption. If omitted, no encryption override is sent; the bucket's encryption configuration applies. Match the bucket policy's requirements. |
| `kms_key_id` | string | Customer-managed KMS key ARN to use with `"encryption": "aws:kms"`. The delivery role must be authorized to use the key. |
| `grant_bucket_owner_full_control` | boolean | Default: `false`. When `true`, sends the `bucket-owner-full-control` object ACL. Prefer Bucket owner enforced ownership with this option omitted or `false`. |
| `content_type` | string | Optional object content type override. If omitted, the content type is inferred from the report format. This setting does not convert the report to a different format. |

### Path templates

The service substitutes the following tokens when it delivers a report:

| Token | Replacement |
| --- | --- |
| `{year}` | Four-digit UTC delivery year. |
| `{month}` | Two-digit UTC delivery month. |
| `{day}` | Two-digit UTC delivery day. |
| `{hour}` | Two-digit UTC delivery hour. |
| `{timestamp}` | UTC delivery timestamp in `yyyyMMddHHmmss` format. |
| `{reportName}` | Report name, with characters other than word characters, hyphens, and periods replaced by underscores. If the name is blank, the report execution ID is used. |
| `{reportId}` | ID of this report execution, not the saved-report or destination ID. |
| `{format}` | Report output format, such as `csv`. |

Date tokens describe delivery time, not the report's requested data interval. Token matching is case-insensitive. Unrecognized tokens remain unchanged, and leading `/` characters are removed.

For example:

```text
reports/{year}/{month}/{reportName}-{reportId}.{format}
```

A CSV execution named `Daily Network Analytics` delivered in October 2026 could produce:

```text
reports/2026/10/Daily_Network_Analytics-11111111-2222-4333-8444-555555555555.csv
```

> [!IMPORTANT]
> Include `{reportId}` to distinguish report executions. A static object key, or one based only on the date or report name, can be reused by a later run. Configure S3 Versioning if you need to retain earlier versions of the same key.

Keep a literal prefix before the first token, such as `reports/`, and scope the AWS policy to that prefix. The connection test lists this literal prefix; for the template above it lists `reports/`.

## Configure AWS access

Complete these steps with the bucket owner's AWS administrator before enabling scheduled delivery. If you are configuring delivery for an advertiser, these AWS changes are made by the advertiser's administrator, not by sharing the advertiser's AWS credentials with your reporting team.

### Create the OIDC provider and IAM role

In AWS IAM, create or reuse an OIDC identity provider for the Microsoft Entra issuer supplied during onboarding. Add the supplied managed identity client ID (the token's `azp` claim) to the provider's audience/client-ID list. Accepting only the original token audience (`aud`) is not sufficient when `azp` is present. If the provider already accepts the original token audience, that entry does not replace the required managed identity client ID entry.

AWS distinguishes the token's original audience from its effective audience:

| AWS configuration | Value for the supplied token shape |
| --- | --- |
| OIDC provider audience/client-ID list | Must accept the managed identity client ID from JWT `azp`. |
| Trust-policy `<issuer-host-and-path>:aud` | Managed identity client ID from JWT `azp`. |
| Trust-policy `<issuer-host-and-path>:oaud` | Original token audience from JWT `aud`. |

This is AWS's default OIDC claim mapping, not a change to the token. If `azp` is absent, AWS maps the `:aud` condition to the token's `aud` claim instead. Use the environment-specific identity values supplied during onboarding; do not assume that the two audience values are identical. See AWS's [OIDC provider setup guidance](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) and [OIDC condition-key mapping](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html#condition-keys-wif).

Create a dedicated delivery role. Use the following trust-policy structure, replacing all placeholders with the exact values provided for your environment. `<issuer-host-and-path>` is the issuer URL without `https://`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<aws-account-id>:oidc-provider/<issuer-host-and-path>"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "<issuer-host-and-path>:aud": "<managed-identity-client-id>",
          "<issuer-host-and-path>:oaud": "<token-audience>",
          "<issuer-host-and-path>:sub": "<managed-identity-subject>",
          "sts:RoleSessionName": "pending-destination-id"
        }
      }
    }
  ]
}
```

Preserve all conditions, including `:sub` and `sts:RoleSessionName`. Do not replace the `:aud` value with the original JWT `aud`, or omit `:oaud` when adapting an older trust policy.

The initial `pending-destination-id` value deliberately does not authorize delivery. After you create the destination, replace it with the exact returned destination ID. The service uses that immutable ID as the AWS role session name for both connection tests and report delivery.

> [!IMPORTANT]
> Do not remove the `sts:RoleSessionName` condition or replace the destination ID with a wildcard. It binds this role to your specific delivery destination.

### Grant access to the bucket prefix

For templates beginning with `reports/`, attach a role policy with the following structure. Replace `<bucket-name>` with your bucket name.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::<bucket-name>",
      "Condition": {
        "StringLike": {
          "s3:prefix": "reports/*"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<bucket-name>/reports/*"
    }
  ]
}
```

The intended S3 permission set is **report uploads plus prefix-limited object-name listing**, not strictly write-only access:

| Permission | Intended use and boundary |
| --- | --- |
| `s3:ListBucket` | The connection test calls `ListObjectsV2` under the template's literal prefix. This permits listing object names and listing metadata within the allowed prefix, not reading object contents. Keep the bucket-level permission restricted by the `s3:prefix` condition. |
| `s3:PutObject` | Upload report output to object keys within the allowed prefix. Scope this permission to the object ARN, not to unrelated prefixes or buckets. |

The test requests at most one result; that request limit is not a policy restriction on how many object names the role can list within the allowed prefix. This integration does not require `s3:GetObject` to read report contents or `s3:DeleteObject` to delete them. Do not grant those permissions or access to unrelated prefixes. If your bucket has a restrictive bucket policy, ensure it also permits this role's intended access.

Prefer **Bucket owner enforced** Object Ownership, which disables ACLs. If your setup requires `grant_bucket_owner_full_control`, add `s3:PutObjectAcl` for the same object prefix, restricted by `s3:x-amz-acl` equal to `bucket-owner-full-control`.

For a customer-managed KMS key, authorize the role in both the IAM permissions and the KMS key policy. AWS documents `kms:GenerateDataKey` and `kms:Decrypt` permissions for SSE-KMS `PutObject` requests. Restrict key permissions to the selected key and have your AWS administrator validate them with an actual report upload. No customer-managed KMS grant is needed for S3-managed encryption.

## Examples

The examples use a shell with cURL. Set `BASE_URL` to the complete API base URL supplied during onboarding. First follow [API authentication](04---api-authentication.md) and save the authorization token in a local `cookies` file as described there. The examples reuse that cookie file; they do not require a separate authentication flow for S3 delivery. Keep the cookie file private.

All IDs, bucket names, account numbers, and response timestamps below are illustrative. Response examples omit diagnostic fields.

### Add a delivery destination

Create a local file named `destination.json`:

```json
{
  "delivery-destination": {
    "name": "Reporting exports",
    "provider": "s3",
    "authentication_type": "aws_web_identity",
    "location": {
      "bucket": "example-report-exports",
      "region": "us-east-1"
    },
    "aws_federation": {
      "role_arn": "arn:aws:iam::123456789012:role/ReportingDelivery"
    },
    "path_template": "reports/{year}/{month}/{reportName}-{reportId}.{format}",
    "options": {
      "encryption": "AES256",
      "grant_bucket_owner_full_control": false
    }
  }
}
```

Submit the request:

```bash
curl --request POST \
  --url "$BASE_URL/delivery-destination" \
  --cookie cookies --cookie-jar cookies \
  --header "Content-Type: application/json" \
  --data-binary @destination.json
```

Example response:

```json
{
  "response": {
    "status": "OK",
    "delivery-destination": {
      "id": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee",
      "name": "Reporting exports",
      "user_id": 12345,
      "member_id": 6789,
      "provider": "s3",
      "authentication_type": "aws_web_identity",
      "location": {
        "bucket": "example-report-exports",
        "region": "us-east-1"
      },
      "aws_federation": {
        "role_arn": "arn:aws:iam::123456789012:role/ReportingDelivery"
      },
      "path_template": "reports/{year}/{month}/{reportName}-{reportId}.{format}",
      "options": {
        "encryption": "AES256",
        "grant_bucket_owner_full_control": false
      },
      "deleted": false,
      "created_on": "2026-10-16 14:00:00",
      "last_modified": "2026-10-16 14:00:00"
    }
  }
}
```

Save `response["delivery-destination"].id`. Ask your AWS administrator to replace `pending-destination-id` in the trust policy with this exact ID.

### Test the destination

After updating the trust policy:

```bash
curl --request POST \
  --url "$BASE_URL/delivery-destination/test?id=aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee" \
  --cookie cookies --cookie-jar cookies
```

Example response:

```json
{
  "response": {
    "status": "OK",
    "service": "delivery-destination",
    "method": "POST"
  }
}
```

The test assumes the configured role and uses `s3:ListBucket` to request a listing of at most one object under the template's literal prefix. This is object-name listing, not a read of report contents. It does not upload a test file, verify `s3:PutObject`, or exercise encryption and ACL settings for an upload.

### Create a scheduled report with S3 delivery

This release covers recurring scheduled delivery using `daily`, `weekly`, or `monthly` schedules.

Create `scheduled-report.json`:

```json
{
  "saved-report": {
    "name": "Daily Network Analytics",
    "report": {
      "report_type": "network_analytics",
      "report_interval": "yesterday",
      "columns": ["day", "imps", "clicks"],
      "format": "csv"
    },
    "format": "csv",
    "scheduling": "daily",
    "expires_on": "2027-09-30 00:00:00",
    "destination_id": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee",
    "emails": ["reporting@example.com"]
  }
}
```

```bash
curl --request POST \
  --url "$BASE_URL/saved-report?member_id=MEMBER_ID" \
  --cookie cookies --cookie-jar cookies \
  --header "Content-Type: application/json" \
  --data-binary @scheduled-report.json
```

Place `destination_id` on the `"saved-report"` object, not inside its nested `"report"`. The saved report's top-level destination is used for scheduled runs; a destination nested in the report definition is not used by the scheduler.

Replace `MEMBER_ID` with your reporting member ID. Use any additional advertiser, publisher, or other scope required by your report and user permissions.

`daily`, `weekly`, and `monthly` configure recurring runs. Specify a future `expires_on` no more than 12 months from creation, replacing the example date as needed. A scheduled report defaults to an expiry 12 months from creation when `expires_on` is omitted. The `emails` list is optional and can be used alongside S3 delivery.

The saved-report response includes the saved configuration and its `destination_id`. The `"saved-report"` wrapper is different from the `"delivery-destination"` wrapper.

Have the bucket owner verify the first scheduled output in S3, including the resolved key, report scope, contents, and format. The connection test and successful report generation are not upload receipts.

### Retrieve or list destinations

```bash
curl --url "$BASE_URL/delivery-destination?id=aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee" \
  --cookie cookies --cookie-jar cookies

curl --url "$BASE_URL/delivery-destination?num_elements=50&start_element=0" \
  --cookie cookies --cookie-jar cookies
```

A single-object response uses `response["delivery-destination"]`. A list uses the array `response["delivery-destinations"]`.

### Update a destination

Modify `destination.json` and send the complete mutable configuration:

```bash
curl --request PUT \
  --url "$BASE_URL/delivery-destination?id=aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee" \
  --cookie cookies --cookie-jar cookies \
  --header "Content-Type: application/json" \
  --data-binary @destination.json
```

`PUT` is a replacement, not a partial update. Resend all required fields and any options you want to retain. Omitting `options` clears the previous options. The destination ID and owner do not change.

If you change the role, bucket, prefix, encryption, or ACL requirements, update the corresponding AWS permissions. Repeat the connection test and verify the next scheduled delivery.

### Delete a destination and revoke access

```bash
curl --request DELETE \
  --url "$BASE_URL/delivery-destination?id=aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee" \
  --cookie cookies --cookie-jar cookies
```

Deletion is a **soft delete**, not permanent removal of the destination record. It sets `deleted` to `true`, clears `aws_federation` to `null`, updates `last_modified`, and removes that destination from the owner's saved reports. The response contains the soft-deleted destination.

#### Configuration remaining after deletion

| Data | Result of the DELETE operation |
| --- | --- |
| Current AWS federation configuration | Cleared, including the delivery role ARN in `aws_federation`. |
| Destination identifiers and ownership | `id`, `name`, `user_id`, and `member_id` remain in the stored destination record. |
| Destination settings | `provider`, `authentication_type`, `location` (bucket and Region), `path_template`, and `options` remain. Options can include encryption settings, a KMS key identifier, ACL settings, and content type. |
| Lifecycle metadata | `created_on`, the updated `last_modified`, and `deleted: true` remain. Normal retrieval and listing exclude the record; that exclusion is not a purge. |
| Saved reports | Their destination association is cleared. The saved reports and schedules themselves are not deleted. |

#### Retention and purge

Soft-deleted destination records and the remaining configuration listed above are retained **indefinitely**. There is currently **no purge process** or scheduled permanent removal. API deletion is not permanent erasure.

Destination deletion also does not purge report history, audit and diagnostic records, or backups. Their retention is separate from the destination-configuration retention described here.

#### Stop schedules and revoke AWS access

> [!IMPORTANT]
> Deleting a destination does not delete or disable its saved reports. Their schedules can continue without S3 delivery. Disable or delete those schedules separately if you want report generation to stop.

For complete offboarding, have your AWS administrator remove the role's trust and related bucket or KMS grants. Do not delete a shared OIDC provider while another integration uses it. Revoke active role sessions if access must stop before already-issued temporary credentials expire. The configured default session lifetime is 15 minutes; confirm your environment's setting with your account team.

An upload already in progress may complete. API deletion alone is not an immediate AWS credential-revocation mechanism.

Reports already delivered to S3 are not removed by destination deletion or AWS access revocation. The bucket owner manages their retention and deletion separately.

## Delivery status and troubleshooting

### Check delivery status

Check `last_delivery_state` on the saved report for the latest recorded run outcome: `unknown`, `delivered`, `failed`, or `skipped_no_flags`. This is a coarse status, not a detailed S3 receipt; `failed` can also mean report generation failed. Cloud upload outcomes are not included as per-upload status fields in the report retrieval response. Verify the expected object in S3.

`ready` describes report generation, not successful S3 delivery. An upload failure does not, by itself, make report generation fail. Do not use report readiness as the only delivery check.

Detailed failure diagnosis currently requires Support to inspect service logs. The service does not currently provide S3-specific failure notifications or a delivery-replay endpoint.

### Upload limits, retries, and timing

| Limit or behavior | Current behavior |
| --- | --- |
| Single-upload size | Maximum **5 GB** per report upload. A larger report file cannot be delivered through this single-upload flow. |
| Transient upload errors | Up to **3 total attempts**, including the initial attempt, with a **5-minute timeout per attempt**. |
| Permission or configuration errors | Not automatically retried. Correct the underlying permissions or configuration. |
| Delivery timing | Data-readiness and report-generation delays can postpone upload. The scheduled run time is not a guaranteed S3 arrival time; the per-attempt timeout applies only to uploads. |

Retries do not establish an exactly-once delivery guarantee.

### Recover a failed delivery

Failed uploads are **not automatically backfilled**, including after a permission or configuration issue is corrected. Correct the cause and verify the next scheduled delivery, but do not assume it will recover the missed data.

To recover the **original report date range**, contact Support for assistance, or download the report through your usual workflow and manually upload it to S3.

### API errors

Error responses include `response.error_id` and `response.error`. For example, a request without a required name can return HTTP `400`:

```json
{
  "response": {
    "status": "error",
    "error_id": "SYNTAX",
    "error": "name is required"
  }
}
```

| HTTP status | Situation | Action |
| --- | --- | --- |
| `400` | Missing or invalid fields, unsupported provider or authentication type, or an unavailable or inaccessible destination. | Read `response.error`, correct the request, and use the destination owner's reporting identity. A destination lookup failure is not necessarily returned as `404`. |
| `400` | Connection test failed. | Check the role trust policy, exact destination ID, Region, bucket, and prefix-list permission. The API can return `400` even when its message reports an AWS `403`. |
| `401` | API authentication failed. | Follow the authentication instructions for your environment. This is separate from the delivery role's AWS permissions. |
| `500` | A destination creation operation failed on the service. | Retain the error details and contact Support if it persists. Before resubmitting a timed-out creation request, check whether the destination was created to avoid duplicates. |

### AWS delivery problems

| Symptom | What to check |
| --- | --- |
| Role assumption fails. | Check that the OIDC provider's audience/client-ID list accepts JWT `azp`, the trust-policy `:aud` matches JWT `azp`, and `:oaud` matches the original JWT `aud`. Also check the supplied issuer, managed identity subject, role ARN, and exact destination ID in `sts:RoleSessionName`. Ask your account team to confirm federation is enabled for the environment. |
| S3 validation fails. | Bucket spelling, actual Region, `s3:ListBucket`, bucket-policy restrictions, and the `s3:prefix` condition matching the literal prefix before the first template token. |
| Connection test succeeds, but no report object arrives. | `s3:PutObject` for the resolved key, bucket-policy denies, encryption requirements, KMS key permissions, and object ACL requirements. Check that the saved report uses the correct destination ID. |
| A later run replaces an earlier file. | Key reuse in `path_template`. Include `{reportId}` and review your S3 Versioning settings. |
| A scheduled run does not use the destination. | `destination_id` is on the saved-report object; the destination remains active and accessible to the report owner; the schedule is active and has not expired. |

When contacting Support, provide the destination ID, report execution ID, saved-report ID if applicable, member ID, original report date range, approximate UTC time, and the non-secret error message. Do not send API authentication material or AWS credentials.

## Related content

- [Saved Report service](saved-report-service.md)
- [Report service](report-service.md)
- [API authentication](04---api-authentication.md)
