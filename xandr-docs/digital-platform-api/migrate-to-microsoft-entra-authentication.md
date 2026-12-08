---
author: rgaritta
title: Xandr API Authentication Migration to Microsoft Entra
description: Migrate Xandr API authentication to Microsoft Entra. Set up an application identity, connect a service account, and test your Monetize or Curate client.
#customer intent: As a developer using the Monetize or Curate API, I want to migrate authentication to Microsoft Entra so that my integration no longer relies on a Xandr password.
ms.date: 12/02/2026
ms.topic: how-to
ms.service: publisher-monetization
ms.subservice: digital-platform-api
ms.author: v-garittar
---

# Migrate your Xandr API client to access-token authentication

This article is for owners of server-side applications that use a Xandr username and password to sign in to the API for Microsoft Monetize or Microsoft Curate. Set up a Microsoft Entra application identity, connect it to a Xandr service account, and update your client. This procedure doesn't change interactive user sign-in.

> [!IMPORTANT]
> This proposed customer guide requires review before external sharing. Confirm availability and production readiness for your integration with your existing Xandr onboarding contact before you begin. Agree on test and production cutover dates with that contact.

Complete Microsoft Entra setup, create a separate test service account using [option B](#option-b-create-a-new-service-account), and then implement and test [steps 4](#4-update-your-applications-authentication-code) and [5](#5-test-cut-over-and-confirm-completion). Only after that rehearsal should you perform the agreed live-account option, A or B. Don't bind a live account while working through this article for the first time.

The two tokens serve different purposes:

| Item | Where it comes from | Where you send it |
|---|---|---|
| Microsoft access token | Your application requests it from Microsoft Entra. | The `Authentication-Token` header on `POST /auth`. |
| Xandr session token | Xandr returns it in `response.token` after successful authentication through `/auth`. | The `Authorization` header on subsequent Xandr API calls. |
| Microsoft Entra client secret, if approved | Your identity administrator creates it for the Microsoft Entra application. | The Microsoft SDK uses it to obtain a Microsoft token. Never send it to Xandr. It isn't a Xandr password. |

## 1. Collect the settings and identify the owners

Collect the following settings separately for each agreed test and production environment. Ask your existing Xandr onboarding contact to confirm missing settings. Don't guess them.

| Setting or decision | Who supplies or confirms it |
|---|---|
| Integration names, all consumers sharing the sign-in credentials, engineering and identity owners, and testing and cutover dates | Your project manager. Identify any human use before converting an account. |
| Microsoft Entra tenant, credential method, and any required permissions or consent | Your identity administrator with Xandr onboarding. Certificate authentication isn't approved in this program. |
| HTTPS API origin | `https://api.appnexus.com`. Confirm availability for the target environment with Xandr onboarding. |
| Token audience and exact SDK scope string | Xandr onboarding. The audience is the target API, not automatically your application's client ID or Microsoft Graph. |
| Existing Xandr username and numeric user ID, or a new username and approved member, role, and team IDs | Your Xandr account administrator. Don't copy the illustrative IDs in this article. |
| Separate administrator's Xandr session and permission to create, bind, and list service accounts | Your Xandr account administrator. Use a session that won't be affected by converting the target account. |
| Suitable test account, rollout order, acceptance owner, and recovery plan | Your project manager and Xandr onboarding. Test approval isn't production approval. |

If you already use a managed identity, keep an approved existing identity rather than registering a duplicate application. Obtain its tenant ID, principal/object ID, and client ID from its Azure resource configuration. Confirm the hosting-specific SDK credential with your identity owner, and continue at [step 3](#3-connect-the-identity-to-a-xandr-service-account-using-the-api).

If you already send a Microsoft token and a password, have Xandr confirm your account's migration path first. Removing the password alone doesn't establish that the account uses this service-account flow.

## 2. Register your application in Microsoft Entra

Your identity administrator performs these steps for an application in your own tenant. Use an existing approved registration if appropriate.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com). Switch to the agreed tenant. You need permission to register applications. Ask your tenant administrator if **New registration** is unavailable.
1. Go to **Entra ID** > **App registrations** > **New registration**. Enter a meaningful application name. For this single-tenant example, select the option limited to your organization, subject to your agreed tenant requirements. Don't change an existing multitenant application's configuration to match this example. This server-to-server client-credentials flow doesn't use a redirect URI. Select **Register**.
1. On the application's **Overview** page, record the **Directory (tenant) ID** and **Application (client) ID**.
1. Go to **Entra ID** > **Enterprise applications**. Locate the application by its **Application ID**, not just its display name. Open it and record its **Object ID**. This value is the service-principal object ID in that tenant. Don't use the **Object ID** from **App registrations**, which identifies a different object. If the enterprise application is missing or inaccessible, ask your identity administrator to resolve the issue before proceeding.
1. Complete only the API permissions and consent explicitly required by your agreed onboarding settings. Don't add Microsoft Graph permissions or Azure resource roles just to obtain a Xandr token.
1. Only if client-secret credentials are approved for this environment, return to **App registrations** > your application > **Certificates & secrets** > **Client secrets** > **New client secret**. Enter a description, choose an expiration permitted by your policy, and select **Add**. Store the secret **Value** immediately in your application's secret manager; it isn't displayed again. Use the **Value**, not the secret's ID. Assign an owner and a rotation reminder. A client-secret example isn't production approval. Microsoft recommends stronger credentials for production. If secrets aren't approved, arrange an approved managed identity or workload identity instead, not a certificate.
1. Give the account administrator the tenant ID, service-principal object ID, and intended Xandr username through the agreed onboarding channel. Never send a client secret, password, or token as onboarding evidence.

Keep the three IDs distinct:

- **Tenant ID**: Used in Microsoft Entra token acquisition and Xandr account binding.
- **Application/client ID**: Used by the Microsoft SDK to select your application.
- **Service-principal object ID**: Used in Xandr's `objectId` binding field. It's tenant-specific and isn't the client ID.

## 3. Connect the identity to a Xandr service account using the API

An authorized Xandr account administrator performs these steps. Choose option A or B for each target account. Rehearse on a test account before converting a live or shared account. Use an API client with the base URL `https://api.appnexus.com`. For the management requests in this section, send these headers:

```http
Authorization: <ADMINISTRATOR_XANDR_SESSION>
Accept: application/json
Content-Type: application/json
```

The `Authorization` header contains an administrator's Xandr session, without a `Bearer` prefix, not the application's Microsoft access token. If you lack management permissions, have an authorized administrator perform these steps.

### Option A: Convert an existing API user

Use this option when you must keep the existing username, user ID, and access.

1. Identify the exact username and numeric Xandr user ID in your authorized user-management view or API. For a member administrator, `GET /user` lists that member's users. Match the intended username and record its `id`. An ordinary user won't yet appear in `/service-accounts`.
1. Prepare the client change in [step 4](#4-update-your-applications-authentication-code) and verify it on the separate test account first. Confirm every consumer is ready and that the account isn't needed for human sign-in.
1. In the agreed cutover window, send the following request:

   ```http
   POST /service-accounts/<XANDR_USER_ID>/bind HTTP/1.1
   Host: api.appnexus.com
   Authorization: <ADMINISTRATOR_XANDR_SESSION>
   Content-Type: application/json

   {
     "servicePrincipal": {
       "tenantId": "<ENTRA_TENANT_ID>",
       "objectId": "<SERVICE_PRINCIPAL_OBJECT_ID>"
     }
   }
   ```

   > [!WARNING]
   > This request converts the account; it isn't a preparation step. The first binding removes human sign-in links. With service-account protection enabled, password sign-in is rejected. Don't rely on an overlap period for password and token authentication.

1. Verify HTTP 200, `response.status: "OK"`, and `response.service_account.userId` matching the target user. Username, profile, roles, teams, and activation state are preserved. Binding doesn't activate an inactive account. Continue to [read back and verify the account](#read-back-and-verify-either-option).

Don't use collection `POST /service-accounts` to convert an existing username. For multiple new principals, each binding adds one principal; the first binding already converts the account. Agree on the sequence before proceeding if several clients depend on the account.

### Option B: Create a new service account

Use this option when you want a separate application-owned account and can change the username in your client. Creating it doesn't convert or retire the old account.

1. Choose an unused username and confirm its required access. The following is a member-account example. Replace the contact details, tenant and object IDs, `entityId`, role IDs, and team IDs with approved values. The values `1234`, `7`, and `8` are illustrative, not recommended grants. At least one role is required. Use `teams: []` only if no teams are required. If you need a different account type, obtain the matching request from Xandr rather than copying this example.
1. Send the following request:

   ```http
   POST /service-accounts HTTP/1.1
   Host: api.appnexus.com
   Authorization: <ADMINISTRATOR_XANDR_SESSION>
   Content-Type: application/json

   {
     "serviceAccount": {
       "email": "integration-owner@example.com",
       "firstName": "Integration",
       "lastName": "Owner",
       "username": "<NEW_XANDR_USERNAME>",
       "userType": "member",
       "entityId": 1234,
       "apiLogin": true,
       "isActive": true,
       "roles": [7],
       "teams": [8],
       "tenantId": "<ENTRA_TENANT_ID>",
       "objectId": "<SERVICE_PRINCIPAL_OBJECT_ID>"
     }
   }
   ```

1. Verify HTTP 200 (not 201), `response.status: "OK"`, and `response.service_account.userId`. Record that ID. Creation configures access and the first identity, then activates the account last for `isActive: true`. It doesn't copy permissions from the old account or return a password or session token.

### Read back and verify either option

1. With the administrator's session, send `GET /service-accounts` to `https://api.appnexus.com`. A member caller sees its own member's accounts.
1. In `response.service_accounts`, locate the intended username and `id`. Confirm that `status` is `active`, the expected member and access are set, and an `identities` entry contains the expected `tenant_id` and `object_id`. Check roles and teams through the authorized access-management view or API; this list doesn't return them. Allow for read-replica lag. A successful list or bind operation isn't proof that the application can authenticate. Perform [step 4](#4-update-your-applications-authentication-code).
1. After a timeout, server error, or existing-username conflict, stop and inspect the state before retrying. Creation can be partial. An empty service-account list doesn't prove the username is unused. Recovery with `recover_existing=true` is an administrator's deliberate action for a verified matching previous creation attempt, not an automatic retry or a way to convert an ordinary user.

This article documents the API route only. Xandr UI instructions aren't yet available; don't assume equivalent UI controls are available.

## 4. Update your application's authentication code

Your engineer performs these steps. Stop sending the Xandr password. Obtain a Microsoft access token using the agreed credential and scope, not an ID token, and then exchange it:

```http
POST /auth HTTP/1.1
Host: api.appnexus.com
Content-Type: application/json
Authentication-Token: <MICROSOFT_ACCESS_TOKEN>

{"auth":{"username":"<XANDR_SERVICE_ACCOUNT_USERNAME>"}}
```

Require HTTP 200, `response.status: "OK"`, and a nonempty `response.token`. That field is the Xandr session token. Later API calls use:

```http
GET /<approved-read-path> HTTP/1.1
Host: api.appnexus.com
Authorization: <XANDR_SESSION_TOKEN>
```

Neither header value has a `Bearer` prefix. Don't put the Microsoft token in the later `Authorization` header. Don't use `/auth/token`, which is a different account-selection flow. Authentication responses might contain other fields; don't assume `response.token` is the whole response.

### Example: Server-side Node.js with automatic renewal on session expiration

Use a supported Node.js runtime with built-in `fetch`. Add the Microsoft SDK to your application:

```console
npm install @azure/identity
```

Supply these settings through your deployment configuration or secret manager, not source code:

| Variable | Value |
|---|---|
| `AZURE_TENANT_ID` | Tenant ID from step 2. |
| `AZURE_CLIENT_ID` | Application/client ID, not the object ID. |
| `AZURE_CLIENT_SECRET` | Approved client-secret **Value**, delivered securely. |
| `XANDR_API_BASE` | `https://api.appnexus.com` |
| `XANDR_SCOPE` | Exact scope supplied by Xandr, including any required `/.default` suffix. |
| `XANDR_USERNAME` | Existing username for option A, or the new username for option B. |

Save the following as an ES module in your server-side client. It caches the Xandr session in memory, shares concurrent authentication attempts, and retries a GET request only once on the confirmed `401` / `NOAUTH_EXPIRED` response:

```javascript
import { ClientSecretCredential } from '@azure/identity';

function required(name) {
  const value = process.env[name];
  if (!value?.trim()) throw new Error(`Missing setting: ${name}`);
  return value;
}

const base = new URL(required('XANDR_API_BASE'));
if (base.protocol !== 'https:' || base.username || base.password ||
    base.pathname !== '/' || base.search || base.hash) {
  throw new Error('XANDR_API_BASE must be an HTTPS origin');
}
const username = required('XANDR_USERNAME');
const scope = required('XANDR_SCOPE');
const credential = new ClientSecretCredential(
  required('AZURE_TENANT_ID'),
  required('AZURE_CLIENT_ID'),
  required('AZURE_CLIENT_SECRET'),
);
let sessionToken;
let pendingLogin;

async function readJson(response, operation) {
  try {
    return await response.json();
  } catch {
    throw new Error(`${operation}: expected JSON (HTTP ${response.status})`);
  }
}

async function exchange() {
  const access = await credential.getToken(scope);
  if (!access?.token) throw new Error('Microsoft did not return an access token');
  const response = await fetch(new URL('/auth', base), {
    method: 'POST',
    redirect: 'error',
    headers: {
      'Content-Type': 'application/json',
      'Authentication-Token': access.token,
    },
    body: JSON.stringify({ auth: { username } }),
  });
  if (response.status !== 200) {
    throw new Error(`Xandr login failed (HTTP ${response.status})`);
  }
  const data = await readJson(response, 'Xandr login');
  if (data?.response?.status !== 'OK' ||
      typeof data.response.token !== 'string' || !data.response.token.trim()) {
    throw new Error('Xandr login did not return a usable session');
  }
  return data.response.token;
}

function getSession() {
  if (sessionToken) return Promise.resolve(sessionToken);
  if (!pendingLogin) {
    pendingLogin = exchange().then(token => {
      sessionToken = token;
      return token;
    }).finally(() => { pendingLogin = undefined; });
  }
  return pendingLogin;
}

export async function xandrGet(path) {
  const url = new URL(path, base);
  if (url.origin !== base.origin || url.username || url.password) {
    throw new Error('Use a path on the approved Xandr API origin');
  }
  for (let attempt = 0; attempt < 2; attempt += 1) {
    const sentToken = await getSession();
    const response = await fetch(url, {
      redirect: 'error',
      headers: { Accept: 'application/json', Authorization: sentToken },
    });
    const data = await readJson(response, 'Xandr GET');
    const expired = response.status === 401 &&
      data?.response?.error_id === 'NOAUTH_EXPIRED';
    if (expired && sessionToken === sentToken) sessionToken = undefined;
    if (expired && attempt === 0) continue;
    if (!response.ok || data?.response?.error_id) {
      throw new Error(`Xandr GET failed (HTTP ${response.status})`);
    }
    return data;
  }
}
```

Call `await xandrGet('/<approved-read-path>')` from your application, replacing the placeholder with a read operation your account is authorized to perform. Handle failures explicitly using sanitized status and error diagnostics. Never log credentials, configuration dumps, authentication bodies, or token values.

For an approved Azure managed-identity endpoint, replace the import and credential declaration with `ManagedIdentityCredential` from `@azure/identity` and `new ManagedIdentityCredential({ clientId: required('AZURE_CLIENT_ID') })`. Use the managed identity's client ID and omit the client secret. Federated workload identity requires the appropriate hosting-specific credential and setup, not this managed-identity-endpoint substitution.

### How renewal works

- The SDK obtains and caches Microsoft tokens. Every new `/auth` exchange calls `getToken(scope)` again so the SDK can renew the Microsoft token when necessary. Don't save a Microsoft token permanently in configuration. Client-credentials authentication doesn't issue a refresh token.
- Keep using the Xandr session even if the Microsoft token used to create it has expired. On confirmed Xandr session expiration, obtain a current Microsoft token and repeat `/auth` to get a usable Xandr session.
- The example handles `NOAUTH_EXPIRED`, not every 401 or 403 response. Confirm the expiration signal for your approved API route; other failures need investigation. It makes no lifetime assumption and doesn't sign in for every API request.
- Don't automatically replay writes (`POST`, `PUT`, `PATCH`, or `DELETE`). Add operation-specific replay and idempotency handling before adapting the GET retry pattern.
- SDK token renewal doesn't rotate an expiring client secret. Its owner must create a replacement before expiration, update the secret manager and application, restart or redeploy the client or recreate its credential instance to load the new value, verify fresh token acquisition, and then retire the old secret under the agreed plan.

This is a server-side example, not browser or mobile code. Add your application's normal timeouts, monitoring, and credential-management controls before rollout. There's no automatic password fallback.

## 5. Test, cut over, and confirm completion

1. **Rehearse on the agreed test account.** Verify fresh Microsoft token acquisition, `/auth` success, and representative required operations with the returned Xandr session. Check the intended account, member, and effective access.
1. **Test failure and renewal.** Confirm that expired sessions renew, concurrent calls don't cause a burst of authentication requests, and a second expiration stops rather than looping. An invalid Microsoft token, missing binding, or permission denial must fail visibly without password fallback. Check logs and monitoring for secret leakage.
1. **Obtain production agreement.** Confirm all consumers, environment and account readiness, deployment and conversion order, observation period, acceptance owners, and recovery steps. Don't infer production readiness from test success.
1. **Perform the agreed cutover.** For option A, coordinate conversion and the client switch. For option B, switch to the new username and identity settings only when that account's access is verified. Verify a fresh token-based sign-in and required production operations. An old session continuing to work isn't acceptance.
1. **Observe and clean up.** After acceptance, remove obsolete Xandr-password code and configuration. Retire old accounts and secrets only with owner approval and confirmation that no other consumer needs them.

> [!WARNING]
> Recovery isn't automatic password rollback. Removing a principal binding doesn't undo conversion or restore password sign-in. With separate accounts, an agreed rollback might switch back to an unchanged old account, but only after you verify that a fresh sign-in is still supported. Stop on unexpected state and involve your existing account administrator or Xandr onboarding contact.

### Troubleshoot migration issues

| If you see this issue | Check next |
|---|---|
| Microsoft token acquisition fails | Tenant and client IDs, approved scope, credential availability and expiration, and required tenant consent. Don't substitute a Microsoft Graph token. |
| `/auth` fails | Approved environment readiness, exact header and body, active API account, and matching tenant/object-ID binding. Don't assume every failure is expiration. |
| Management API denies access or hides the target | Administrator session, permissions, member scope, and correct numeric user ID. |
| Create returns a conflict, times out, or fails after writing | Inspect the intended username, account, and access before any retry or deliberate recovery. |
| A subsequent API call is denied | Use the Xandr session, not the Microsoft token. Distinguish session expiration from missing access. |

Send your integration names, affected usernames, engineering and identity owners, chosen account option (A or B), identity method, proposed test and cutover dates, and blockers through the agreed onboarding channel. Include tenant and object IDs as requested, never passwords, secrets, or tokens.

## Related content

- [Register an application with the Microsoft identity platform](/entra/identity-platform/quickstart-register-app)
- [Application and service principal objects in Microsoft Entra ID](/entra/identity-platform/app-objects-and-service-principals)
- [Best practices for Microsoft Entra application management](/entra/identity-platform/security-best-practices-for-app-registration)
- [Microsoft identity platform and the OAuth 2.0 client credentials flow](/entra/identity-platform/v2-oauth2-client-creds-grant-flow)
