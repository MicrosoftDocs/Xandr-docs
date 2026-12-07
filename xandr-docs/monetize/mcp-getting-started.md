---
title: Microsoft Monetize/Curate MCP – Getting started
description: Connect an AI client to Monetize or Curate with OAuth, run reports, troubleshoot delivery, and save workflows.
ms.date: 11/24/2026
ms.service: publisher-monetization
ms.subservice: microsoft-monetize
author: rgaritta
ms.author: v-garittar
---

# Microsoft Monetize/Curate MCP – Getting started

Connect a Model Context Protocol (MCP)-compatible AI client to Microsoft Monetize or Microsoft Curate to query reports, inspect configuration, and investigate delivery using natural language.

The server provides tools and account data; your AI client selects the tools and interprets results. Access is limited to your platform identity, seat, permissions, and enabled features.

## Why use MCP instead of calling APIs directly?

APIs give developers direct control over platform requests. MCP provides an interface designed specifically for AI agents, so you can ask for an outcome without building the API integration and workflow yourself.

- **Guidance for agents:** Tool descriptions, annotations, and schemas help the agent understand what an operation does, when to use it, and which inputs it needs.
- **Structured interactions:** Defined inputs and structured results help the agent select tools, pass parameters, and use the returned data in subsequent steps.
- **Higher-level operations:** MCP adds abstractions that aren't exposed as a single underlying API operation. For example, configuration validation brings together a deal and related settings, while system report templates package standard report definitions with interpretation guidance.

Use MCP for agent-led analysis and workflows; use APIs directly when you need custom application logic or precise control over individual requests. MCP complements the APIs rather than replacing them, and doesn't grant additional data access or permissions.

## Capabilities and access

| Capability | Microsoft Monetize | Microsoft Curate |
|---|---|---|
| Run reports, retrieve results, and generate chart data | Account-supported reports | Account-supported reports |
| Run standard analyses with report templates | Standard metrics, dimensions, and guidance for Monetize tasks | Standard metrics, dimensions, and guidance for Curate tasks |
| Create, update, run, and delete saved reports | User-owned reports | User-owned reports |
| Search objects and reference data | Supported seat object types | Supported seat object types |
| Validate configuration and inspect changes | Supported deals and line items | Supported deals and line items |
| Account issues, blocked demand, and revenue insights | Existing seller Insights access and data | Not available |
| Inventory and contention forecasts | Separate forecasting enablement and service access for eligible ad server accounts | Not available |
| Planner plans and estimates | Not available | Separate Planner closed-beta access |
| Deal creation (alpha) | Select members with the relevant write entitlement | Select members with the relevant write entitlement |

MCP access must be enabled for your seat and connection surface. Direct MCP and embedded Copilot access are enabled separately. Sign-in doesn't grant platform permissions or access to every discovered operation.

Some underlying platform features available through MCP, such as forecasting and Curate Planner, require separate enablement and may be subject to additional contractual requirements. Enabling MCP doesn't automatically enable these features. Contact your account representative to confirm eligibility, any applicable contract requirements, and how to request access.

Creating and editing delivery objects is in alpha, with deal creation available to select members. Access depends on the operation and your account's enablement. Saving your own reports doesn't require delivery-object write access; Planner access is managed separately. Contact your account representative to discuss availability for your account.

## Connect your AI client

### Prerequisites

You need:

- An active Monetize or Curate account with MCP enabled for your seat.
- A Microsoft Entra identity linked to that account.
- An AI client that supports remote MCP over Streamable HTTP and browser-based OAuth.

No local MCP server, separate Xandr API credentials, or API key is required.

### OAuth setup

Add your platform's MCP URL to the client's remote-server configuration, select OAuth, and complete Microsoft sign-in:

| Platform | MCP URL |
|---|---|
| Microsoft Monetize | `https://monetize.xandr.com/mcp` |
| Microsoft Curate | `https://curate.xandr.com/mcp` |

Use automatic discovery and dynamic client registration where supported. Both platforms currently use the shared Monetize authorization server; changing the MCP URL to Curate doesn't change the OAuth URLs.

If manual configuration is required, use:

| Setting | Value for both platforms |
|---|---|
| Authorization URL | `https://monetize.xandr.com/mcp/authorize` |
| Token and refresh URL | `https://monetize.xandr.com/mcp/token` |
| Dynamic registration URL | `https://monetize.xandr.com/mcp/register` |
| Authorization-server discovery URL | `https://monetize.xandr.com/.well-known/oauth-authorization-server` |
| Scope | `https://ads.xandr.com/auth.token` |
| Manual client ID | `4403d8a2-41a0-41f7-99cd-48724dda2047` |
| Client secret | None; leave blank |
| Token endpoint authentication | `none` |
| PKCE method | `S256` (required) |
| Grant types | `authorization_code`, `refresh_token` |

Retain a dynamically registered client ID if one was issued. For manual setup, the client must send its actual callback URI; the manual client ID doesn't resolve a redirect-URI mismatch. Clients that require a secret or lack S256 PKCE support are incompatible. Let the client manage tokens; don't put them in prompts or shared configuration.

**Curate discovery:** Start at `https://curate.xandr.com/.well-known/oauth-protected-resource/mcp` and follow `authorization_servers` to the advertised issuer, currently `https://monetize.xandr.com`. The resource must match the Curate MCP URL, while authorization-server metadata must match the advertised issuer. The hosts don't need to match. Don't use `https://curate.xandr.com` as a separate issuer: its authorization-server metadata alias currently returns the Monetize issuer and can fail strict issuer validation.

### Client setup

Use the OAuth settings above for all clients. Availability depends on your client plan and workspace policies; follow the vendor guide if menu labels differ.

| Client | Setup | Official guide |
|---|---|---|
| Microsoft 365 Copilot | Use a custom federated MCP connector with administrator-managed access. Check the [connection notes](#copilot-connection-notes) below. | [Custom federated connectors](/microsoft-365/copilot/connectors/set-up-custom-federated-connectors) |
| Copilot Studio | Add the MCP server to an agent's tools with OAuth. Check the [connection notes](#copilot-connection-notes) below. | [Connect an MCP server](/microsoft-copilot-studio/mcp-add-existing-server-to-agent) |
| ChatGPT web | In **Plugins**, add a custom MCP server with the platform URL and OAuth. Review tools, then select it with `@` in a new chat. Use the legacy **Apps** path if that is what your workspace provides. | [Custom MCP connections](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) |
| Claude web or Desktop | Under **Customize > Connectors**, add a custom **Web** connector with the URL, complete OAuth, and enable it for the conversation. Team or Enterprise administrators may need to add it first. | [Remote connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) |
| Claude Code | Run `claude mcp add --transport http xandr <MCP-URL>`, then open `/mcp` to authenticate. | [MCP setup](https://code.claude.com/docs/en/mcp) |
| Cursor | Add the URL under `mcpServers` in `.cursor\mcp.json` or `%USERPROFILE%\.cursor\mcp.json`. Enable the server and complete OAuth. | [MCP setup](https://cursor.com/docs/mcp) |
| GitHub Copilot (VS Code) | Add an HTTP server in `.vscode\mcp.json`, then start it and authenticate from the MCP controls. | [MCP setup](https://code.visualstudio.com/docs/agent-customization/mcp-servers) |

VS Code configuration:

```json
{
  "servers": {
    "xandr": {
      "type": "http",
      "url": "https://monetize.xandr.com/mcp"
    }
  }
}
```

Cursor configuration:

```json
{
  "mcpServers": {
    "xandr": {
      "url": "https://monetize.xandr.com/mcp"
    }
  }
}
```

For Curate, set `url` to `https://curate.xandr.com/mcp`.

### Copilot connection notes

Follow the linked setup guides using your platform's MCP URL and the [OAuth settings above](#oauth-setup). Confirm the connector supports PKCE S256, token authentication `none`, no client secret, and its actual callback URI. The guides don't establish compatibility with every connector variant. Test `whoami`, a read-only query, and token refresh.

For Copilot Studio agents, follow the separate [publishing and user-access guide](/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams) to make the agent available in Microsoft 365 Copilot.

For Microsoft 365 work context, configure [Work IQ in Copilot Studio](/microsoft-copilot-studio/agents-experience/add-work-iq) separately. That guide covers the GitHub Copilot harness; the MCP setup guide covers the standard harness. Work IQ doesn't replace Xandr authentication or grant seat access.

## Confirm your user and seat

A new direct MCP sign-in uses your default linked user. If none is set, selection follows alphabetical order of the associated member name, not username. The endpoint selects the platform, not the member.

Before working with account data, ask your AI client to confirm your current user and seat. Repeat this after reconnecting or switching accounts:

> Show my acting username, user ID, member name, member ID, time zone, and switching status. List any other linked identities with their user and member IDs.

The acting user's permissions and member context apply to tool calls. Quickswitch results distinguish that user from the original signed-in identity. Keep user IDs and member IDs separate; an unexpected context can explain missing data or saved reports.

### Select a linked identity

Ask your AI client to select the linked identity for the seat you want to use:

> Show the identities linked to my sign-in. Switch to the identity I choose, then confirm my acting username and seat.

Selection applies only to the current session and identities linked to your Microsoft sign-in. It doesn't change your saved default user or favorite seat. If unavailable, ask your account team about linked-seat selection.

**Agent instructions - linked-identity selection**

When `select_seat` is available, use `whoami` to list linked identities, call `select_seat` with the chosen identity's `user_id` (not its member ID), then run `whoami` again to confirm the acting user and member.

### Quickswitch

If you already have platform quickswitch permissions, you can ask your AI client to act as another permitted user. Quickswitch is different from selecting an identity linked to your Microsoft sign-in: member users can switch only into permitted publisher or advertiser users within their active member. Platform administrators have broader access, subject to member protections.

> Quickswitch to user `<user-id>` and confirm the acting user and seat before continuing.

To return, ask your client to switch back to the session's original signed-in user. This doesn't undo a linked-identity selection or change your saved default.

In embedded platform chat, use the application's account switcher; `select_seat`, `switch_user`, and `switch_back` aren't available.

**Agent instructions - quickswitch**

Use `switch_user` with either `user_id` or `member_id`, not both. Prefer an explicit user ID when multiple users could apply. Present any protection warning to the user for review before acknowledging it. Use `switch_back` to return to the session's original signed-in user, not to undo `select_seat` or change the saved default. Confirm the result with `whoami`.

## Choose a starting point

You can ask questions without naming tools. Use these routes for common tasks:

| Task | Starting point |
|---|---|
| Repeat a data pull | Run its saved report by ID |
| Investigate a known deal or line item | Validate configuration, then check delivery reports |
| Run a standard diagnostic | List and run report templates |
| Build a custom analysis | List and describe reports before querying |
| Find account issues | List account issues, then retrieve category details (Monetize) |
| Investigate blocked demand | List blocks, then retrieve entity/history breakdowns (Monetize) |
| Review business performance | Get revenue KPIs, then drill into drivers (Monetize) |
| Inspect stored settings | Search by object type and ID; schema discovery describes fields, not stored values |
| Investigate a recent change | Get change history, then transaction details if needed |

## Save and reuse reports

| Component | Purpose |
|---|---|
| System report template | Server-maintained standard metrics, dimensions, filters, and interpretation guidance for a common task |
| Saved report | User-owned definition preserving filters, date rules, grouping, sorting, time zone, and output format |
| Client skill or saved instructions | Reusable analysis steps, comparisons, thresholds, and output format |
| Client automation | Schedule or trigger; requires separate client or orchestration setup |

### Create a reusable report

Ask your AI client to build and preview a report, then save it once you're happy with the results. Specify the seat, information you need, reporting period, and time zone. Keep the saved report ID so you can request the same analysis again.

Example:

> Show revenue, impressions, and CPM by publisher and buyer for the last seven complete days in UTC. Verify the supported report fields. After I approve the results, save the definition as "Weekly publisher and buyer review" and return its ID.

For subsequent runs:

> Run saved report `<saved-report-id>` with the same filters, grouping, and time zone. Summarize changes and state the actual reporting dates, report ID, and data availability.

Saved reports belong to the acting user, so confirm your user and seat if a report is missing. For a rolling report, ask for a relative period such as "the last seven complete days"; fixed dates don't advance on later runs. Scheduling is configured separately in your client or orchestration platform.

### Agent instructions - saving and maintaining reports

The following steps are for your AI client or a reusable agent workflow; you don't need to call these tools manually.

1. Confirm the platform, seat, report type, metrics, dimensions, filters, time zone, date rule, and comparison period.
1. Discover the schema and run a small query for the user to review.
1. After approval, create an unscheduled definition with `write_saved_report`; retain its returned ID and name.
1. Fetch it with `list_saved_reports` and execute it with `run_saved_report` to verify the stored definition.
1. Save client instructions referencing the report ID and required analysis. Save any separate comparison query too.

Saved report IDs are opaque strings identifying definitions; `report_id` identifies an execution. Use supported relative date rules for rolling reports.

- `write_saved_report` creates with `action="create"` and no ID, or updates with `action="update"` and the existing ID. Updates replace the full definition. Fetch first and use returned `write_args`; a `write_warning` means safe round-tripping isn't established.
- Scheduling fields aren't supported, and scheduled-report updates are rejected. Manage those reports in the platform's scheduling interface or create a separate unscheduled definition.
- Listings return the acting user's reports, not all member reports. New reports default to 12-month expiration; explicit expiration can't exceed 12 months from creation or update.
- Saved definitions don't freeze data. Record execution time, reporting window, time zone, currency, and provisional-data warnings.

## Run system report templates

System report templates are ready-to-use starting points for common analyses, such as deal delivery or bid-error diagnostics. Each template includes a standard set of metrics and dimensions (the fields used to group results), along with filters, sorting, defaults, and interpretation guidance. Your agent doesn't need to assemble a report definition from scratch each time.

For example, the Monetize deal funnel template includes matched impressions, bid requests, bids, and impressions won. A separate multi-buyer template breaks the funnel down by buyer. You provide the deal and reporting period; the agent uses the standard definition to establish a consistent baseline before investigating further.

> Show the standard delivery funnel for deal 12345 for the last seven complete days in UTC. Explain where delivery drops off, then break it down by buyer if needed.

### Agent instructions - running report templates

Use `list_report_templates` to inspect available IDs, parameters, and intervals, then `run_report_template` with required IDs inside `filters`.

| Template ID | Use |
|---|---|
| `deal-metrics` | Monetize deal funnel and revenue |
| `deal-bid-error-diagnostics` | Monetize bid eligibility and rejection errors |
| `deal-multi-buyer-diagnostics` | Monetize per-buyer funnel after the overall deal report |
| `line-item-delivery` | Monetize guaranteed/augmented delivery; requires line item and seller member IDs |
| `line-item-creative-bid-errors` | Monetize creative rejections; use creative IDs from validation and the required seller member ID |
| `line-item-pacing-risk` | Monetize live pacing-risk candidates; validate before confirming risk |
| `curate-curated-deal-metrics` | Outbound curated-deal funnel |
| `curate-seller-deal-metrics` | Standard, non-curated seller deals; not the outbound curated-deal view |
| `curate-deal-multi-buyer-diagnostics` | Outbound curated-deal funnel by buyer |
| `curate-curator-bid-error-diagnostics` | Curator buy-side sourcing errors; requires outbound `curated_deal_id` |

Availability depends on the platform and connection. Templates supply metrics, grouping, and sorting; supported overrides apply only to the current execution.

### Historical template controls

| Control | Default and overrides |
|---|---|
| `filters` | Required object/account IDs plus supported optional filters |
| Reporting window | `last_7_days` for the historical templates above. Use an advertised `report_interval` or inclusive `start_date`/`end_date` in `YYYY-MM-DD`, not both |
| `time_granularity` | `daily` for `line-item-delivery`; `cumulative` for the other historical templates above. Override with a supported value |
| `timezone` | Acting user's profile time zone; set `UTC` for cross-account comparisons |
| `num_elements` | 100 by default; maximum 1,000. Check for incomplete results |
| `having` | Bid-error and curator-sourcing-error templates default to `error_count > 1000`. An explicit value replaces the default; `[]` clears it |
| `timeout_seconds` | 30 by default; maximum 120. An unfinished report isn't an empty result |

For example, `run_report_template` with `{"template_id":"deal-metrics","filters":{"deal_id":[12345]}}` uses the defaults. To query one buyer by day:

```json
{
  "template_id": "deal-metrics",
  "filters": {
    "deal_id": [12345],
    "buyer_member_id": [67890]
  },
  "start_date": "2026-11-01",
  "end_date": "2026-11-07",
  "time_granularity": "daily",
  "timezone": "UTC",
  "num_elements": 200
}
```

For low-volume error investigations, check the default threshold before interpreting an empty result. Use `having=[]` to include errors with counts of 1,000 or fewer.

### Live pacing-risk template

`line-item-pacing-risk` requires at least one of `pacing_below_percent` or `ending_within_days`. It accepts `timezone` and `num_elements`, but not historical intervals, dates, `time_granularity`, `having`, or `timeout_seconds`.

```json
{
  "template_id": "line-item-pacing-risk",
  "filters": {
    "pacing_below_percent": 80,
    "ending_within_days": 7
  },
  "num_elements": 5
}
```

Here, 80 means 80%, not 0.8. The query selects active, non-archived line items in progress at or below the pacing threshold and orders lowest pacing first.

For recurring use, save the template ID and overrides in client instructions. Templates can change with the server, and not every underlying source supports `write_saved_report`; retain live pacing calls directly in the workflow. Example IDs throughout this page are illustrative.

## Example: troubleshoot a deal

Ask your AI client to check a deal's configuration and delivery, identify where delivery is breaking down, and recommend a next action:

> Troubleshoot deal 12345. Check its configuration and delivery funnel, investigate the first failing stage, and recommend the next action.

### Agent instructions - deal troubleshooting

The workflow below is for your AI client, not a checklist of tools you need to call manually. You can save it as a client skill or reusable instructions. It starts with configuration validation and standard delivery reports before deeper investigation. This example covers **Monetize seller deals**:

```text
Deal delivery troubleshooting

Inputs: deal ID or linked line item ID, reporting window, and time zone.
Use the discovered tool names and schemas. Keep the investigation read-only.

1. Validate configuration.
   Call validate_object_config with object_type="deal" and either deal_id or
   line_item_id. Use the returned related objects; don't fetch the parent chain
   again. Retain the verdict, blockers, and partial-verification warnings.
   If this is a curated deal, stop and use a Curate connection.

2. Check the baseline funnel, even if validation found an issue.
   Run run_report_template with template_id="deal-metrics" and
   filters={"deal_id":[<resolved-deal-id>]}. Use the requested period/time zone,
   or the template defaults, and state the actual reporting window.
   Read imps_matched -> bid_requests -> bids -> imps_won in order.
   Identify the first zero or material drop; valid configuration isn't proof
   of healthy delivery.

3. Investigate only the relevant branch.
   - No matched inventory: inspect acceptance, targeting, and supply evidence.
   - Matched inventory but no requests: report the routing break for
     buyer/platform investigation.
   - Requests but no bids: identify the affected buyer and verify targeting
     before buyer follow-up; don't invent a buyer-side cause.
   - Bids but few/no wins: check ineligible_bid_rate. For rejected bids, run
     "deal-bid-error-diagnostics". Check its default error_count > 1000
     threshold; use having=[] for low-volume investigations.
   - Multiple buyers: run "deal-multi-buyer-diagnostics" to isolate the buyer.
   - Recent decline: rerun the funnel daily to locate the drop, then inspect
     get_change_history around that date. Timing alone doesn't prove causation.
   Use run_report_template for these follow-up templates with the same scope.
   If still unclear, compare a structurally similar deal before escalating.

4. Return one concise diagnosis.
   Include the configuration verdict, funnel values, first failing stage,
   supporting deal/buyer IDs, verified findings, and one next action.
   Separate evidence from hypotheses and flag incomplete checks.
```

For Curate, use the platform- and deal-type-specific templates [listed above](#run-system-report-templates). Keep curator sourcing failures separate from downstream buyer failures.

For standalone guaranteed/augmented line items, validate with `object_type="line_item"` and `line_item_id`, then assess delivery against the configured goal, flight, and pacing strategy rather than a flat daily target.

## Investigate Monetize seller insights

Insights use existing seller permissions and available data; there is no separate MCP-tool feature gate.

### Account issues

Call `list_account_issues`, then pass a returned category to `get_account_issue_details`. Findings are candidates for investigation, not confirmed current problems.

| Category | Follow-up |
|---|---|
| Ads.txt mismatches | Check affected domain/app setup and filtered-request volume |
| Placement issues | Check requests, responses, sold impressions, win rate, and bid rejections |
| Deals not spending | Validate configuration and check the recent deal funnel |
| Blocked brands | Review the ad-quality profile and intended policy before proposing an exception |
| GDPR/TCF signals | Inspect consent patterns and publisher integration |
| PSP configuration issues | Check request/bid activity, floors, and ad-quality blocks |
| PSP demand-partner issues | Verify activity, timeouts, and errors before escalation |
| Line item pacing, where enabled | Check remaining flight, goal, pacing strategy, and configuration |

For snapshot categories, report `latest_run_date` and cadence, then verify findings against current configuration or reports. Qualify daily snapshots older than one day and weekly snapshots eight or more days old.

`line_item_pacing` is live, member-wide, and requires monitoring-data access. It doesn't support publisher/site filters or issue status/history; `new_issues` is unavailable. Respect `has_more`, lower bounds, and truncation flags.

Preserve units: filtered requests aren't issue-record counts. Don't sum category counts or treat unavailable or null results as zero. Issue tools are read-only; they don't dismiss or archive findings.

> Review account issues and verify up to five priority findings. Include affected IDs, detection date or live-query time, evidence, and next step. For flagged deals, validate configuration and check the recent funnel. Don't change settings or issue status.

### Blocked demand

Call `list_blocked_demand`, then use a returned row ID with `get_blocked_demand_breakdown`.

| Module | Investigation |
|---|---|
| `ad-quality` | Brand/category blocks and intended seller policy |
| `floor-rule` | Rejected bids, blocked-bid CPM, and changes over time |
| `demand-issue` | Bidder/creative errors and returned resolution guidance |
| `bid-rejection` | Deal, creative, or buyer rejection context and relevant validation |

Review all four modules for an account-wide assessment. Preserve filters and dates across supported buyer, publisher, placement-group, and history views. History shows when blocking changed, not necessarily why.

Blocked bid value isn't lost or guaranteed recoverable revenue. Don't add overlapping categories into a single opportunity estimate.

> Review all four blocked-demand modules for the last seven complete days. Investigate the largest values, increases, and new blocks using supported breakdowns. Return up to five findings with IDs, blocked bid value, trend, and next step. Don't change floors or ad-quality rules.

### Revenue

Use `revenue_kpi` for headline comparisons and `revenue_analytics` or chart tools for drivers. Revenue insights use UTC dates and USD values; report the actual query and comparison windows, not the full available-data range. Use standard reports for supported local time zones, other currency treatment, or custom dimensions.

## Configure recurring workflows

MCP doesn't provide scheduling or Teams or email delivery. Your client or orchestration platform must schedule runs, maintain authentication, and configure the destination.

First verify an on-demand run, then save supported report definitions and client instructions. For reusable workflows, use generic tools with explicit report/template IDs and parameters; direct shortcuts can change. Recheck advertised names, schemas, and available IDs at execution time.

| Workflow | Example schedule | Method and output |
|---|---|---|
| Under-delivery risk | Daily, 9 AM | Query live pacing, validate candidates, and report up to five line items with IDs, pacing, flight end, blockers, and action |
| Deal spend stoppage | Daily, 10 AM | Validate flagged deals and yesterday's funnel; report deal/buyer IDs, failed stage, and follow-up |
| Business review | Monday, 10 AM | Compare the last seven complete days with the prior seven; summarize KPIs, driver IDs, and up to three actions |
| Blocked demand | Daily, 10 AM | Review all four modules and investigate new or worsening blocks; report IDs, trends, blocked bid value, and verification |
| Account hygiene | Daily, 10 AM | Verify new or reopened ads.txt, placement, TCF, and PSP findings; include freshness, IDs, impact, and owner |
| Buyer spend and mix | Daily, 10 AM | Compare complete seven-day windows by buyer; include absolute and percentage changes and strategic buyers even if flat. Use reports for creative-size/video-context detail |

These are suggested client schedules, not existing platform alerts. Specify schedule and data time zones separately. Insights examples apply to Monetize; use Curate reports/templates where appropriate.

> Save this deal-health workflow with its criteria and report IDs. Schedule it for Mondays at 10 AM Europe/London and send the digest to our configured Teams destination. Include deal/buyer IDs, failed funnel stage, and next step. Keep it read-only and confirm whether scheduling and delivery were configured.

If scheduling or delivery isn't supported, retain the workflow for on-demand use. A conversational acknowledgment isn't evidence that a schedule exists.

Save selection criteria, comparison windows, thresholds, maximum findings, and escalation rules. Track the last successful run and prior findings to distinguish new, persistent, worsening, and resolved issues. Check report ownership and expiration.

Each digest should state the seat, run time, reporting/comparison windows, freshness, supporting IDs, evidence, and action. Report incomplete data, authentication/query failures, and delivery failures explicitly. Use bounded retries and duplicate-notification controls; keep delivery changes separate from read-only monitoring.

### Example: daily brand spend threshold

> Every day at 10 AM UTC, alert me to brands spending over $1,000 on our inventory yesterday (UTC). Include brand IDs, names, and amounts, highest first. Send an alert only when there are matches.

For Monetize, use `historical_analytics_creative`, selecting `brand_id`, `brand_name`, and `revenue`. Here, the amount is seller revenue attributed to the brand, not its total DSP spend. Apply the threshold with `having`, which filters aggregated results:

```json
{
  "time_period": "yesterday",
  "timezone": "UTC",
  "grouping": ["brand_id", "brand_name"],
  "having": [
    {"revenue": {"operator": ">", "value": 1000}}
  ],
  "orders": [
    {"order_by": "revenue", "direction": "DESC"}
  ]
}
```

These are reporting parameters, not a complete tool call. Use the active member context and exclude `brand_id=0` (unattributed). The `>` operator excludes exactly $1,000; use `>=` to include it. Apply the threshold in the report, not after fetching a limited set of rows. Configure the schedule and notifications in your client.

## Tool reference

Use the exact names returned by your client's MCP `tools/list` operation, following `nextCursor` when paginated. Names usually have `monetize_` or `curate_` prefixes; some connections retain `xandr_`.

Live descriptions and input schemas are authoritative for your connection. Use `describe_*` and catalog tools for operation-specific details. Discovery doesn't grant access to every operation.

The reference below covers 49 base names across both platforms, not 49 tools per connection. It excludes generated report/search/template shortcuts, the specialized modeled-audience seed lookup, and internal experimental tools. **Both** means Monetize and Curate, subject to platform-supported data and operations.

### Reports, templates, and saved reports

These tools support both platforms. Saved-report tools require a user-owned report context; they don't require delivery-object write enablement.

| Tool | Purpose and constraints |
|---|---|
| `list_reports` | Discover available report types |
| `describe_report` | Inspect columns, filters, and time controls before querying |
| `run_report` | Run a custom definition; retain execution IDs and availability warnings |
| `get_report_catalog` | Discover domain fields; validate selections with `describe_report` |
| `get_report_status` | Check an asynchronous execution with bounded polling; don't resubmit |
| `download_report` | Retrieve generated results when ready |
| `run_chart_report` | Run a report with chart output; handle pending results |
| `chart_from_report` | Chart a completed report using its `report_id` |
| `list_report_templates` | Discover template IDs, parameters, and intervals |
| `run_report_template` | Execute a template with accessible data and supported controls |
| `list_saved_reports` | List/fetch your definitions; inspect expiration and `write_args`/`write_warning` |
| `write_saved_report` | Create or fully replace an unscheduled definition |
| `run_saved_report` | Run a saved definition; handle immediate or asynchronous results |
| `delete_saved_report` | Delete by exact ID; check recurring workflow references first |

### Objects and reference data

These tools support both platforms, with object/operation-specific restrictions.

| Tool | Purpose and constraints |
|---|---|
| `list_objects` | Discover types and `supported_operations`; search support doesn't imply writes |
| `describe_object` | Inspect schemas and separate create/edit contracts, not stored object values |
| `search_object` | Retrieve actual objects; use type/ID or narrow filters and pagination |
| `identify_object` | Resolve unknown types; numeric IDs aren't globally unique |
| `get_object_meta` | Inspect field/filter/sort metadata; check whether its source is live or spec-derived |
| `write_object` | Create/edit entitled objects in alpha; set `operation`, discover fields, and provide an ID for edits. Omitted edit fields are preserved |
| `create_object` | Legacy create-only entry point with its own entitlement; not a substitute for edit |
| `list_reference_data` | Discover lists such as geography/device types |
| `describe_reference_data` | Inspect list schemas, filters, and identifier types |
| `search_reference_data` | Resolve required reference IDs and labels |

Some types expose `search_<object_type>` shortcuts. `search_modeled_audience_seeds` is Curate-only and requires the deal/modeled-audience write feature despite being read-only.

Curated-deal writes and modeled-audience creation are Curate operations. Non-curated deals, standalone line item/inventory creation, and placement editing are Monetize operations. Confirm the specific contract and entitlement; shared entry points don't imply cross-platform support, arbitrary fields, delete, clone, or upsert.

Shared deal changes may affect multiple linked line items. Select the intended line item and review impact before acknowledging a shared change.

### Validation and change history

These tools support both platforms. Validation requires read access to the supported object's configuration chain.

| Tool | Purpose and constraints |
|---|---|
| `validate_object_config` | Validate a known deal/line item; keep configuration verdict separate from delivery |
| `get_change_history` | Start here for before/after summaries; specify object and dates, and inspect skipped/filtered-entry warnings |
| `get_change_log` | Query service transactions, not field-level diffs |
| `get_change_log_group` | Inspect grouped transactions using returned IDs |
| `get_change_log_detail` | Inspect field changes; retain actor/time/before/after values without assuming causation |

### Monetize seller insights

These tools require existing seller Insights access and data, not separate MCP-tool enablement. Live pacing also requires monitoring-data access.

| Tool | Purpose and constraints |
|---|---|
| `list_account_issues` | Discover categories; check freshness, units, availability, and truncation |
| `get_account_issue_details` | Retrieve/filter candidates; verify snapshots and respect live-pacing restrictions |
| `list_blocked_demand` | Rank new, worsening, or high-value blocks |
| `get_blocked_demand_breakdown` | Drill into supported entities/history using the original filters and dates |
| `revenue_kpi` | Compare revenue, CPM, impressions, and ad requests in USD/UTC |
| `revenue_analytics` | Explain changes by supported dimensions; filter before paginating |
| `revenue_kpi_chart` | Compare daily metrics or one metric with its prior-period series; prior-period comparison uses the same metric on both axes |
| `revenue_dimension_chart` | Chart a metric's daily trend across a supported dimension |

### Session identity

| Tool | Platform | Purpose and constraints |
|---|---|---|
| `whoami` | Both | Confirm acting user, seat, and time zone |
| `select_seat` | Both; direct only | Requires linked-seat selection and a supported OAuth session; select a linked `user_id` |
| `switch_user` | Both; direct only | Requires existing quickswitch permission; doesn't grant new access |
| `switch_back` | Both; direct only | Return from quickswitch; requires a quickswitch-capable or already-switched session |

### Monetize forecasting

Both tools require separate forecasting enablement for an eligible ad server seat. Execution also requires forecast-service access for the member.

| Tool | Purpose and constraints |
|---|---|
| `describe_forecasting` | Discover operations and inspect targeting, dates, and exclusions |
| `forecasting` | Execute the explicit operation, such as inventory/contention; estimates aren't delivery guarantees |

### Curate Planner

Planner is in closed beta. API operations require Planner permissions; creating or updating plans doesn't require object-write enablement. Reading `describe_plan` alone doesn't establish API access.

| Tool | Purpose and constraints |
|---|---|
| `list_plans` | List your saved plans |
| `describe_plan` | Read strategy schema documentation without calling the Planner API |
| `get_plan_estimate` | Get saved-plan estimates; distinguish baseline from targeting-constrained estimates |
| `create_plan` | Create a plan with a name and strategy; requires create permission |
| `update_plan` | Replace a plan's name and strategy; requires update permission. Don't assume partial updates |
| `delete_plan` | Permanently delete a plan; requires delete permission. Verify the ID and intent |

### Direct shortcuts

Some connections expose reports, templates, and searches as individual tools. Their availability can change without notice; a missing shortcut doesn't imply a missing underlying capability. Check the generic catalog.

| Example shortcut | Generic equivalent |
|---|---|
| `monetize_troubleshoot_deal_metrics` | `run_report_template`, `template_id="deal-metrics"` |
| `monetize_troubleshoot_deal_bid_errors` | `run_report_template`, `template_id="deal-bid-error-diagnostics"` |
| `monetize_troubleshoot_deal_multi_buyer` | `run_report_template`, `template_id="deal-multi-buyer-diagnostics"` |
| `curate_curator_analytics` | `run_report`, `report_type="curator_analytics"`, after schema discovery |

Use generic routes in saved workflows: `list_reports` / `describe_report` / `run_report`, `list_report_templates` / `run_report_template`, or `list_objects` / `describe_object` / `search_object`. Template shortcuts run reports, not configuration validation.

## Troubleshooting

| Symptom | Check |
|---|---|
| OAuth discovery or sign-in fails | Remote HTTP URL, client discovery support, and manual OAuth settings |
| Client requires a secret or another PKCE method | Compatibility with public-client OAuth: `none`, no secret, S256 |
| Redirect/registration error | Actual callback URI and dynamically issued versus manual client ID |
| Access denied after sign-in | `whoami`, linked seat, MCP enablement, feature entitlement, and platform permissions |
| Unexpected user/member | Default-user selection; use `select_seat` where available |
| Saved report missing | Acting user, seat, and expiration |
| Saved-report update rejected | Schedule, unsupported definition, or `write_warning` |
| Invalid field or interval | Live report/template schema |
| Empty/incomplete result | Filters, dates, thresholds, pagination, status, and data-availability warnings |
| Alert missing | Client scheduler, authentication, run result, and message destination |

## Support

Contact your account representative or support team for unexpected responses or tool errors. Include sanitized tool inputs and responses, not only the agent's interpretation.

Use this prompt in the affected conversation:

```text
Draft a support ticket from this conversation for my review. Don't submit it,
rerun writes, or change configuration. Mark missing evidence "not captured".

Include:
- Task, expected/actual behavior, impact, and whether the issue repeats.
- Platform, MCP endpoint, direct MCP or embedded Copilot, and client/version.
- Relevant member and acting user IDs; note seat selection or quickswitch.
- Occurrence and tool-call times with time zone; reporting/comparison windows,
  report time zone, freshness, pagination, and incomplete-data warnings.
- Relevant tool sequence, inputs, response excerpts, errors/status codes, and
  request/correlation or support IDs. Identify omitted/truncated content.
- The disputed agent interpretation, separate from tool responses, and prior
  troubleshooting with observed results.

Sanitize every excerpt, including nested inputs, responses, and free-text
errors. Fully replace passwords, tokens, authorization headers, cookies,
client secrets, authorization codes, and credential-bearing URLs with
[REDACTED: reason]. Remove personal information and unnecessary confidential
customer/commercial data. Retain only identifiers needed by authorized support.
Don't invent missing calls, results, timestamps, or IDs.

Return the sanitized draft, a list of redaction types and missing evidence,
and anything needing manual review. Don't repeat removed values.
```

Review redactions before sending through an authorized support channel, not a public forum. Share focused excerpts rather than full conversations or logs. Check screenshots and attachments separately; sanitizing ticket text doesn't sanitize files.

## Related documentation

- [MCP configuration reference for VS Code](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)
- [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)
- [Monetize OAuth authorization-server discovery](https://monetize.xandr.com/.well-known/oauth-authorization-server)
