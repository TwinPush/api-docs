# Authentication

Most TwinPush REST API routes identify the application with an App ID. The endpoint determines whether the request also needs an API key, a Device ID, or both.

## Application ID

Find your 16-character App ID in the TwinPush console and use it in the request path, for example `GET /api/v2/apps/${app_id}/devices`.

## Device ID

TwinPush returns a Device ID when the device is registered. Use that ID in device-specific paths. For example, a device can acknowledge delivery with `POST /api/v2/apps/${app_id}/devices/${device_id}/notifications/${notification_id}/received_notification` using the App ID, Device ID and notification ID. This endpoint does not require an API key.

## API keys

Each managed API key belongs to one application. Choose the key type and permissions for the integration.

| Key type | Typical operations |
| --- | --- |
| Application key (mobile SDK) | Register or unregister devices, record device activity on endpoints that require a key, or read SDK certificate pins. |
| Server key | Read device inventory, query notification reports and deliveries, or create and delete notifications. Grant the permissions your integration needs. |

In the console, open **Application settings → API keys → Edit**. Create a key, select its permissions, then open its details and select **Show key** to activate it. Copy the full value at that point. Each key can have an expiry date and a list of allowed IP addresses or CIDR ranges. Keep server keys in your server integration.

### Request header

Send the key in the `X-TwinPush-REST-API-Token` header. For example, list devices with a server key that has the `devices_read` permission.

```bash
curl --header "X-TwinPush-REST-API-Token: ${SERVER_API_KEY}" \
  "https://app.twinpush.com/api/v2/apps/${app_id}/devices"
```

Creating a notification requires `notifications_send`. Deleting a notification from the application requires `notifications_delete`. Both operations also accept the legacy `X-TwinPush-REST-API-Key-Creator` header, which takes precedence if you send both headers. Existing registration keys and migrated server keys keep their values and permissions.

### Troubleshooting HTTP 403

| `errors.type` | What to check |
| --- | --- |
| `InvalidToken` | Check the App ID and key, confirm the key is active, and verify that it has permission for the operation. |
| `SourceIpNotAllowed` | The key is valid for this operation. Compare the source IP in the message with the allowed networks on the key. For server keys, the team’s server-key IP filter must also allow the address when enabled. |

If a server key has no IP restrictions of its own, the team filter still applies. The team owner can review the allowed networks in **Authentication settings → IP filter for server keys**.
