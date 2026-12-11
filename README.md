# Node-RED Meshtastic messages node

This node allows sending and receiving packets to a Meshtastic mesh network thru a device connected via HTTP(S), TCP or serial. It is based on [Meshtastic Web](https://github.com/meshtastic/web) library.

## Features
- Send and receive text messages to/from any device in the mesh
- Supervise/monitor device status
- Subscribe and receive all types of events supported by [Meshtastic Web](https://github.com/meshtastic/web) (examples: Atak, Position, Range Test, Map Report, Store and Forward, etc...)
- Send packets to any Meshtastic APP (port num)
- Plug and Play: no additional servers, no containers, no CLI, no binary files
- Indirect support to MQTT via uplink/downlink channels
- Supported connection modes: HTTP, HTTPS (TLS), TCP and Serial
- Can connect to multiple Meshtastic devices simultaneously
- Automatically reconnects (capped exponential backoff, retries forever) if the connection drops for any reason, on every connection mode

## Limitations
- Connect directly to MQTT server: this is not supported by [Meshtastic Web](https://github.com/meshtastic/web)
- Connect to a device via Bluetooth: Not supported by [Meshtastic Web](https://github.com/meshtastic/web)

## Automatic installation (recommended)

From Node-RED palette manager, search for the package `@danpeig/node-red-meshtastic-msg` in the community library or NPM.

## Manual installation

1. Place the project files inside a folder called `node-red-meshtastic-msg` inside the Node-RED base directory (where the `settings.js` file is located)
2. Run `npm install ./node-red-meshtastic-msg`

To uninstall, run `npm remove @danpeig/node-red-meshtastic-msg` from the same base directory.

## Known issues and troubleshooting

- **Device is connecting and can send messages but not receive**: This is on the device end, probably overload.
    - Try increasing the fetch interval
    - Connect directly to the IP address instead of hostname
    - Double check if the there are no other clients connected to it (phone app, CLI)
    - Disable TLS
    - Disble MQTT
    - Disable any other features that can take processor time or RAM: GPS, bluetooth, displays, modules, etc...
    - Connect using the serial port
- **Device effectively sends the message to the mesh but later it reports it failed to send**: The same problem as the previous issue. Device is not providing a full response when asked for.
    - If this happens on every single send, check whether the device's firmware was built with its HTTP API included at all. Official ESP32/TBEAM release builds from [meshtastic/firmware](https://github.com/meshtastic/firmware) set `MESHTASTIC_EXCLUDE_WEBSERVER=1` and strip the HTTP API (`/api/v1/toradio`, port 80) out of the compiled binary entirely — the device's native TCP API (port 4403) stays available either way. A plain `curl http://<device-ip>/` (connection refused) versus a raw TCP probe on port 4403 (connects fine) tells them apart. If the HTTP port is gone, switch this node's connection mode to `tcp` instead of rebuilding firmware.
- **`tcp` mode used to disconnect after exactly 60 seconds of mesh silence**: `@meshtastic/transport-node` applies `node:net`'s socket idle-timeout (default 60000ms) to the connection. On a quiet mesh with no incoming/outgoing traffic for 60s, the socket was torn down even though the link was perfectly healthy. Fixed by passing `timeout: 0` to `TransportNode.create()`, which disables the idle-timeout entirely.
- **Connection drops are no longer permanent**: previously, once any connection mode disconnected for any reason (device reboot, network blip, USB replug), every node was silently stuck forever — there was no reconnect logic at all. The device node now watches its own connection status and reconnects automatically with capped exponential backoff (starts at 1s, doubles up to a 30s cap, retries indefinitely).
- **Node-RED crashing after an update**: This can happen if the update alters the structure of the device configuration node. Find the connection node in your `flows.json` and delete it. After restarting Node-RED you will be able to create a new device configuration node.
- **Node-RED error message `TypeError: fetch failed`**: The host name or IP address cannot be reached from Node-RED server. This is caused by network connectivity problems. There is a Node test script in this project folder to help diagnosing the problem: [test_connection.mjs](test_connection.mjs).
- **Permission to access serial devices**: The linux user running Node-RED must be part of the dialout group `sudo usermod -a -G dialout USER_NAME`
- **Dead status**: If something goes seriously wrong with Mesthastic Web like hardware problems (serial connection) or unhandled exceptions, the nodes will enter *dead mode* and will stop working until the flow is reset. This should keep Node-RED running and your other flows safe. Unhandled crashes from other flows that have nothing to do with this library can also trigger the *dead status*.

## Examples

An example flow with the acceptable input message formats can be found in the `examples` sub-directory.

![Example flow](resources/flow_example.png "Example flow")

## BONUS for developers - Meshtastic Web fundamentals boilerplate

The [fundamentals_meshtastic_web.mjs](fundamentals_meshtastic_web.mjs) illustrates how to use [Meshtastic Web](https://github.com/meshtastic/web) library from plain NodeJS Javascript (No TypeScript, no React, no compilation, no nothing).

## License

This node was created by [Daniel BP](http://www.danbp.org) and is available under the MIT license.

## Version history
- **4.2 (11/12/2026)**
	- Added: Keep serial connections alive. Credits to @Xernito
 	- Fixed: Call configure after connecting in persistent mode. Credits to @Xernito
- **4.1 (19/11/2026)**
    - "On demand" connection policy. Credits to [@PabloVitasso ](https://github.com/PabloVitasso)
- **4.0 (09/10/2026)**
    - Added `tcp` connection mode (`@meshtastic/transport-node`), for devices whose firmware build excludes the HTTP API (see Known issues)
    - Fixed `tcp` mode silently disconnecting after 60s of mesh inactivity (idle-socket timeout, see Known issues)
    - Added automatic reconnection with capped exponential backoff, for all connection modes, on any disconnect
    - Fixed a status-display bug where a "disconnected" status would immediately be overwritten by "connecting" (missing `break` in the status switch)
    - Internal: de-duplicated the per-node connection/crash wiring shared by all six node types into two small helpers (`onDeviceReady`, `onSendInput`)
    - Credits to [@PabloVitasso ](https://github.com/PabloVitasso)
- **3.4 (14/04/2026)**
    - Bug fix: force exact version of dependencies to prevent breaking
- **3.3 (20/03/2026)**
    - Bug fix: installation errors on Node 22 caused by outdated `import-sync` dependencies
- **3.2 (14/11/2025)**
    - New "dead status" to prevent Node-RED from crashing due to unhandled bugs and failures in the Meshtastic Web stack and its underlying libraries.
- **3.1 (11/11/2025)**
    - Trace and error messages now use Node-RED implementation (trace messages require special configuration in Node-RED `settings.js`)
    - Added status indicators for all nodes
    - Improved the status node with textual output and extra status levels
    - Updated example: error catch and status node
    - Bug fix: all errors should be handled by the nodes preventing Node-RED crashes
    - Improved Mesthastic Web fundamentals boilerplate
- **3.0 (06/11/2025)**
    - [Meshtastic Web](https://github.com/meshtastic/web) library version **2.6.7**
    - Tested/validated with the following versions of the device firmware: **2.6.11**
    - Added support for serial connections
    - Fixed connection issues when more than one Meshtastic device is used at the same time
    - Renamed and updated the Meshtastic Web fundamentals example, `fundamentals_meshtastic_web.mjs` (bonus for developers)
    - Updated README and instructions
- **2.0 (02/11/2025)**
    - Migrated from the deprecated Meshtastic.js to the all new [Meshtastic Web](https://github.com/meshtastic/web) library
    - [Meshtastic Web](https://github.com/meshtastic/web) library version **2.6.7**
    - New log level setting in the device connection configuration
    - Custom `.npmrc`is no longer required
    - Tested/validated with the following versions of the device firmware: **2.6.11**
    - Renamed example file
    - Improved error handling and debug messages
    - Improved the `experiments_meshtastic.js`
    - Handlers for the following events: `onAtakPacket, onDeviceMetadataPacket, onCannedMessageModulePacket, onAudioPacket,  onAtakPluginPacket, onAtakForwarderPacket,  onClientNotificationPacket`
    - Updated the instructions
- **1.7 (18/05/2025)**
    - Updated `@meshtastic/js` version to **2.6.0-0**: this should fix some loop and HTTP connection errors.
	- Updated README.md based on user frequent questions.
    - Tested/validated with the following versions of the device firmware: **2.5.18** and **2.6.4**.
	- Tested/validated with the following version of Node-RED: 4.0.9 (docker)
- **1.6 (27/01/2025)**
    - Updated `@meshtastic/js` version to **2.5.9-3**: this should fix some loop and HTTP connection errors.
	- Updated README.md based on user frequent questions.
    - Tested/validated with the following version of the device firmware: **2.5.18.9**.
	- Tested/validated with the following version of Node-RED: 4.0.8 (docker)
- **1.5 (13/11/2024)**
    - Updated `@meshtastic/js` version to **2.5.9-2**. This should fix protobuf decoding errors with the latest device firmware.
    - Tested/validated with the following version of the device firmware: **2.5.11**.
- **1.4 (21/09/2024)**
    - Updated dependency versions
- **1.3 (30/07/2024)**
    - Added Meshtastic.js log node
- **1.2 (29/07/2024)**
    - Improved documentation
    - Meshtastic visual identity
    - Improved NPM descriptions 
- **1.1 (28/07/2024)**
    - Fixed path to the Meshtastic library when installed from NPM
- **1.0 (28/07/2024)**
    - Initial release     

----
# Node reference guide

This information can also be found in the specific node help pages, directly from Node-RED interface.

## Send text node
Send a text message to the mesh connected device

### Input
- `msg.payload` (string) :  the text message to be sent to the network
- `[msg.channel]` (integer):  the Meshtastic channel number. Defaults to *0* (primary)
- `[msg.destination]` (integer):  the destination node number, *broadcast* or *self*. Defaults *broadcast*
- `[msg.wantAck]` (boolean):  if the receiving devices should acknowldege receipt. Defaults to *true*

[] = optional fields

## Receive text node
Receive a text message from the mesh connected device

### Outputs
- `msg` (json) : object with all package properties
- `msg.payload` (string): text content of the message 

## Receive status node

Receive the status code and connection status of the Meshtastic device

### Outputs
- `msg` (json): object with all status data
- `msg.payload`(integer): status code of the device
- `msg.text` (text): status label

### Status codes
- 0: idle
- 1: restarting
- 2: disconnected
- 3: connecting
- 4: reconnecting
- 5: connected
- 6: configuring
- 7: configured
- 8: error

## Receive event node
This node will watch for the defined event and output the payload received.
Typically, the output should be a JSON field but there are some events that report numbers or simple strings. Events are defined in the [eventSystem.ts](https://github.com/meshtastic/web/blob/main/packages/core/src/utils/eventSystem.ts) file from Meshtastic Web.

### Settings
- `event` (string): select the event to monitor/watch

### Outputs
- `msg` (json): data from the event

## Send packet node
Send a packet to the mesh connected device.
Input packet can be either in the string format (*msg.payload*) or Uint8Array (*msg.byteData*) format.

### Input

- `msg.payload` (string): Will be converted to Uint8Array and used if *byteData* field is not set
- `[msg.byteData]` (json) : Data properly encoded as Uint8Array. If set, will be used instead of *payload*. Example *[72, 101, 108, 108, 111, 32, 119, 111, 114, 108, 100, 33]*
- `[msg.portNum]` (integer): Application number. Defaults to *1* (text messsage app).
- `[msg.destination]` (integer string): Destination node number, *broadcast* or *self*. Detaults to *broadcast*
- `[msg.channel]` (integer): Channel number, defaults to *0* (primary channel)
- `[msg.wantAck]` (boolean):  Confirmation, defaults to *true*
- `[msg.wantResponse]` (boolean): Defaults to *false*
- `[msg.echoResponse]` (boolean): Defaults to *false*
- `[msg.replyId]` (integer): Defaults to *null*
- `[msg.emoji]` (integer): Defaults to *null*

[] = optional fields

## Receive Meshtastic.js log node

Output the log from [Meshtastic Web](https://github.com/meshtastic/web) library. Usefull for debug purposes and connection status info.
The log level can be set in the device configuration node.
**Note:** This is not Node-RED log neither the Lora device log, it the the log of the library that does the bridge between the device and the server.

### Outputs

- `msg` (json) : object with all log message properties
- `msg.payload` (string): text content of the log entry (fields \[0\] and \[1\] concatenated) 

## Device configuration node
This will setup the connection to the Meshtastic node.
The connection protocol can be HTTP, HTTPS or Serial. Bluetooth or MQTT are not supported yet.

### Options
* `Connection mode`: Select the type of the connection. Default is *http*.
* `IP, hostname or device` (string) : IP address, hostname or device of the Meshtastic radio to connect. Examples: *192.168.0.15*, *meshtastic.local*, */dev/ttyUSB0*
* `Fetch interval` (integer): Interval between polling data from the device. Default is *5000ms*.
* `Log level` (integer): Default is *3*. Recommended for production is *5*
* `Connection policy`: *persistent* (default) or *on demand* (stored as `ondemand`). *on demand* needs `tcp` mode; with any other mode the node logs a warning and stays *persistent*.
  * *persistent* opens the connection at startup and keeps it for the whole Node-RED lifetime. It reconnects after every drop.
  * *on demand* opens the connection only when a send node needs it, and closes it after `Idle timeout` with no send in flight. Each open runs the config handshake and waits for it, up to 20 s, before the send: until a client asks for config, the firmware sends it nothing, not even the routing ACK for a sent packet. A failed open fails that send only; there is no retry loop. Sends go out at least 2.5 s apart, in order: the firmware drops a text that comes within 2 s of the previous one (`RATE_LIMIT_EXCEEDED`). Use it when Node-RED only sends. Receive, event, status and log nodes get data only while a connection is open.
  * Why it exists: a Meshtastic radio serves one API client at a time, and a new client closes the old one. A persistent connection keeps the phone app and the CLI off the radio, because it takes the radio back within a second. Firmware 2.7 also closes a TCP session that sends nothing for 15 minutes (`TCP_IDLE_TIMEOUT_MS` in `src/mesh/api/ServerAPI.cpp`), so a send-only persistent connection drops and reconnects every 15 minutes.
* `Idle timeout` (integer, ms): *on demand* only. Default is *30000ms*. Capped at one day.

### Log levels
- 0: everything
- 1: trace
- 2: debug
- 3: info
- 4: warn
- 5: error
- 6: fatal
