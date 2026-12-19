# AlertChecker MCP Server

Connect an MCP-compatible AI assistant (including ChatGPT, Claude and other MCP clients) to your AlertChecker account. Create and manage alerts, inspect monitoring history, manage notification settings and webhooks, and receive event updates.

AlertChecker monitors the web for you and notifies you when a plain-English condition becomes true. You can ask an assistant to do things such as:

- "Alert me when the iPhone 16 Pro is back in stock at apple.com."
- "Show me my active alerts and pause the ones about travel."
- "What happened during the last few checks of my alert?"
- "Let me know when this alert triggers."

## Capabilities

The server exposes **20 tools**, three read-only resource patterns with subscription support, and an event subscription interface for webhook callbacks.

### Alert management

| Tool | Description |
|---|---|
| `create_alert` | Create an alert from a title and a factual statement or yes/no question. By default, the alert stops after notifying; set the recurring option only when the user asks for continued monitoring. |
| `list_alerts` | List alerts with search, active/inactive filtering, sorting and cursor pagination. |
| `get_alert` | Retrieve the full details and current monitoring state of an alert. |
| `update_alert` | Update an alert's title, condition and supported monitoring or notification preferences. |
| `set_alert_active` | Pause or resume an alert. |
| `delete_alert` | Delete an alert. |
| `restore_alert` | Restore a deleted alert. |

### History and events

| Tool | Description |
|---|---|
| `get_alert_history` | Retrieve the check history for an alert. |
| `list_alert_events` | List alert lifecycle and trigger events, with filtering and pagination. |
| `get_alert_event` | Retrieve the details of an individual alert event. |

### Notification deliveries and settings

| Tool | Description |
|---|---|
| `list_notification_deliveries` | List notification deliveries and their statuses. |
| `get_notification_delivery` | Retrieve a delivery and its attempt details. |
| `retry_notification_delivery` | Retry an eligible failed notification delivery. |
| `get_notification_settings` | Read the account's notification settings. |
| `update_notification_settings` | Update supported notification preferences. |

### Webhooks

| Tool | Description |
|---|---|
| `create_webhook_destination` | Create a webhook destination for alert notifications. |
| `update_webhook_destination` | Update a webhook destination. |
| `delete_webhook_destination` | Delete a webhook destination. |
| `test_webhook_destination` | Send a test notification to a webhook destination. |
| `get_webhook_payload_template` | Retrieve the payload template used for webhook notifications. |

Tool availability is controlled by the OAuth scopes granted to the connection. A client should only offer or call tools for which the user has granted the required scope.

## Resources and resource subscriptions

The server also exposes JSON resources that MCP clients can read and subscribe to:

| URI | Description | Required scope |
|---|---|---|
| `alerts://events` | The user's alert event feed, ordered newest first and returned with pagination cursors. | `events:read` |
| `alerts://events/{eventId}` | The detail for one alert event, including its alert snapshot and delivery state. | `events:read` |
| `alerts://alerts/{alertId}` | The current details and monitoring state for one alert. | `alerts:read` |

Clients can use the standard MCP resource subscription operations (`resources/subscribe` and `resources/unsubscribe`). Subscribed sessions receive resource-update notifications when the relevant resource changes. The event feed and individual event resources are useful for tracking history; the alert resource is useful for following the current state of a particular alert.

## Event subscriptions and webhook callbacks

In addition to MCP resource subscriptions, AlertChecker implements the MCP Events methods:

- `events/list` — discover the event types available to the connection.
- `events/subscribe` — subscribe a callback endpoint to an event type, optionally filtered to an alert.
- `events/unsubscribe` — cancel a matching event subscription.

Available event types:

| Event | When it is sent |
|---|---|
| `alert.created` | An alert is created in the account. |
| `alert.updated` | An existing alert is changed, activated, paused, verified, deleted, restored or has its notification configuration changed. |
| `alert.triggered` | An alert condition matches its notification rule and reaches a notification decision. |

Event callbacks use HTTPS and Standard Webhooks signing. The callback endpoint is verified when a subscription is created. Deliveries include a signed event envelope and are retried when a delivery failure is retryable. Subscriptions support cursors for resuming delivery; they can also expire, and are terminated when the associated OAuth grant is revoked.

**These are two distinct mechanisms:** MCP resource subscriptions notify the connected MCP session that a resource has changed; MCP Events subscriptions deliver selected event types to an HTTPS callback endpoint.

## OAuth scopes

AlertChecker uses OAuth 2.0 with PKCE and Dynamic Client Registration (RFC 7591). The user authorises the scopes requested by the MCP client. The available scopes are:

| Scope | Permission |
|---|---|
| `alerts:create` | Create new alerts. |
| `alerts:read` | List and inspect alerts; read individual alert resources. |
| `alerts:write` | Update, pause, resume, delete and restore alerts. |
| `events:read` | Inspect alert history and events; subscribe to event-feed resources and MCP Events. |
| `notifications:read` | Inspect notification delivery status and attempt records. |
| `notifications:manage` | Inspect and manage notification settings, webhooks and delivery retries. |

The default requested scope is `alerts:create`. Clients can request additional scopes when the user wants the corresponding capabilities. Access is checked by the server for each tool, resource and event operation.

## Connecting

**Server URL:** `https://alertchecker.com/api/mcp`

**Transport:** Streamable HTTP

**Authentication:** OAuth 2.0 with PKCE and Dynamic Client Registration. No manually created API key or client secret is required. MCP clients discover the OAuth configuration from:

```
https://alertchecker.com/.well-known/oauth-authorization-server
```

On first connection, you'll be redirected to sign in to AlertChecker using Google or a magic email link.

### Adding to ChatGPT

1. Open ChatGPT's app/connector settings and add a custom MCP connector (the exact menu wording depends on the ChatGPT version and workspace settings).
2. Set the server URL to `https://alertchecker.com/api/mcp`.
3. Complete the OAuth connection and sign in to AlertChecker.
4. Enable AlertChecker in a chat and ask it to create or manage an alert.

### Adding to Claude

1. Go to **Settings → Customize → Connectors → Add → Add custom connector**.
2. Set the name to `AlertChecker` and the remote MCP server URL to `https://alertchecker.com/api/mcp`.
3. Click **Add**, then **Connect**, and sign in.
4. Enable AlertChecker in a chat and ask it to create or manage an alert.

### Adding to Perplexity

1. Go to **Settings → Connectors → Add custom connector**.
2. Set the name to `AlertChecker` and the MCP server URL to `https://alertchecker.com/api/mcp`.
3. Complete the connection and sign in when prompted.
4. Enable AlertChecker in a chat and ask it to create or manage an alert.

## Icon

A public icon suitable for connector setup is available at [alertchecker.com/app-icon.png](https://alertchecker.com/app-icon.png) — PNG, 256×269px, under 9KB.

## Learn more

- [AlertChecker](https://alertchecker.com) — the main app
- [Model Context Protocol](https://modelcontextprotocol.io) — the open standard this server implements

## Support

Questions or issues: [support@alertchecker.com](mailto:support@alertchecker.com)
