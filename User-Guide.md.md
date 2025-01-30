# User Guide

## Permissions
Before using the module, you must request the necessary permissions.

### Use Permissions Hook
```ts
import { usePermissions } from "expo-googlenearby-connection";

const [permission, requestPermission, getPermission] = usePermissions();

const handlePermissions = async () => {
    const requestResult = await requestPermission();
    
    if(requestResult.status == "granted")
        console.log("Permissions granted")
}
```

## Advertising
To make a device discoverable, start advertising.

### Start Advertising
```ts
import { startAdvertisingName, startAdvertisingInfo, AdvertisingOptions } from "expo-googlenearby-connection";

const advertisingOptions: AdvertisingOptions = {
    strategy: "P2P_CLUSTER",
    connectionType: ConnectionType.BALANCED,
    lowPowerMode: false,
};

startAdvertisingName("MyDevice", "com.example.service", advertisingOptions);

// or

startAdvertisingInfo(new Uint8Array([1, 2, 3]), "com.example.service", advertisingOptions);
```

## Discovering Devices
To find nearby devices:

```ts
import { startDiscovering, stopDiscovering, DiscoveringOptions } from "expo-googlenearby-connection";

const discoveringOptions: DiscoveringOptions = { strategy: "P2P_CLUSTER" };

startDiscovering("com.example.service", discoveringOptions);
// Call stopDiscovering() when you no longer need to search, ideally when you discovered all the endpoints you need
```

## Managing Connections
### Request Connection
```ts
import { requestConnectionName, ConnectionOptions } from "expo-googlenearby-connection";

const connectionOptions: ConnectionOptions = {
    connectionType: ConnectionType.BALANCED,
    lowPowerMode: false,
};

requestConnectionName("DeviceA", "endpoint123", connectionOptions);
```

### Accept or Reject Connection
```ts
import { acceptConnection, rejectConnection } from "expo-googlenearby-connection";

acceptConnection("endpoint123");
// or
rejectConnection("endpoint123");
```

### Disconnect from an Endpoint
```ts
import { disconnectFromEndpoint } from "expo-googlenearby-connection";

disconnectFromEndpoint("endpoint123");
```

## Sending and Receiving Data
### Sending Data
```ts
import { newPayloadBytes, sendPayloadToEndpoint } from "expo-googlenearby-connection";

const payloadId = newPayloadBytes(new Uint8Array([1, 2, 3]));
sendPayloadToEndpoint("endpoint123", payloadId);
```

### Managing Payloads
```ts
import { getPayloadInfo, removePayload } from "expo-googlenearby-connection";

const payloadInfo = getPayloadInfo("payloadId");
removePayload("payloadId");
```

## Stream Management
### Writing to Stream
```ts
import { writeStreamByte } from "expo-googlenearby-connection";

writeStreamByte("payloadId", 255);
```

### Reading from Stream
```ts
import { readStreamByte } from "expo-googlenearby-connection";

const byte = await readStreamByte("payloadId");
console.log(byte);
```

## Next Steps
For more details, check the [API Reference](./API-Reference.md).

