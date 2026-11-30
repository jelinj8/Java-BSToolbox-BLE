# BSToolbox-BLE

Cross-platform Bluetooth Low Energy (BLE) client library for Java (Windows + Linux; macOS sidecar
builds too, but isn't verified against real hardware yet - see "Status" below). Effectively a Java
wrapper around [btleplug](https://github.com/deviceplug/btleplug) — all the actual platform-level
BLE work (WinRT/BlueZ/CoreBluetooth) happens there, via the `ble-bridge` Rust sidecar; this library
adds the Java API, the sidecar process/IPC boundary, and a handful of Windows-specific workarounds
for gaps in `btleplug`'s own Windows backend (see "Platform backends" below).

## Why a sidecar process instead of a native binding

Every existing cross-platform Java BLE binding (TinyB, SimpleBLE's Java binding, ...) runs the
native BLE stack **in-process** via JNI. That means a fault on the native side — which BLE stacks
are prone to, especially around pairing/connect — takes the whole JVM down with it. This library
instead drives BLE through a small, separately-built **Rust sidecar process** (`ble-bridge`,
built on [btleplug](https://github.com/deviceplug/btleplug)) and talks to it over newline-delimited
JSON on stdin/stdout. If the sidecar crashes or hangs, that surfaces as a normal
`BleSidecarException` / `DisconnectListener` callback — never a JVM crash.

It also sidesteps SimpleBLE's BUSL-1.1 licensing (commercial use requires a paid license);
`btleplug` is MIT/Apache-2.0.

**Programmatic pairing is implemented on Windows and Linux.** If a peripheral's GATT requires
OS-level bonding (MITM protection, a PIN prompt, etc), call `BlePeripheral.pair(String pin)` right
after `connect()` to pair from this library and auto-supply a known PIN/passkey — no OS system
pairing prompt appears at all. Needed for peripherals that require authenticated bonding just to
expose their GATT service (e.g. Niimbot label printers, MeshCore radios), where popping OS UI isn't
acceptable for an unattended/embedded caller. Most GATT operations don't need this at all (a plain
unencrypted service connects and works fine, unpaired, with no OS interaction) — only call `pair()`
for a peripheral known to require it. Implemented per platform: Windows -
`DeviceInformationPairing.PairAsync` with a custom pairing handler that answers a
`PairingRequested` event with the PIN automatically (`ble-bridge/src/win_gatt.rs`); Linux - BlueZ's
D-Bus `Pair()` method with an agent registered to auto-respond with the PIN
(`ble-bridge/src/linux_pair.rs`). Verified against real PIN-protected/bonding-required peripherals
on both platforms, with actual OS-level bonding confirmed afterward.

**macOS: `pair()` is not supported, and never will be** — CoreBluetooth has no public API for
programmatically supplying a pairing PIN/passkey at all. This is a permanent Apple platform
restriction, not a gap in this library or in `btleplug`. On macOS, `pair()` fails immediately with
a clear error; a peripheral that requires bonding must still be paired manually through the OS's
own Bluetooth settings/system prompt before this library can connect to it, exactly as on every
platform before this feature existed.

**A peripheral that lost its bond** (factory reset, wiped storage) rejects the key the OS still
holds: the link comes up, encryption fails and the OS drops it again, on every attempt. On Windows
and Linux `connect()` recognises that - the device is bonded and a link established during the
connect dropped - and throws `BleBondRejectedException` instead of retrying. Call
`BlePeripheral.unpair()` to drop the stale bond, scan again (BlueZ forgets an unpaired device
entirely) and `pair()` after the next `connect()`.

`BlePeripheral.isBonded()` tells whether the OS already holds a bond for a peripheral (Windows and
Linux, no connect needed) - e.g. to ask the user for a PIN only for a device not paired yet.

## Platform backends

On Linux and macOS, every operation (scan/connect/disconnect/discover/read/write/subscribe) goes
through `btleplug` directly.

On Windows, connect/disconnect go through `btleplug`; discover/read/write/subscribe/unsubscribe
are implemented directly against WinRT in `ble-bridge/src/win_gatt.rs`, bypassing `btleplug`'s
Windows GATT layer entirely. Reason: that layer can leave an abandoned WinRT operation in a state
that blocks every later GATT call on the same device object, with no way out via retries or
timeouts (see [btleplug#325](https://github.com/deviceplug/btleplug/issues/325)). `win_gatt.rs`
avoids this by resolving each service via a dedicated `BluetoothLEDevice` / `GattDeviceService`
pair — cached and reused for every characteristic on that service, since two independent handles
to the same service open at once make Windows reject GATT access outright — and looking up each
characteristic by UUID on demand rather than enumerating the whole GATT profile.

`win_gatt.rs`'s per-characteristic lookups are UUID-scoped (`GetGattServicesForUuidAsync`) rather
than enumerating the whole GATT profile, but Windows apparently needs a broad, unscoped
`GetGattServicesAsync()` to have completed at least once per connection before a scoped query
reliably succeeds - without it, the first `read`/`write`/`subscribe` right after `connect()` can
fail even though the peripheral is genuinely connected and the service really exists (confirmed on
real hardware: `subscribe()` on a MeshCore radio reliably failed a few times in a row immediately
after connecting). `win_gatt.rs` runs that broad discovery once per address automatically (cached,
so it only happens once) before its first scoped query, so callers don't need to call
`discoverServices()` themselves first for this to work correctly.

Scan on Windows is `btleplug`'s own watcher *plus* a second, independent one `win_gatt.rs` runs
alongside it: `btleplug`'s Windows watcher hardcodes `SetAllowExtendedAdvertisements(true)` and
`SetUseCodedPhy(true)`, with no way to disable either via its public API, and at least one real
peripheral has been observed to become entirely invisible to scan once
`AllowExtendedAdvertisements` is enabled - not filtered, never reported at all, even by an
otherwise-identical *unfiltered* scan (filed upstream as
[btleplug#472](https://github.com/deviceplug/btleplug/issues/472), unfixed as of 0.13). The
supplementary watcher skips both settings, applies the same caller-requested service-UUID filter
`btleplug`'s own watcher gets (software-side, same two-step logic `btleplug` 0.13 itself uses), and
reports whatever it sees directly; a device both watchers see is just reported twice, which every
caller already handles (repeated advertisements within one scan behave the same way). `Connect`
gets the matching fix on the other end: if a peripheral was never discovered via either scan
watcher, `get_peripheral` falls back to `Central::add_peripheral()` (new in `btleplug` 0.13,
Windows-supported) to reach it by address anyway. `readRssi()` gets a third, matching fix: the
supplementary watcher also caches the latest RSSI per address it observes, used as a fallback when
`btleplug`'s own value (which needs its own scan to have cached one) is unavailable.

Read `win_gatt.rs`'s module doc comment for the full reasoning on both workarounds before touching
that file.

## Modules

- `ble-bridge/` — the Rust sidecar (`cargo build --release`). Prebuilt binaries for each
  supported OS/arch are bundled into the Java jar's resources at
  `src/main/resources/native/<os>-<arch>/ble-bridge[.exe]`. `src/main.rs` holds the wire protocol
  and the `btleplug`-backed implementation used on every platform; `src/win_gatt.rs` is the
  Windows-only direct-WinRT path described above.
- `src/main/java/cz/bliksoft/javautils/ble/` — the Java client library
  (`cz.bliksoft.java:common-java-utils-ble`).

## Usage

Requires Java 11 or later (needed for the `--remote` CLI client's WebSocket support - see "Remote
BLE adapters" below).

```java
try (BleAdapter adapter = new BleAdapter()) {
    adapter.scan(new ScanFilter(), 5000, (address, name, rssi) ->
        System.out.println(address + " " + name + " rssi=" + rssi));

    BlePeripheral peripheral = adapter.getPeripheral("AA:BB:CC:DD:EE:FF");
    peripheral.setDisconnectListener(reason -> System.out.println("disconnected: " + reason));
    peripheral.connect();

    for (BleService service : peripheral.discoverServices()) {
        System.out.println(service);
    }

    peripheral.subscribe(SERVICE_UUID, RX_CHAR_UUID, (charUuid, value) ->
        System.out.println("notification " + charUuid + " = " + java.util.Arrays.toString(value)));
    peripheral.writeCharacteristic(SERVICE_UUID, TX_CHAR_UUID, someBytes, true);
}
```

### Scanning for devices

Scan for nearby peripherals for a specified timeout. Call `adapter.stopScan()` from within the listener to stop early:

```java
adapter.scan(new ScanFilter(), 5000, (address, name, rssi) -> {
    System.out.println(address + " " + name + " rssi=" + rssi);
    // Optionally stop scanning early when you find what you need
    // adapter.stopScan();
});

// Or with a service UUID filter:
adapter.scan(new ScanFilter().withServiceUuid("1234"), 5000, listener);
```

### Connecting to devices

**Important:** A peripheral must be discovered via `scan()` on the **same** `BleAdapter` instance before you can connect to it.

**Fast reconnection to a known device:** If you previously discovered a device via `scan()` on this adapter (and it's still in range), you can reconnect directly using its address:

```java
// Get handle to a previously discovered device and reconnect
BlePeripheral peripheral = adapter.getPeripheral("AA:BB:CC:DD:EE:FF");
peripheral.connect();
```

**Connect to an unknown device:** Use `BleUtils.findOne()` to scan and connect in one call. This method scans for devices until timeout, then filters results by substring match:

```java
// Find by substring match (scans until timeout)
BleDeviceResult result = BleUtils.findOne(adapter, null, "MyDevice", 10000);

// Or find by partial address match
result = BleUtils.findOne(adapter, null, "AA:BB:CC", 10000);

BlePeripheral peripheral = result.getPeripheral(adapter);
peripheral.connect();
```

For exact match with auto-stop, use `ScanFilter.withAddress()` / `.withName()`:

```java
// Scan stops immediately when an exact address/name match is found (case-insensitive)
List<BleDeviceResult> results = BleUtils.scan(adapter, new ScanFilter().withAddress("AA:BB:CC:DD:EE:FF"), 10000);
// or
List<BleDeviceResult> results = BleUtils.scan(adapter, new ScanFilter().withName("MyDevice"), 10000);
```

**Find by partial match:** For partial address/name matches, use `BleUtils.find()` - this scans for the full duration and filters results:

```java
// Find all devices matching partial address (e.g., first 3 pairs)
List<BleDeviceResult> matches = BleUtils.find(adapter, null, "AA:BB:CC", 10000);
```

**Note:** Each `BleAdapter` has its own independent scan cache. A peripheral must be discovered via `scan()` on a specific adapter instance before you can connect to it using that same adapter's `getPeripheral()`. Scanning on one adapter does not make devices connectable via a different adapter instance.

### Utility class: BleUtils

The `cz.bliksoft.javautils.ble.utils.BleUtils` class provides common BLE operations:

| Method | Description |
|--------|-------------|
| `scan(adapter)` / `scan(adapter, filter)` / `scan(adapter, timeoutMs)` | Scan for peripherals, return unique devices (deduplicates by address, prefers non-null names) |
| `scan(adapter, filter, timeoutMs)` | Scan for peripherals matching `filter`; if `filter` has an exact `withAddress`/`withName` criterion, the scan stops immediately once it's found |
| `find(adapter, filter, searchTerm)` / `find(adapter, filter, searchTerms)` | Search for devices by address or name (case-insensitive substring match); scans until timeout |
| `findOne(adapter, filter, searchTerm)` | Get a single device matching by substring; throws if 0 or multiple matches; scans until timeout |
| `BleDeviceResult.getPeripheral(adapter)` | Get a `BlePeripheral` handle from a scan result |

Example:

```java
// Scan and get all unique devices
List<BleDeviceResult> devices = BleUtils.scan(adapter, 10000);

// Find devices by name or address
List<BleDeviceResult> matches = BleUtils.find(adapter, null, "MyDevice", 10000);

// Get exactly one matching device
BleDeviceResult result = BleUtils.findOne(adapter, null, "ABC123", 5000);
BlePeripheral peripheral = result.getPeripheral(adapter);
```

### Scan filter

`ScanFilter` narrows scan results by service UUID (filtered natively by the sidecar) and/or
by address/name (filtered by the adapter itself, evaluated per advertisement/scan-response
event so a name that only arrives via a scan response is still matched correctly):

```java
ScanFilter filter = new ScanFilter().withServiceUuid("12345678-1234-5678-1234-567890123456");
adapter.scan(filter, 5000, listener);

// Exact match (case-insensitive) - auto-stops the scan as soon as it's found
ScanFilter exact = new ScanFilter().withAddress("AA:BB:CC:DD:EE:FF");
// or: new ScanFilter().withName("MyDevice");

// Substring match (case-insensitive) - collects every match over the full timeout
ScanFilter partial = new ScanFilter().withMatchingAddress("AA:BB:CC");
// or: new ScanFilter().withMatchingName("MyDevice");
```

Combining multiple address/name criteria on one filter matches a device if it satisfies
*any* of them (logical OR); there's no way to require several to hold at once.

### Complete examples

**Fast reconnect to a known device (previously scanned):**
```java
try (BleAdapter adapter = new BleAdapter()) {
    // Fast reconnect - device must have been discovered in a previous scan on this adapter
    BlePeripheral peripheral = adapter.getPeripheral("AA:BB:CC:DD:EE:FF");
    peripheral.setDisconnectListener(reason -> System.out.println("disconnected: " + reason));
    peripheral.connect();
    
    for (BleService service : peripheral.discoverServices()) {
        System.out.println(service);
    }
    
    byte[] value = peripheral.readCharacteristic(SERVICE_UUID, CHARACTERISTIC_UUID);
    peripheral.writeCharacteristic(SERVICE_UUID, CHARACTERISTIC_UUID, new byte[]{0x01}, true);
}
```

**Connect to an unknown device (scan and connect):**
```java
try (BleAdapter adapter = new BleAdapter()) {
    // Find a device by substring match (scan runs until timeout)
    BleDeviceResult result = BleUtils.findOne(adapter, null, "MyDevice", 10000);
    BlePeripheral peripheral = result.getPeripheral(adapter);
    
    peripheral.connect();
    
    // Use the peripheral...
    for (BleService service : peripheral.discoverServices()) {
        System.out.println(service);
    }
}

// Or for exact match with auto-stop:
try (BleAdapter adapter = new BleAdapter()) {
    List<BleDeviceResult> results = BleUtils.scan(adapter, new ScanFilter().withAddress("AA:BB:CC:DD:EE:FF"), 10000);
    if (!results.isEmpty()) {
        BlePeripheral peripheral = results.get(0).getPeripheral(adapter);
        peripheral.connect();
    }
}
```

### Connection-quality / diagnostic API

Beyond the generic GATT surface above, `BleAdapter`/`BlePeripheral` also expose:

```java
adapter.getAdapterState();               // AdapterState.POWERED_ON / POWERED_OFF / UNKNOWN
adapter.setAdapterStateListener(state -> ...); // pushed on every radio power change, no polling
peripheral.getMtu();                     // negotiated ATT MTU in bytes
peripheral.readRssi();                   // current signal strength in dBm
peripheral.getConnectionParameters();    // ConnectionParameters (interval/latency/supervision timeout), or null
peripheral.requestConnectionParameters(ConnectionParameterPreset.THROUGHPUT_OPTIMIZED); // advisory - read
                                          // getConnectionParameters() afterward to see what actually took effect
```

Backed by trait-default `btleplug::api::Peripheral`/`Central` methods that return `NotSupported` on
backends that don't implement them - confirmed working on Windows for all five; other platforms
untested. `readRssi()` on Windows additionally falls back to the supplementary scan watcher's own
RSSI cache (see below) for a peripheral reached only via `add_peripheral()`, since `btleplug`'s own
value depends on its own scan having cached one - which never happens in that case.

## Building the sidecar

`.github/workflows/ble-bridge-build.yml` builds `ble-bridge` for every supported OS/arch
(Windows, Linux x86_64/aarch64/armv7 - e.g. Raspberry Pi, macOS x86_64/aarch64) and uploads a
`ble-bridge-native-resources` artifact laid out ready to drop into `src/main/resources/native/`.
Run it via `workflow_dispatch` or a push touching `ble-bridge/**`.

To build a single target locally instead:

```bash
cd ble-bridge
cargo build --release --target x86_64-pc-windows-msvc
cargo build --release --target x86_64-unknown-linux-gnu
```

Copy the resulting binary into `src/main/resources/native/<os>-<arch>/ble-bridge[.exe]` (e.g.
`native/win-x86_64/ble-bridge.exe`, `native/linux-x86_64/ble-bridge`) before building the Java
jar. `NativeBinaryLoader` resolves that path from the JVM's `os.name`/`os.arch` at runtime.

## Command-line tool

A `Main` class is bundled for ad-hoc device discovery without writing any code. Build it into a
standalone runnable jar (bundles `jackson-databind`; the plain library jar published to Maven is
unaffected):

```bash
mvn package
```

This produces `target/common-java-utils-ble-<version>-standalone.jar` alongside the regular
library jar. Run it (still needs the native `ble-bridge` binary staged as described above):

```bash
# Scan for all nearby devices (10s)
java -jar target/common-java-utils-ble-<version>-standalone.jar

# Scan for devices matching a substring (address or name, 10s) - see BleUtils.find()
java -jar target/common-java-utils-ble-<version>-standalone.jar MyDevice
```

Each discovered device is printed as one tab-separated line, `ADDRESS\tNAME\tRSSI` (`-` in place
of a missing name or RSSI):

```
AA:BB:CC:DD:EE:FF	MyDevice	-62
11:22:33:44:55:66	-	-70
```

Errors (e.g. Bluetooth powered off) are printed to stderr and exit with status 1.

## Remote BLE adapters

A machine with a real BT adapter can be controlled over the network by a server-side application,
so that app can drive BLE hardware that isn't physically attached to it (e.g. a Niimbot printer
plugged into a different machine than the one running BSStorageManager/BSDataFlow).

**Client** (on the machine with the BT adapter) - run the standalone jar with `--remote` instead of
a device-name search term:

```bash
java -jar target/common-java-utils-ble-<version>-standalone.jar \
  --remote --server ws://host:port/ble-remote --name device-1 --token my-token
```

This spawns the local `ble-bridge` sidecar exactly as normal, then pipes its NDJSON lines to/from
the server over a WebSocket connection (`--token` is optional; both the name and token are sent as
upgrade request headers, not a first JSON message, so a bad token is rejected before the handshake
completes). It runs until terminated, reconnecting with backoff on any connection drop. After a connection
that was up drops, the local sidecar is restarted, so its BLE connections end with the server's
session: a peripheral left connected would belong to no one (the next session can't reuse it - it
doesn't advertise while connected, so a scan wouldn't find it - and other devices can't connect
to it). This mode is exclusive with the local scan/search usage above.

**Embedding the client as a library** (e.g. a desktop app that also talks to local BT hardware
directly via `BleAdapter`) - use `cz.bliksoft.javautils.ble.remote.RemoteAdapterClient` directly
instead of the CLI:

```java
RemoteAdapterClient client = new RemoteAdapterClient(URI.create("ws://host:port/ble-remote"),
    "device-1", "my-token");
client.setOnFatalError(e -> /* local sidecar died - notify the user, offer to restart, etc. */);
client.start(); // non-blocking - runs on an internal daemon thread
...
client.close(); // stops it
```

`start()`/`close()` manage the background thread for you; `run()` (what the CLI uses) is also public
if you'd rather block a thread you already own. **Caution:** don't point both a directly-used
`BleAdapter` and a `RemoteAdapterClient` at the *same* peripheral address on the same machine at the
same time - each spawns its own independent `ble-bridge` sidecar with its own OS-level connection to
that peripheral, and neither the OS Bluetooth stack nor this library serializes access between them,
so concurrent operations from both against the same device can race.

**Server** (the host application, e.g. via Spring/Jetty/Undertow) - authenticate the WebSocket
upgrade request yourself (the library owns no auth policy), then register the accepted connection
wrapped as a `cz.bliksoft.javautils.ble.transport.BleLinePipe` (session send -> `send()`, session
`onText` -> the `onLine` handler, session close -> the `onClose` handler) with a
`cz.bliksoft.javautils.ble.remote.RemoteAdapterRegistry`:

```java
RemoteAdapterRegistry registry = new DefaultRemoteAdapterRegistry();
// after authenticating the upgrade request yourself:
registry.register(name, pipe);
// elsewhere, once a connection is registered under that name:
BleAdapter adapter = registry.adapterFor(name);
BlePeripheral peripheral = adapter.getPeripheral(someAddress);
```

At most one connection is active per name; registering a new one under a name already in use
replaces (and disconnects) the previous one. A dropped connection tears down its `BleAdapter`
exactly like a local sidecar crash - call `adapterFor(name)` again after a reconnect to get a new
one, rather than expecting the old instance to resume. `registry.requestNewSession(name)` asks the
connected client to discard its sidecar and spawn a fresh one without dropping the connection - the
remote equivalent of closing a local `BleAdapter` and constructing a new one; call `adapterFor(name)`
again afterward to get the new instance.

**Concurrency caveat:** the registry only keeps its own name->adapter bookkeeping consistent under
concurrent calls - it does not protect a thread mid-operation on an `adapterFor(name)` result from a
*different* thread concurrently calling `register`/`requestNewSession` for that same name, which
tears down that exact `BleAdapter` out from under it (surfacing as a normal disconnect/exception, the
same as an actual network drop would). If that race matters for your use of a given name, serialize
registration-changing calls and adapter usage for that name yourself - see the `RemoteAdapterRegistry`
Javadoc.

## Status

Verified end-to-end on Windows and Linux against real peripherals: scan, connect, discover,
subscribe, read and write all work, including reconnect after a manual disconnect. Confirmed
against two independent devices with different GATT profiles - a custom-service e-paper display
(CrowPanel) and a Nordic UART Service-based MeshCore radio - the latter specifically to shake out
the Windows scan/discovery gaps described above (the radio was invisible to scan and
unconnectable before the `win_gatt.rs` supplementary watcher and `add_peripheral()` fallback), and
a Windows-only post-connect `subscribe()` flakiness (fixed by the automatic broad-discovery warm-up
described above) that only showed up once reconnects became fast enough to no longer accidentally
give the OS's GATT cache time to settle on its own. Programmatic pairing (`pair()`) is verified on
both Windows and Linux against real PIN-protected, bonding-required peripherals, with actual
OS-level bonding confirmed afterward - see "Why a sidecar process instead of a native binding"
above. Not available on macOS (a permanent CoreBluetooth limitation, not a gap here).

macOS has no automated or manual verification yet for anything else — the sidecar builds for it,
but nothing has exercised it against real hardware.

The public API is deliberately generic GATT-level (scan/connect/discover/read/write/subscribe) —
no assumptions about any particular peripheral or protocol.

## Credits

This library exists to give Java the same cross-platform BLE support
[btleplug](https://github.com/deviceplug/btleplug) already gives Rust — nearly everything at the
protocol/OS level (scanning, connecting, GATT) is `btleplug` doing the actual work behind
`ble-bridge`; see "Platform backends" above for the specific Windows-only gaps this library works
around on top of it, several [reported upstream](https://github.com/deviceplug/btleplug/issues/472).
Currently pinned to `btleplug` 0.13 (`ble-bridge/Cargo.toml`).

## License

LGPL-2.1-or-later, see `LICENSE`. `ble-bridge` (the Rust sidecar) is a separate executable
communicating over stdio, not linked into consuming applications, so its own dependencies'
licenses (MIT/Apache-2.0 via `btleplug` and friends) don't propagate to them.
