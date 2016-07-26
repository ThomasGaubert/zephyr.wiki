**API Version:** 1

***

Zephyr's WebSocket API provides a means of communicating with Zephyr. Check out the [REST API](https://github.com/ThomasGaubert/zephyr/wiki/REST-API) if you're looking to only show notifications through Zephyr.

Zephyr uses [Socket.IO](http://socket.io) to communicate over WebSockets. It's recommended that you use one of Socket.IO's libraries to get up and running as fast as possible.

Requests are made over port `3753` on `localhost` or the IP address reported in the main Zephyr window.

## Events

Zephyr's components are broken up into Socket.IO events (the name of the event is denoted in parentheses). Each event may have several payload types, as outlined below.

Payload types may have different behavior depending if the payload is being sent to or received from the server.

### Version (version)

#### Version info

>Payload type: [version](https://github.com/ThomasGaubert/zephyr/wiki/Payloads#version-version)

Used to transmit version information.

##### Sending
Sending this payload to the server will result in the server logging your client's version info and replying with the server's version information.

```
metadata: {
    version: 1,
    type: 'version',
    from: 'client',
    to: ''
},
payload: {
    name: 'Zephyr Client',
    version: '1.0.0',
    versionCode: 1,
    versions: [
        {
            name: 'custom-version',
            value: 2
        }
    ]
}
```

##### Receiving
The server will send this payload after a version payload is received by the server from your client.

```
metadata: {
    version: 1,
    type: 'version',
    from: 'server',
    to: 'client'
},
payload: {
    name: 'Zephyr Server',
    version: '1.0.0',
    versionCode: 1,
    versions: [
        {
            name: 'platform',
            value: process.platform
        },
        {
            name: 'node',
            value: process.version
        }
    ]
}
```
