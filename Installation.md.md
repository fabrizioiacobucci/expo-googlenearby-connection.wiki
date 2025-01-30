# Installation Guide

## Prerequisites
Before installing, ensure you have the following:
- Node.js installed on your system
- Expo CLI set up
- A compatible mobile device or emulator

## Installation
To install the Expo Google Nearby Connections module, run the following command:

```sh
npm install expo-googlenearby-connection
```

## Importing the Module
Once installed, you can import and use the module in your project:

```ts
import Nearby, { startAdvertisingName, startDiscovering, stopDiscovering } from "expo-googlenearby-connection";

Nearby.addListener("AdvertisingStarted", () => {})

const advertisingOptions: AdvertisingOptions = {
    strategy: "P2P_CLUSTER",
    connectionType: ConnectionType.BALANCED,
    lowPowerMode: false,
};

startAdvertisingName("My name", "Service Id", advertisingOptions)
```

## Module Exports
The module exports the following components:

```javascript
import ExpoGoogleNearbyConnection from "./ExpoGoogleNearbyConnection";
export default ExpoGoogleNearbyConnection;

export * from "./GoogleNearbyConnection";
export * from "./GoogleNearbyConnection.types";
export * from "./GoogleNearbyConnection.events";
```

### Default Export
The default export, `ExpoGoogleNearbyConnection`, includes a class that handles all events related to the Google Nearby Connections API.

## Next Steps
For more details on how to use the module, check out the [User Guide](./User-Guide.md).