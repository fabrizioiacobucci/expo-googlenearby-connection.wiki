# API Reference

## Functions
### Permissions
#### `requestPermissionsAsync()`
Requests necessary permissions for Nearby Connections.
```typescript
const response = await requestPermissionsAsync();
```
Returns: `Promise<PermissionResponse>`

#### `getPermissionsAsync()`
Retrieves the current permission status.
```typescript
const response = await getPermissionsAsync();
```
Returns: `Promise<PermissionResponse>`

#### `usePermissions()`
Hook to request and check permissions status.
```typescript
const [status, askPermission, getPermission] = usePermissions()
```

### Advertising
#### `startAdvertisingName(endpointName: string, serviceId: string, advertisingOptions: AdvertisingOptions)`
Starts advertising with a specified name.
```typescript
startAdvertisingName("DeviceA", "com.example.service", advertisingOptions);
```

#### `startAdvertisingInfo(endpointInfo: UInt8Array, serviceId: string, advertisingOptions: AdvertisingOptions)`
Starts advertising with endpoint info as a byte array.
```typescript
startAdvertisingInfo(new Uint8Array([1, 2, 3]), "com.example.service", advertisingOptions);
```

#### `stopAdvertising()`
Stops advertising the device.
```typescript
stopAdvertising();
```

### Discovery
#### `startDiscovering(serviceId: string, discoveringOptions: DiscoveringOptions)`
Starts discovering nearby devices.
```typescript
startDiscovering("com.example.service", discoveringOptions);
```

#### `stopDiscovering()`
Stops discovering nearby devices.
```typescript
stopDiscovering();
```

### Connection Management
#### `requestConnectionName(endpointName: string, endpointId: string, connectionOptions?: ConnectionOptions)`
Requests a connection using an endpoint name.
```typescript
requestConnectionName("DeviceA", "endpoint123", connectionOptions);
```

#### `requestConnectionInfo(endpointInfo: UInt8Array, endpointId: string, connectionOptions?: ConnectionOptions)`
Requests a connection using endpoint info.
```typescript
requestConnectionInfo(new Uint8Array([1, 2, 3]), "endpoint123", connectionOptions);
```

#### `acceptConnection(endpointId: string)`
Accepts an incoming connection request.
```typescript
acceptConnection("endpoint123");
```

#### `rejectConnection(endpointId: string)`
Rejects an incoming connection request.
```typescript
rejectConnection("endpoint123");
```

#### `disconnectFromEndpoint(endpointId: string)`
Disconnects from a specific endpoint.
```typescript
disconnectFromEndpoint("endpoint123");
```

#### `stopAllEndpoints()`
Stops all active connections.
```typescript
stopAllEndpoints();
```

### Data Transfer
#### `newPayloadBytes(data: UInt8Array)`
Creates a new payload from a byte array.
```typescript
const payloadId = newPayloadBytes(new Uint8Array([1, 2, 3]));
```
Returns: `string`

#### `newPayloadFile(data: string, isSensitive?: boolean, fileName?: string, parentFolder?: string)`
Creates a new payload from a file.
```typescript
const payloadId = newPayloadFile("filePath", true, "file.txt", "documents");
```
Returns: `string | null`

#### `newPayloadStream(size?: number)`
Creates a new stream payload.
```typescript
const payloadId = newPayloadStream(2048);
```
Returns: `string | null`

#### `sendPayloadToEndpoint(endpointId: string, payloadId: string)`
Sends a payload to a single endpoint.
```typescript
sendPayloadToEndpoint("endpoint123", payloadId);
```

#### `sendPayloadToEndpoints(endpointIds: string[], payloadId: string)`
Sends a payload to multiple endpoints.
```typescript
sendPayloadToEndpoints(["endpoint123", "endpoint456"], payloadId);
```

### Payload Management
#### `getPayloadInfo(payloadId: string)`
Retrieves details about a payload.
```typescript
const info = getPayloadInfo(payloadId);
```
Returns: `PayloadInfo`

#### `getPayloadInfoList()`
Gets a list of info of active payloads.
```typescript
const payloadsInfo = getPayloadInfoList();
```
Returns: `PayloadInfo[]`

#### `getPayloadList()`
Gets a list of active payloads.
```typescript
const payloads = getPayloadList();
```
Returns: `string[]`

#### `payloadExists(payloadId: string)`
Check if a payload exists.
```typescript
const payloadExist = payloadExists(payloadId);
```
Returns: `boolean`

#### `setPayloadProperty(payloadId: string, name: PayloadProperty, value: string)`
Set a specific property value to a payload (mostly on file payloads).
```typescript
setPayloadProperty(payloadId, "fileName", "test.jpg");
```

#### `removePayload(payloadId: string)`
Removes a payload by ID.
```typescript
removePayload(payloadId);
```

#### `removePayloadAll()`
Removes all stored payloads.
```typescript
removePayloadAll();
```

#### `cancelPayload(payloadId: string)`
Cancels a payload with a given ID.
```typescript
cancelPayload(payloadId);
```

### Stream Management
#### `writeStreamByte(payloadId: string, byte: number)`
Writes a byte to a stream.
```typescript
writeStreamByte(payloadId, 255);
```

#### `writeStreamByteArray(payloadId: string, byteArray: UInt8Array, offset: number, length: number = byteArray.length)`
Writes a byte array to a stream.
```typescript
writeStreamByteArray(payloadId, [255, 123, 22], 0);
```

#### `readStreamByte(payloadId: string)`
Reads a byte from a stream.
```typescript
const byte = await readStreamByte(payloadId);
```
Returns: `Promise<number>`

#### `readStreamByteArray(payloadId: string, offset: number, length: number)`
Reads a byte array from a stream.
```typescript
const bytes = await readStreamByteArray(payloadId, 0, 1024);
```
Returns: `Promise<UInt8Array>`

#### `availableStream(payloadId: string)`
Gets the number of bytes available in the stream for a given payload ID.
```typescript
const available = await availableStream(payloadId);
```
Returns: `Promise<number>`

#### `markStream(payloadId: string, readLimit: number)`
Marks the current position in the stream for a given payload ID.
```typescript
markStream(payloadId, 100);
```

#### `flushStream(payloadId: string)`
Flushes a stream buffer.
```typescript
flushStream(payloadId);
```

#### `isMarkSupportedStream(payloadId: string)`
Checks if mark and reset are supported in the stream for a given payload ID.
```typescript
if(isMarkSupportedStream(payloadId)) {
    ...
}
```
#### `resetStream(payloadId: string)`
Resets the stream to the most recent mark for a given payload ID.
```typescript
resetStream(payloadId);
```

#### `skipStream(payloadId: string, amount: number)`
Skips a number of bytes in a stream.
```typescript
const skipped = await skipStream(payloadId, 10);
```
Returns: `Promise<number>`

## Types

### Enums

#### `BandwidthQuality`
Represents the quality of the available bandwidth.
```typescript
enum BandwidthQuality {
    UNKNOWN = 0,
    LOW = 1,
    MEDIUM = 2,
    HIGH = 3,
}
```

#### `ConnectionType`
Defines the type of connection.
```typescript
enum ConnectionType {
    BALANCED = 0,
    DISRUPTIVE = 1,
    NON_DISRUPTIVE = 2,
}
```

#### `PayloadType`
Defines the type of payload being transferred.
```typescript
enum PayloadType {
    BYTES = 1,
    FILE = 2,
    STREAM = 3,
}
```

#### `PayloadTransferUpdateStatus`
Represents the status of a payload transfer.
```typescript
enum PayloadTransferUpdateStatus {
    SUCCESS = 1,
    FAILURE = 2,
    IN_PROGRESS = 3,
    CANCELED = 4,
}
```

#### `PayloadProperty`
Properties associated with a payload.
```typescript
enum PayloadProperty {
    OFFSET = "OFFSET",
    FILENAME = "FILENAME",
    PARENTFOLDER = "PARENTFOLDER",
    SENSITIVE = "SENSITIVE",
}
```

#### `Strategy`
Defines the connection strategy.
```typescript
type Strategy = "P2P_CLUSTER" | "P2P_POINT_TO_POINT" | "P2P_STAR";
```

#### `PayloadInfo`
Contains information about a payload.
```typescript
type PayloadInfo = {
    id: string;
    type: PayloadType;
    offset: number;
    uri?: string;
    size?: number;
    bytes?: Uint8Array;
};
```

#### `ConnectionOptions`
Options for managing a connection.
```typescript
type ConnectionOptions = {
    connectionType: ConnectionType;
    lowPowerMode: boolean;
};
```

#### `AdvertisingOptions`
Options for advertising a device.
```typescript
type AdvertisingOptions = ConnectionOptions & DiscoveringOptions;
```

#### `DiscoveringOptions`
Options for discovering nearby devices.
```typescript
type DiscoveringOptions = {
    strategy: Strategy;
};
```

### Events

#### `EndpointEvent`
Represents a generic endpoint event.
```typescript
type EndpointEvent = {
    endpointId: string;
};
```

#### `EndpointFound`
Emitted when an endpoint is discovered.
```typescript
type EndpointFound = EndpointEvent & {
    endpointInfo: Uint8Array;
    serviceId: string;
};
```

#### `ConnectionInitiated`
Represents the initial connection handshake.
```typescript
type ConnectionInitiated = {
    endpointId: string;
    authenticationDigits: string;
    authenticationStatus: number;
    endpointInfo: Uint8Array;
    endpointName: string;
    rawAuthenticationToken: Uint8Array;
    isIncomingConnection: boolean;
};
```

#### `ConnectionResult`
Contains the result of a connection attempt.
```typescript
type ConnectionResult = {
    endpointId: string;
    status: string;
};
```

#### `BandwidthChanged`
Event triggered when bandwidth quality changes.
```typescript
type BandwidthChanged = {
    endpointId: string;
    quality: BandwidthQuality;
};
```

#### `PayloadEvent`
Represents a payload event.
```typescript
type PayloadEvent = {
    payloadId: string;
};
```

#### `Exception`
Contains information about an error.
```typescript
type Exception = {
    error: string;
    stackTrace: string;
    data: string;
};
```

#### `PayloadReceivedInfo`
Details about a received payload.
```typescript
type PayloadReceivedInfo = null | {
    endpointId: string;
    payloadId: string;
    type: PayloadType;
    data: Uint8Array | string;
};
```

#### `PayloadTransferUpdate`
Represents an update on a payload transfer.
```typescript
type PayloadTransferUpdate = {
    payloadId: string;
    status: PayloadTransferUpdateStatus;
    bytesTransferred: number;
    totalBytes: number;
};
```

#### `PayloadSend`
Represents the sending of a payload.
```typescript
type PayloadSend = {
    endpointIds: string[] | string;
    payloadId: string;
};
```

## Events

### How to use them
Import the default export from the module and register a listener.
```typescript
import Nearby from 'expo-googlenearby-connection'

Nearby.addListener("EndpointFound", (event) => {
    console.log("Endpoint found, Id: " + event.endpointId)
    console.log("Endpoint found, service Id: " + event.serviceId)
});
```

### Endpoint Events

#### `EndpointFound`
Called when an endpoint is found.

```typescript
EndpointFound(event: EndpointFound): void;
```

#### `EndpointLost`
Called when an endpoint is lost.

```typescript
EndpointLost(event: EndpointEvent): void;
```

### Advertising and Discovering Events

#### `AdvertisingStarted`
Called when advertising starts.

```typescript
AdvertisingStarted(): void;
```

#### `DiscoveringStarted`
Called when discovering starts.

```typescript
DiscoveringStarted(): void;
```

#### `AdvertisingStopped`
Called when advertising stops.

```typescript
AdvertisingStopped(): void;
```

#### `DiscoveringStopped`
Called when discovering stops.

```typescript
DiscoveringStopped(): void;
```

#### `AdvertisingFailed`
Called when advertising fails.

```typescript
AdvertisingFailed(event: Exception): void;
```

#### `DiscoveringFailed`
Called when discovering fails.

```typescript
DiscoveringFailed(event: Exception): void;
```

### Connection Events

#### `BandwidthChanged`
Called when the bandwidth quality changes.

```typescript
BandwidthChanged(event: BandwidthChanged): void;
```

#### `ConnectionRequested`
Called when a connection is requested.

```typescript
ConnectionRequested(event: EndpointEvent): void;
```

#### `ConnectionRequestFailed`
Called when a connection request fails.

```typescript
ConnectionRequestFailed(event: Exception): void;
```

#### `ConnectionAccepted`
Called when a connection is accepted.

```typescript
ConnectionAccepted(event: EndpointEvent): void;
```

#### `ConnectionAcceptFailed`
Called when a connection acceptance fails.

```typescript
ConnectionAcceptFailed(event: Exception): void;
```

#### `ConnectionRejected`
Called when a connection is rejected.

```typescript
ConnectionRejected(event: EndpointEvent): void;
```

#### `ConnectionRejectFailed`
Called when a connection rejection fails.

```typescript
ConnectionRejectFailed(event: Exception): void;
```

#### `ConnectionInitiated`
Called when a connection is initiated.

```typescript
ConnectionInitiated(event: ConnectionInitiated): void;
```

#### `ConnectionResult`
Called when a connection result is received.

```typescript
ConnectionResult(event: ConnectionResult): void;
```

#### `DisconnectFromEndpoint`
Called when disconnected from an endpoint.

```typescript
DisconnectFromEndpoint(event: EndpointEvent): void;
```

#### `EndpointDisconnection`
Called when an endpoint is disconnected.

```typescript
EndpointDisconnection(event: EndpointEvent): void;
```

#### `StopAllEndpoints`
Called when all endpoints are stopped.

```typescript
StopAllEndpoints(): void;
```

### Payload Events

#### `PayloadReceived`
Called when a payload is received.

```typescript
PayloadReceived(event: PayloadReceivedInfo): void;
```

#### `PayloadTransferUpdate`
Called when there is an update on the payload transfer.

```typescript
PayloadTransferUpdate(event: PayloadTransferUpdate): void;
```

#### `PayloadSend`
Called when a payload is sent.

```typescript
PayloadSend(event: PayloadSend): void;
```

#### `PayloadSendFailed`
Called when a payload send fails.

```typescript
PayloadSendFailed(event: Exception): void;
```

#### `PayloadRemoved`
Called when a payload is removed.

```typescript
PayloadRemoved(event: PayloadEvent): void;
```

#### `PayloadRemovedAll`
Called when all payloads are removed.

```typescript
PayloadRemovedAll(): void;
```

#### `PayloadRemoveFailed`
Called when a payload removal fails.

```typescript
PayloadRemoveFailed(event: Exception): void;
```

#### `PayloadCanceled`
Called when a payload is canceled.

```typescript
PayloadCanceled(event: PayloadEvent): void;
```

#### `PayloadCancelFailed`
Called when a payload cancellation fails.

```typescript
PayloadCancelFailed(event: Exception): void;
```

#### `PayloadNotFound`
Called when a payload is not found.

```typescript
PayloadNotFound(event: Exception): void;
```

#### `PayloadInvalidArguments`
Called when invalid arguments have been passed.

```typescript
PayloadInvalidArguments(event: Exception): void;
```

#### `PayloadIOException`
Called when an IOException occurs.

```typescript
PayloadIOException(event: Exception): void;
```

#### `PayloadException`
Called when a generic Exception occurs.

```typescript
PayloadException(event: Exception): void;
```

### Location Events

#### `LocationRequestApproved`
Called when the location request is approved.

```typescript
LocationRequestApproved(): void;
```

#### `LocationRequestDenied`
Called when the location request is denied.

```typescript
LocationRequestDenied(): void;
```

#### `LocationRequestUnknown`
Called when the location request status is unknown.

```typescript
LocationRequestUnknown(): void;
```

#### `LocationPromptAccepted`
Called when the location prompt is accepted.

```typescript
LocationPromptAccepted(): void;
```

#### `LocationPromptRejected`
Called when the location prompt is rejected.

```typescript
LocationPromptRejected(): void;
```

### Other Events

#### `InvalidStrategy`
Called when an invalid strategy has been passed.

```typescript
InvalidStrategy(event: Exception): void;
```

### Next Steps
For usage examples, refer to the [User Guide](./User-Guide.md).