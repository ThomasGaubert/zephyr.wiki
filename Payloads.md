## Overview
Payloads are bundles of content that are used throughout the project, including in the REST and WebSocket APIs. Payloads are always represented as JSON objects (though note that payloads may be transmitted as Strings via the APIs). All payloads are made up of the following components:

 * Metadata - information about payload type, version, etc.
 * Payload - information being transferred as part of the payload

## Metadata
Metadata content is consistent between all payload types, ensuring that each component of the system can verify the payload.
```
metadata: {
    version: 1,        // Payload schema version
    type: 'version',   // Payload schema type
    from: 'server',    // Payload origin
    to: 'client'       // Payload destination
}
```
The `version` and `type` fields are determined by the payload's JSON `payload` object following the metadata (described below). The `from` field value is determined by the sender (it should choose a constant ID). The `to` field value is generally less important and is primarily used when responding to another payload (by using the `from` field of that payload). In other cases, it's okay for the `to` field to be an empty String.

## Payload types

### Version
Used to transmit version information.

### Notifications
Used to transmit notification information.

#### Notification
Used to display a new notification.

#### Notification response
Used alert client sending notification if notification was shown successfully.

### Devices
Used to update clients about currently connected devices.

#### Device added
Used to indicate when a device has connected to the server.

#### Clear devices
Used to indicate when a device has disconnected and any lists of currently connected devices need to be rebuilt (using a ping broadcast).

### Broadcast
Broadcasts are used for quick messages intended for all clients.

#### Shutdown
Used to indicate that the server is shutting down.

#### Overlay not running
Used to indicate that the OpenVR overlay isn't running.

#### Ping
Used to request a pong response to see which clients are currently connected to the server.

#### Pong
Used in response to a ping.