# API Concepts

Twinpush is a platform designed and built with the goal of making the process of sending push notifications to users really easy and intuitive. With that goal in mind, we offer a REST API that offers a wide functionality to be consumed through simple Web Service calls.

## What is REST?

It is a style of software architecture for distributed systems based on representations of resources and the manipulation of these resources through those representations.

## TwinPush Resources

TwinPush handle the following resources:

- **Application**: Is the first level of every API request. Represents a mobile application present in one or more platforms (iOS or Android).
- **Device**: Is the representation of a mobile device registered in an Application of the platform.
- **Notification**: A message created to be sent through a Push Notification to the devices of an Application. A notification is related to an application, but also with the devices to which it is targeted.

## RESTful routes

TwinPush offers the functionality through the API using RESTful routes that utlizes HTTP verbs to keep unique paths to a minimum, while making it easy to integrate and debug.

To access to a resource methods, URL must contain the correct path for the desired object:

| resource            | example path |
|---------------------|--------------|
| Application         | `/apps/:app_id/method` |
| Notification        | `/apps/:app_id/notifications/:notif_id/method` |
| Device              | `/apps/:app_id/devices/:device_id/method` |
| Device Notifications| `/apps/:app_id/devices/:device_id/notifications/:notif_id/method` |

## SSL

All the requests will be done with SSL, though HTTPS secure protocol calls.

## Input & Output Format

All API methods will return JSON objects as result and will expect JSON objects as body parameters in UTF-8 Character set.

For POST and PUT requests, it is required to include the following header:

```bash
Content-Type: application/json; charset=utf-8
```

## Pagination

In order to allow working with a big amount of records, TwinPush offers paginated results for every Web Service that returns a collection of objects.

| param       | description | default |
|-------------|-------------|---------|
| _per\_page_ | The number or results per page | 30 |
| _page_      | Current page. First page is 0. If 0 or negative value is given, page 1 will be returned | 1 |

Let's see an example

```bash
curl -X GET \
-H "X-TwinPush-REST-API-Token: ${REST_API_TOKEN}" \
-H "Content-Type: application/json" \
https://{{subdomain}}.twinpush.com/api/{{version}}/apps/1a2b3c4d5f/devices?page=1&amp;per_page=2
```

The response will be:

```javascript
{
  "offset": 0,
  "total_pages": 2,
  "total_entries": 4,
  "per_page": 2,
  "current_page": 1,
  "objects": [
    {
      "id": "2b3c4d5f6g",
      "alias_device": "techie4",
      "created_at": "2013-07-30 20:16:55 +0000",
      "updated_at": "2013-08-28 14:20:35 +0000",
      "last_registered_at": "2013-07-30 20:16:55 +0000",
      "app_id": "1a2b3c4d5f",
      "type": "Device"
    },
    {
      "id": "3c4d5f6g7h",
      "alias_device": "techie4",
      "created_at": "2013-07-30 20:16:55 +0000",
      "updated_at": "2013-08-28 14:20:35 +0000",
      "last_registered_at": "2013-07-30 20:16:55 +0000",
      "app_id": "1a2b3c4d5f",
      "type": "Device"
    }
  ],
  "references": [] 
}
```

In some cases, when a page without results is requested the answer will be the error NotFound, with the HTTP code 404.

**Note:** For clarity, the pagination options will be omitted in the rest of the documentation.

## HTTP Status Codes

For each request you make to the this API, we will return an HTTP status code. Following convention, the following status codes can be returned:

* <span class="label label-success">200</span> Success. The object was found, created, updated or deleted successfully.

* <span class="label label-warning">403</span> Forbidden. Check the error type for the reason.

* <span class="label label-warning">404</span> The object you're looking for doesn't exist.

* <span class="label label-warning">402</span> Not authorized to view this object.

* <span class="label label-warning">406</span> Not Acceptable (invalid format). You're probably sending wrong JSON or you need to specify the HTTP headers correctly.

* <span class="label label-warning">422</span> Unprocessable entity. Some of the given parameters is incorrect.

* <span class="label label-important">500</span> Server Error (hopefully not!). This means our server has some sort of problem while processing the request.

# Common error messages

Use `errors.type` to handle errors in your integration. The `errors.message` field gives more detail. For example, when a valid API key has permission for the operation but the source IP is blocked, TwinPush returns HTTP 403 with a body like this one.

```json
{
  "errors": {
    "type": "SourceIpNotAllowed",
    "message": "The source IP address 198.51.100.27 is not allowed for this API key."
  }
}
```

The address in the message is the source IP TwinPush sees. If your integration connects through a proxy or NAT gateway, check its outbound IP. Check the key’s IP filter and, for server keys, the team’s server-key IP filter. Each enabled filter must allow the address.

The possible errors returned by the API Web Services are listed below:

| Code 	| Error Type             	| Description
|------	|------------------------	|---------------------------------------------------------
| 403 | InvalidToken | The API key is invalid for this application or lacks permission for this operation.
| 403 | SourceIpNotAllowed | The source IP is blocked by the IP filter on the key or, for a server key, its team.
| 404  	| AppNotFound            	| Application not found for given application_id
| 404  	| DeviceNotFound         	| Device not found for given device_id
| 404  	| NotificationNotFound   	| Notification not found for given notification_id
| 404  	| DeliveryNotFound       	| Delivery not found for given notification and device
| 422  	| NotificationNotCreated 	| Some of the parameters given when trying to create a notification is not valid
| 422  	| DeviceNotCreated       	| Some of the parameters given when trying to register a device is not valid
| 422  	| DeviceNotUpdated       	| Some of the parameters given when trying to update a device info is not valid
| 422  	| InvalidProperty        	| The type or the value given when trying to assign a device property is not valid

Both authentication headers return the same errors for notification creation and deletion. Clients that previously handled `InvalidCreatorToken` should handle `InvalidToken` for credential or permission errors and `SourceIpNotAllowed` for IP restrictions.
