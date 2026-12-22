# FrameRate Plugin Specification

## Overview

The `org.rdk.FrameRate` Thunder plugin exposes display frame-rate control and FPS statistics over JSON-RPC and COM-RPC (`Exchange::IFrameRate`, v1.0.0). This specification covers the whole plugin: JSON-RPC API and notifications, plugin lifecycle, DeviceSettings integration, configuration, and the test-coverage target.

## Description

The plugin consists of two modules:

- **FrameRate** (`plugin/FrameRate.cpp`): in-process proxy. Handles Thunder lifecycle, spawns the implementation out-of-process via `Root<>()`, registers the JSON-RPC methods/events, and forwards notifications.
- **FrameRateImplementation** (`plugin/FrameRateImplementation.cpp`): implements `IFrameRate` and `IConfiguration`. Talks to the DeviceSettings plugin through `DSHelper` / `IDeviceSettingsVideoDevice` COM-RPC for display frame rate and FRF (auto frame-rate) mode, and runs a timer-based FPS aggregator.

Reference API documentation: `entservices-apis/docs/apis/FrameRate.md` and `apis/FrameRate/IFrameRate.h`.

Behaviour that deviates from the reference documentation is described under **Open Queries** at the end. The requirements below describe current behaviour.

## Purpose

Define the externally visible behaviour of the `org.rdk.FrameRate` plugin so that it can be validated against the code and the tests. (This section is required by the `openspec validate` CLI in addition to the template's Overview.)

## Requirements

### Requirement: Plugin configuration

The plugin SHALL be registered with callsign `org.rdk.FrameRate`, `autostart=false`, precondition `Platform`, and an optional `startuporder` taken from `PLUGIN_FRAMERATE_STARTUPORDER`. The `root` configuration object SHALL carry `mode` (`PLUGIN_FRAMERATE_MODE`) and `locator` set to `lib<ImplementationModule>.so` (`libWPEFrameworkFrameRateImplementation.so`). The proxy module `libWPEFrameworkFrameRate.so` and the implementation module SHALL both be built and installed to the Thunder plugins directory.

#### Scenario: Config generated at build time
- **WHEN** the plugin is built
- **THEN** `FrameRate.config` / `FrameRate.conf.in` produce a plugin configuration with callsign `org.rdk.FrameRate`, autostart false, precondition `Platform`, and a `root` object with `mode` and `locator`

#### Scenario: Startup order is optional
- **WHEN** `PLUGIN_FRAMERATE_STARTUPORDER` is empty
- **THEN** no `startuporder` is emitted by the `.config` template

### Requirement: Plugin metadata and registration

The proxy SHALL be registered as a Thunder plugin with version 1.0.0 and no preconditions, terminations or controls in its metadata. The implementation SHALL be registered as a service with `SERVICE_REGISTRATION(FrameRateImplementation, 1, 0)`. `Information()` SHALL return `"Plugin which exposes FrameRate related methods and notifications."`.

#### Scenario: Information string
- **WHEN** `Information()` is called
- **THEN** it returns the description string above

#### Scenario: Interface aggregation
- **WHEN** a client queries the proxy for `Exchange::IFrameRate`
- **THEN** the proxy returns the aggregated out-of-process implementation (`INTERFACE_AGGREGATE`)

### Requirement: Plugin initialization

`FrameRate::Initialize(service)` SHALL take a reference on the shell, register its notification sink with the shell, and instantiate `FrameRateImplementation` via `Root<Exchange::IFrameRate>(connectionId, 5000, "FrameRateImplementation")`. On success it SHALL query `IConfiguration`, call `Configure(service)`, register the notification sink on `IFrameRate`, register the JSON-RPC handlers (`Exchange::JFrameRate::Register`) and return an empty string. If `IConfiguration` is not available it SHALL log an error and continue. If the implementation cannot be created it SHALL return `"FrameRate plugin could not be initialised"`.

#### Scenario: Successful initialization
- **WHEN** `Initialize` is called and the implementation is instantiated
- **THEN** `Configure(service)` is invoked on the implementation, notifications and JSON-RPC methods are registered, and the returned message is empty

#### Scenario: IConfiguration missing
- **WHEN** the implementation does not expose `IConfiguration`
- **THEN** an error is logged, registration of notifications and JSON-RPC still proceeds, and the returned message is empty

#### Scenario: Implementation creation fails
- **WHEN** `Root<>()` returns null
- **THEN** `Initialize` returns `"FrameRate plugin could not be initialised"` and registers no JSON-RPC handlers

### Requirement: Plugin deinitialization

`FrameRate::Deinitialize(service)` SHALL unregister the shell notification sink; if the implementation exists it SHALL unregister the `IFrameRate` notification sink, unregister the JSON-RPC handlers, call `Configure(nullptr)` through `IConfiguration` (logging an error if unavailable), release the implementation (expected to be the last reference), and terminate the out-of-process connection when one exists (swallowing and logging any exception thrown by `Terminate()`). It SHALL finally reset `_connectionId` and release and clear the shell reference.

#### Scenario: Normal teardown
- **WHEN** `Deinitialize` is called after a successful `Initialize`
- **THEN** notifications and JSON-RPC are unregistered, `Configure(nullptr)` is invoked, the implementation is released, the remote connection is terminated and released, and the shell reference is released

#### Scenario: Terminate throws
- **WHEN** `connection->Terminate()` throws `std::exception`
- **THEN** the exception is logged as a warning and the connection is still released

#### Scenario: Initialization had failed
- **WHEN** `Deinitialize` is called and the implementation pointer is null
- **THEN** only the shell notification sink is unregistered and the shell reference is released

### Requirement: Unexpected process termination handling

When the remote connection with the matching `_connectionId` is deactivated, `FrameRate::Deactivated` SHALL submit a `DEACTIVATED` / `FAILURE` job for the plugin to the worker pool. Deactivation of any other connection SHALL be ignored.

#### Scenario: Own connection dies
- **WHEN** `Deactivated(connection)` is called with `connection->Id() == _connectionId`
- **THEN** a `PluginHost::IShell::Job` with `DEACTIVATED`/`FAILURE` is submitted to `Core::IWorkerPool`

#### Scenario: Foreign connection dies
- **WHEN** `Deactivated(connection)` is called with a different connection id
- **THEN** no job is submitted

### Requirement: Notification forwarding from implementation to JSON-RPC

The proxy notification sink SHALL translate `IFrameRate::INotification` callbacks into JSON-RPC events via `Exchange::JFrameRate::Event::OnFpsEvent`, `OnDisplayFrameRateChanging` and `OnDisplayFrameRateChanged`. Its `RPC::IRemoteConnection::INotification::Activated` SHALL be a no-op and `Deactivated` SHALL delegate to `FrameRate::Deactivated`.

#### Scenario: Event forwarded
- **WHEN** the implementation calls `OnFpsEvent(avg, min, max)` on the sink
- **THEN** the JSON-RPC event `onFpsEvent` is emitted with `average`, `min`, `max`

### Requirement: DeviceSettings link management

`FrameRateImplementation::Configure(service)` SHALL open the DeviceSettings COM-RPC link with `DSHelper::Open(service, "FrameRate")` when `service` is non-null, log an error when the open fails, and return the open result. When `service` is null it SHALL unregister `_DSVideoDeviceNotification` from `IDeviceSettingsVideoDevice` (if obtainable), release that sub-interface, call `DSHelper::Close()`, and return `Core::ERROR_NONE`. The destructor SHALL perform the same unregister/close as a safety net and SHALL stop the FPS timer if it is active.

#### Scenario: Configure with shell
- **WHEN** `Configure(service)` is called with a valid shell
- **THEN** `DSHelper::Open(service, "FrameRate")` is invoked and its result is returned

#### Scenario: Open fails
- **WHEN** `DSHelper::Open` returns a non-`ERROR_NONE` value
- **THEN** an error is logged and the same value is returned

#### Scenario: Configure with null shell
- **WHEN** `Configure(nullptr)` is called
- **THEN** the video-device notification is unregistered if the sub-interface is available, `DSHelper::Close()` is called and `Core::ERROR_NONE` is returned

#### Scenario: Destructor safety net
- **WHEN** the implementation is destroyed without a prior `Configure(nullptr)`
- **THEN** the notification is unregistered if possible, DS is closed, and an active FPS timer is stopped

### Requirement: DeviceSettings activation and deactivation

On `OnDeviceSettingsActivated()` the implementation SHALL acquire `IDeviceSettingsVideoDevice` and register `_DSVideoDeviceNotification` under the name `"FrameRate"`, then release the sub-interface; if the sub-interface is unavailable it SHALL log an error. On `OnDeviceSettingsDeactivated()` it SHALL only log (cached handles are cleared by `DSHelper`) and SHALL NOT call DeviceSettings methods.

#### Scenario: DeviceSettings activates
- **WHEN** `OnDeviceSettingsActivated()` is invoked and the sub-interface is available
- **THEN** `Register("FrameRate", &_DSVideoDeviceNotification)` is called and the sub-interface is released

#### Scenario: DeviceSettings activates but sub-interface missing
- **WHEN** `OnDeviceSettingsActivated()` is invoked and the sub-interface is null
- **THEN** an error is logged and nothing is registered

#### Scenario: DeviceSettings deactivates
- **WHEN** `OnDeviceSettingsDeactivated()` is invoked
- **THEN** no DeviceSettings call is made

### Requirement: Notification registration

`Register(notification)` SHALL add the sink to the notification list under the admin lock and take a reference on it; registering a sink that is already registered SHALL return `Core::ERROR_ALREADY_CONNECTED` without changing the list. `Unregister(notification)` SHALL remove the sink, release its reference and return `Core::ERROR_NONE`; if the sink is not registered it SHALL return `Core::ERROR_GENERAL`.

#### Scenario: First registration
- **WHEN** a sink is registered
- **THEN** `ERROR_NONE` is returned and the sink receives subsequent events

#### Scenario: Duplicate registration
- **WHEN** the same sink is registered twice
- **THEN** the second call returns `ERROR_ALREADY_CONNECTED`

#### Scenario: Unregister registered sink
- **WHEN** a registered sink is unregistered
- **THEN** `ERROR_NONE` is returned and the sink stops receiving events

#### Scenario: Unregister unknown sink
- **WHEN** a sink that was never registered is unregistered
- **THEN** `ERROR_GENERAL` is returned

### Requirement: getDisplayFrameRate

`getDisplayFrameRate` SHALL return the current display frame rate string (`framerate`) and `success` (JSON result `{framerate, success}`). The implementation SHALL read it with `IDeviceSettingsVideoDevice::GetCurrentDisplayFrameRate` for video device handle 0. When the cached video device handle is invalid or the sub-interface cannot be acquired it SHALL return `Core::ERROR_UNAVAILABLE` with `success=false`. When the DS call fails it SHALL return that error with `success=false` and leave `framerate` untouched. The sub-interface SHALL be released on all paths where it was acquired.

#### Scenario: Success
- **WHEN** DeviceSettings returns `ERROR_NONE` and `"1920x1080x60"`
- **THEN** `framerate="1920x1080x60"`, `success=true`, result is `ERROR_NONE`

#### Scenario: No video device
- **WHEN** the cached video device handle is `INVALID_DS_HANDLE`
- **THEN** the result is `ERROR_UNAVAILABLE` and `success=false`

#### Scenario: Sub-interface unavailable
- **WHEN** the handle is valid but `AcquireSubInterface` returns null
- **THEN** the result is `ERROR_UNAVAILABLE` and `success=false`

#### Scenario: DeviceSettings error
- **WHEN** `GetCurrentDisplayFrameRate` returns a non-`ERROR_NONE` value
- **THEN** the same value is returned, `success=false`, and `framerate` is not modified

### Requirement: getFrmMode

`getFrmMode` SHALL return the auto frame-rate (FRF) mode as `auto-frm-mode` plus `success` (JSON result `{"auto-frm-mode", success}`), read via `GetFRFMode` for video device handle 0. Error handling SHALL mirror `getDisplayFrameRate` (`ERROR_UNAVAILABLE` for missing handle/sub-interface; DS error propagated with `success=false`).

#### Scenario: Success
- **WHEN** `GetFRFMode` returns `ERROR_NONE` and mode `1`
- **THEN** `auto-frm-mode=1`, `success=true`, result `ERROR_NONE`

#### Scenario: No video device
- **WHEN** the cached handle is invalid
- **THEN** `ERROR_UNAVAILABLE`, `success=false`

#### Scenario: Sub-interface unavailable
- **WHEN** the handle is valid but the sub-interface is null
- **THEN** `ERROR_UNAVAILABLE`, `success=false`

#### Scenario: DeviceSettings error
- **WHEN** `GetFRFMode` fails
- **THEN** the error is returned and `success=false`

### Requirement: setDisplayFrameRate

`setDisplayFrameRate(framerate)` SHALL validate that `framerate` has the format `WIDTHxHEIGHTxFPS`: exactly two `x` characters, first and last characters digits. Invalid input SHALL return `Core::ERROR_INVALID_PARAMETER` with `success=false` before any DeviceSettings access. For valid input it SHALL call `SetDisplayFrameRate` on video device handle 0 and set `success` to whether the call returned `ERROR_NONE`, returning the DS result. Missing handle or sub-interface SHALL return `ERROR_UNAVAILABLE` with `success=false`.

#### Scenario: Valid format
- **WHEN** `framerate="1920x1080x60"` and DeviceSettings accepts it
- **THEN** `ERROR_NONE`, `success=true`

#### Scenario: Missing separators
- **WHEN** `framerate` has zero, one or three `x` characters (for example `"60"`, `"1920x1080"`)
- **THEN** `ERROR_INVALID_PARAMETER`, `success=false`, DeviceSettings is not called

#### Scenario: Non-digit boundaries
- **WHEN** `framerate` starts or ends with a non-digit (for example `"x1080x60"`, `"1920x1080x"`)
- **THEN** `ERROR_INVALID_PARAMETER`, `success=false`

#### Scenario: Empty string
- **WHEN** `framerate` is empty
- **THEN** `ERROR_INVALID_PARAMETER` (the `x` count check short-circuits before any character access)

#### Scenario: No video device or sub-interface
- **WHEN** the handle is invalid or the sub-interface is null
- **THEN** `ERROR_UNAVAILABLE`, `success=false`

#### Scenario: DeviceSettings error
- **WHEN** `SetDisplayFrameRate` returns a non-`ERROR_NONE` value
- **THEN** the same value is returned and `success=false`

### Requirement: setFrmMode

`setFrmMode(frmmode)` SHALL accept only `0` or `1`; any other value SHALL return `ERROR_INVALID_PARAMETER` with `success=false`. For valid values it SHALL call `SetFRFMode` on video device handle 0 and set `success` to whether the call returned `ERROR_NONE`, returning the DS result. Missing handle or sub-interface SHALL return `ERROR_UNAVAILABLE`.

#### Scenario: Mode 0 and mode 1
- **WHEN** `frmmode` is `0` or `1` and DeviceSettings succeeds
- **THEN** `ERROR_NONE`, `success=true`

#### Scenario: Out-of-range mode
- **WHEN** `frmmode` is `-1` or `2`
- **THEN** `ERROR_INVALID_PARAMETER`, `success=false`, DeviceSettings is not called

#### Scenario: No video device or sub-interface
- **WHEN** the handle is invalid or the sub-interface is null
- **THEN** `ERROR_UNAVAILABLE`, `success=false`

#### Scenario: DeviceSettings error
- **WHEN** `SetFRFMode` fails
- **THEN** the same value is returned and `success=false`

### Requirement: setCollectionFrequency

`setCollectionFrequency(frequency)` SHALL store the FPS collection interval in milliseconds. The default is 10000 ms and the minimum accepted is 100 ms. Values below 100 SHALL return `ERROR_INVALID_PARAMETER` with `success=false` and leave the stored interval unchanged. Valid values SHALL return `ERROR_NONE` with `success=true`. The new interval SHALL apply the next time collection is started; it does not alter an already running timer.

#### Scenario: Valid frequency
- **WHEN** `frequency=1000`
- **THEN** `ERROR_NONE`, `success=true`

#### Scenario: Minimum boundary
- **WHEN** `frequency=100`
- **THEN** `ERROR_NONE`, `success=true`

#### Scenario: Below minimum
- **WHEN** `frequency=99` (or 0, or negative)
- **THEN** `ERROR_INVALID_PARAMETER`, `success=false`

### Requirement: startFpsCollection

`startFpsCollection` SHALL stop any running report timer, reset the aggregates (min=60, max=-1, total=0, sample count=0, last value=-1), mark collection in progress, and start the report timer with the configured interval (clamped to at least 100 ms). It SHALL always return `ERROR_NONE` with `success=true`; calling it while collection is already in progress SHALL restart collection with fresh aggregates.

#### Scenario: Start from idle
- **WHEN** `startFpsCollection` is called with no collection running
- **THEN** the timer starts with the configured interval, `success=true`, `ERROR_NONE`

#### Scenario: Start while running
- **WHEN** `startFpsCollection` is called while the timer is active
- **THEN** the timer is stopped and restarted, aggregates are reset, `success=true`

### Requirement: stopFpsCollection

`stopFpsCollection` SHALL stop the report timer if active. If a collection was in progress it SHALL clear the in-progress flag and, when at least one sample was received, dispatch `onFpsEvent(average, min, max)` where `average = total / count` (integer division). It SHALL always return `ERROR_NONE` with `success=true`, including when collection was not started.

#### Scenario: Stop with samples
- **WHEN** collection is running with samples `{30, 60, 90}`
- **THEN** one `onFpsEvent(60, 30, 90)` is dispatched, the timer is stopped, `success=true`

#### Scenario: Stop with no samples
- **WHEN** collection is running but no `updateFps` was called
- **THEN** no `onFpsEvent` is dispatched, `success=true`

#### Scenario: Stop when not started
- **WHEN** `stopFpsCollection` is called with no collection in progress
- **THEN** nothing is dispatched, `ERROR_NONE`, `success=true`

### Requirement: updateFps

`updateFps(newFpsValue)` SHALL reject negative values with `ERROR_INVALID_PARAMETER` and `success=false`. Otherwise it SHALL update max, min, running total, sample count and last value under the call mutex, and return `ERROR_NONE` with `success=true`. A value of `0` is valid.

#### Scenario: Valid sample
- **WHEN** `newFpsValue=60`
- **THEN** the sample is aggregated, `ERROR_NONE`, `success=true`

#### Scenario: Zero sample
- **WHEN** `newFpsValue=0`
- **THEN** the sample is accepted and min becomes 0

#### Scenario: Negative sample
- **WHEN** `newFpsValue=-1`
- **THEN** `ERROR_INVALID_PARAMETER`, `success=false`, aggregates unchanged

#### Scenario: High sample
- **WHEN** `newFpsValue` is a large positive value
- **THEN** it is accepted and becomes the new max

### Requirement: Periodic FPS reporting

On every report-timer tick (`onReportFpsTimer`) the implementation SHALL dispatch `onFpsEvent(average, min, max)` to all registered sinks and then re-seed the aggregates. With samples, the values are `total / count`, the tracked min and the tracked max. Without samples they are `-1`, `60` and `-1` respectively. After dispatching, if a last FPS value exists (>= 0) the aggregates SHALL be re-seeded with it (min=max=total=last, count=1); otherwise they SHALL be reset to defaults.

#### Scenario: Tick with samples
- **WHEN** the timer fires after `updateFps(30)`, `updateFps(60)`, `updateFps(90)`
- **THEN** `onFpsEvent(60, 30, 90)` is dispatched and aggregates are re-seeded with 90

#### Scenario: Tick with a single sample
- **WHEN** the timer fires after one `updateFps(45)`
- **THEN** `onFpsEvent(45, 45, 45)` is dispatched

#### Scenario: Tick with no samples ever received
- **WHEN** the timer fires and no `updateFps` has been called since start
- **THEN** `onFpsEvent(-1, 60, -1)` is dispatched and aggregates are reset to defaults

#### Scenario: Tick after a previous window
- **WHEN** the timer fires in a window with no new samples after an earlier sample
- **THEN** the last value is reported as the single sample for the window

#### Scenario: Zero FPS sample
- **WHEN** the only sample is `0`
- **THEN** `onFpsEvent(0, 0, 0)` is dispatched and aggregates are re-seeded with 0

### Requirement: Display frame-rate change notifications

When DeviceSettings invokes `OnDisplayFrameratePreChange(frameRate)` or `OnDisplayFrameratePostChange(frameRate)` on the delegate sink `DSVideoDeviceNotification`, it SHALL forward to the corresponding implementation handler, which SHALL submit a `Job` to `Core::IWorkerPool` (so the COM-RPC callback is not blocked). The job SHALL, under the admin lock, call `OnDisplayFrameRateChanging(frameRate)` for pre-change and `OnDisplayFrameRateChanged(frameRate)` for post-change on every registered sink. An empty frame-rate string SHALL be forwarded unchanged. The job SHALL hold a reference on the implementation for its lifetime.

#### Scenario: Pre-change
- **WHEN** DeviceSettings calls `OnDisplayFrameratePreChange("1920x1080x60")`
- **THEN** each registered sink receives `OnDisplayFrameRateChanging("1920x1080x60")` and JSON-RPC event `onDisplayFrameRateChanging` is emitted with `displayFrameRate`

#### Scenario: Post-change
- **WHEN** DeviceSettings calls `OnDisplayFrameratePostChange("3840x2160x30")`
- **THEN** each registered sink receives `OnDisplayFrameRateChanged("3840x2160x30")` and JSON-RPC event `onDisplayFrameRateChanged` is emitted

#### Scenario: Empty frame rate
- **WHEN** the pre/post-change callback carries an empty string
- **THEN** the empty string is forwarded to the sinks

#### Scenario: No registered sinks
- **WHEN** a change callback arrives and no sink is registered
- **THEN** nothing is dispatched and no error occurs

### Requirement: JSON-RPC API surface

The plugin SHALL expose, under callsign `org.rdk.FrameRate`, the methods `getDisplayFrameRate`, `getFrmMode`, `setCollectionFrequency`, `setDisplayFrameRate`, `setFrmMode`, `startFpsCollection`, `stopFpsCollection`, `updateFps` and the events `onFpsEvent`, `onDisplayFrameRateChanging`, `onDisplayFrameRateChanged`. Parameter and result names SHALL be: `frequency`, `framerate`, `frmmode`, `newFpsValue`, result `success`, `getFrmMode` result `auto-frm-mode`, `getDisplayFrameRate` result `framerate`, event params `average`/`min`/`max` and `displayFrameRate`.

#### Scenario: Method invocation
- **WHEN** a client calls `org.rdk.FrameRate.setFrmMode` with `{"frmmode": 1}`
- **THEN** the proxy dispatches to `IFrameRate::SetFrmMode(1, success)` and returns `{"success": true}`

#### Scenario: Event subscription
- **WHEN** a client registers for `onFpsEvent`
- **THEN** it receives `{"average":..,"min":..,"max":..}` whenever the implementation dispatches the event

### Requirement: Thread safety

Calls that touch FPS aggregates or DeviceSettings handles SHALL be serialized by `m_callMutex`. Notification list mutation and dispatch from the worker pool SHALL be serialized by `_adminLock`.

#### Scenario: Concurrent updateFps and timer tick
- **WHEN** `updateFps` and `onReportFpsTimer` run concurrently
- **THEN** aggregates are never read or reset partially

### Requirement: Test coverage target

The L1 unit test suite (`Tests/L1Tests/tests/test_FrameRate.cpp`, gtest with DeviceSettings mocks) SHALL exercise every scenario in this spec so that line coverage of `plugin/FrameRate.cpp`, `plugin/FrameRateImplementation.cpp` and the inline code in `plugin/FrameRate.h` / `plugin/FrameRateImplementation.h` is **at least 90%**, measured with the repository's L1 lcov flow (`lcov -c` then `lcov -r` excluding `Tests/mocks`, `Tests/headers`, `Tests/L1Tests/tests`, `Thunder`, system headers). The L2 suite (`Tests/L2Tests/tests/FrameRate_L2Test.cpp`) SHALL exercise the end-to-end JSON-RPC / COM-RPC paths.

#### Scenario: Coverage gate
- **WHEN** the coverage command is run after the L1 tests
- **THEN** each plugin source file reports >= 90% line coverage and every `Requirement` of this spec is traceable to at least one test or a documented gap (see Open Queries)

## Architecture / Design

```
 Thunder client (JSON-RPC / COM-RPC)
          |
          v
 +---------------------------+        Root<IFrameRate>()         +--------------------------------+
 | FrameRate (proxy plugin)  | --------------------------------> | FrameRateImplementation        |
 |  IPlugin + JSONRPC        |   IConfiguration::Configure(shell)|  IFrameRate + IConfiguration   |
 |  Notification sink        | <-------------------------------- |  FPS aggregator + TpTimer      |
 +---------------------------+     IFrameRate::INotification     |  Job -> Core::IWorkerPool      |
                                                                 +---------------+----------------+
                                                                                 | DSHelper (COM-RPC)
                                                                                 v
                                                                 +--------------------------------+
                                                                 | DeviceSettings plugin          |
                                                                 |  IDeviceSettingsVideoDevice    |
                                                                 +--------------------------------+
```

- The proxy owns the Thunder lifecycle and JSON-RPC registration; the implementation runs out-of-process (`Root<>()` with a 5000 ms timeout).
- The implementation receives `IShell` through `IConfiguration::Configure` and opens the DeviceSettings link with `DSHelper`. `DSVideoDeviceNotification` is a delegate sink (inner class) registered with DeviceSettings instead of `this`.
- FPS aggregation state (`m_minFpsValue`, `m_maxFpsValue`, `m_totalFpsValues`, `m_numberOfFpsUpdates`, `m_lastFpsValue`) is driven by `updateFps` and reported by `TpTimer`.
- Display-change callbacks are re-posted to `Core::IWorkerPool` as `Job` objects before sinks are notified.

## External Interfaces

JSON-RPC under callsign `org.rdk.FrameRate` (details in the Requirements above and `FrameRate.md`):

| Method | Params | Result |
| :----- | :----- | :----- |
| `getDisplayFrameRate` | none | `framerate`, `success` |
| `getFrmMode` | none | `auto-frm-mode`, `success` |
| `setCollectionFrequency` | `frequency` (ms, >= 100) | `success` |
| `setDisplayFrameRate` | `framerate` (`WIDTHxHEIGHTxFPS`) | `success` |
| `setFrmMode` | `frmmode` (0 or 1) | `success` |
| `startFpsCollection` | none | `success` |
| `stopFpsCollection` | none | `success` |
| `updateFps` | `newFpsValue` (>= 0) | `success` |

| Event | Params |
| :---- | :----- |
| `onFpsEvent` | `average`, `min`, `max` |
| `onDisplayFrameRateChanging` | `displayFrameRate` |
| `onDisplayFrameRateChanged` | `displayFrameRate` |

COM-RPC: `Exchange::IFrameRate` (`ID_FRAMERATE`) and `Exchange::IFrameRate::INotification` (`ID_FRAMERATE_NOTIFICATION`); `Exchange::IConfiguration` on the implementation. Outbound dependency: `Exchange::IDeviceSettingsVideoDevice` (`GetCurrentDisplayFrameRate`, `SetDisplayFrameRate`, `GetFRFMode`, `SetFRFMode`, `Register`/`Unregister`).

## Performance

_Not applicable — no performance goals or benchmarks are defined for this plugin. Timing constants that exist in the code: default FPS collection interval 10000 ms, minimum 100 ms, out-of-process activation timeout 5000 ms._

## Security

_Not applicable — no security requirements or threat model are defined. Input validation exists for `setDisplayFrameRate` (format), `setFrmMode` (0/1), `setCollectionFrequency` (>= 100) and `updateFps` (>= 0), specified under Requirements._

## Versioning & Compatibility

- Interface `Exchange::IFrameRate` is `@json 1.0.0`; plugin metadata is 1.0.0 (`API_VERSION_NUMBER_MAJOR/MINOR/PATCH` = 1/0/0); implementation is registered as `SERVICE_REGISTRATION(FrameRateImplementation, 1, 0)`.
- Reference documentation version: 1.0.0 (`FrameRate.md`).

## Conformance Testing & Validation

- L1 unit tests: `Tests/L1Tests/tests/test_FrameRate.cpp` (gtest, DeviceSettings mocks).
- L2 tests: `Tests/L2Tests/tests/FrameRate_L2Test.cpp` (COM-RPC and JSON-RPC paths, HAL-mock E2E cases).
- Coverage: the L1 lcov flow in `.github/workflows/L1-tests.yml` (`lcov -c`, `lcov -r`, `genhtml`). The target is defined in the "Test coverage target" requirement.

## Covered Code

Annotations in parentheses give the requirement that specifies each unit.

- plugin/FrameRate.cpp:
    - FrameRate::FrameRate (Plugin metadata and registration)
    - FrameRate::~FrameRate (Plugin metadata and registration)
    - FrameRate::Initialize (Plugin initialization)
    - FrameRate::Deinitialize (Plugin deinitialization)
    - FrameRate::Information (Plugin metadata and registration)
    - FrameRate::Deactivated (Unexpected process termination handling)
- plugin/FrameRate.h:
    - FrameRate::FrameRate (Plugin metadata and registration)
    - FrameRate::~FrameRate (Plugin metadata and registration)
    - FrameRate::Initialize (Plugin initialization)
    - FrameRate::Deinitialize (Plugin deinitialization)
    - FrameRate::Information (Plugin metadata and registration)
    - FrameRate::Deactivated (Unexpected process termination handling)
    - Notification::Notification (Notification forwarding from implementation to JSON-RPC)
    - Notification::~Notification (Notification forwarding from implementation to JSON-RPC)
    - Notification::Activated (Notification forwarding from implementation to JSON-RPC)
    - Notification::Deactivated (Notification forwarding from implementation to JSON-RPC)
    - Notification::OnFpsEvent (Notification forwarding from implementation to JSON-RPC)
    - Notification::OnDisplayFrameRateChanging (Notification forwarding from implementation to JSON-RPC)
    - Notification::OnDisplayFrameRateChanged (Notification forwarding from implementation to JSON-RPC)
- plugin/Module.cpp:
    - Module (Plugin metadata and registration)
- plugin/Module.h:
    - Module (Plugin metadata and registration)
- plugin/FrameRateImplementation.cpp:
    - FrameRateImplementation::FrameRateImplementation (Periodic FPS reporting, setCollectionFrequency)
    - FrameRateImplementation::~FrameRateImplementation (DeviceSettings link management)
    - FrameRateImplementation::dispatchOnFpsEvent (stopFpsCollection, Periodic FPS reporting)
    - FrameRateImplementation::dispatchOnDisplayFrameRateChangingEvent (Display frame-rate change notifications)
    - FrameRateImplementation::dispatchOnDisplayFrameRateChangedEvent (Display frame-rate change notifications)
    - FrameRateImplementation::DispatchDSMGRDisplayFramerateChangeEvent (Display frame-rate change notifications)
    - FrameRateImplementation::Register (Notification registration)
    - FrameRateImplementation::Unregister (Notification registration)
    - FrameRateImplementation::Configure (DeviceSettings link management)
    - FrameRateImplementation::OnDeviceSettingsActivated (DeviceSettings activation and deactivation)
    - FrameRateImplementation::OnDeviceSettingsDeactivated (DeviceSettings activation and deactivation)
    - FrameRateImplementation::GetDisplayFrameRate (getDisplayFrameRate)
    - FrameRateImplementation::GetFrmMode (getFrmMode)
    - FrameRateImplementation::SetCollectionFrequency (setCollectionFrequency)
    - FrameRateImplementation::SetDisplayFrameRate (setDisplayFrameRate)
    - FrameRateImplementation::SetFrmMode (setFrmMode)
    - FrameRateImplementation::StartFpsCollection (startFpsCollection)
    - FrameRateImplementation::StopFpsCollection (stopFpsCollection)
    - FrameRateImplementation::UpdateFps (updateFps)
    - FrameRateImplementation::onReportFpsTimer (Periodic FPS reporting)
    - FrameRateImplementation::OnDisplayFrameratePreChange (Display frame-rate change notifications)
    - FrameRateImplementation::OnDisplayFrameratePostChange (Display frame-rate change notifications)
    - guard (Thread safety: std::lock_guard on m_callMutex used by GetDisplayFrameRate, GetFrmMode, SetCollectionFrequency, SetDisplayFrameRate, SetFrmMode, StartFpsCollection, StopFpsCollection, UpdateFps, onReportFpsTimer)
- plugin/FrameRateImplementation.h:
    - FrameRateImplementation::FrameRateImplementation (Periodic FPS reporting, setCollectionFrequency)
    - FrameRateImplementation::~FrameRateImplementation (DeviceSettings link management)
    - FrameRateImplementation::instance (Notification registration)
    - FrameRateImplementation::Configure (DeviceSettings link management)
    - FrameRateImplementation::Register (Notification registration)
    - FrameRateImplementation::Unregister (Notification registration)
    - FrameRateImplementation::GetDisplayFrameRate (getDisplayFrameRate)
    - FrameRateImplementation::GetFrmMode (getFrmMode)
    - FrameRateImplementation::SetCollectionFrequency (setCollectionFrequency)
    - FrameRateImplementation::SetDisplayFrameRate (setDisplayFrameRate)
    - FrameRateImplementation::SetFrmMode (setFrmMode)
    - FrameRateImplementation::StartFpsCollection (startFpsCollection)
    - FrameRateImplementation::StopFpsCollection (stopFpsCollection)
    - FrameRateImplementation::UpdateFps (updateFps)
    - FrameRateImplementation::onReportFpsTimer (Periodic FPS reporting)
    - FrameRateImplementation::dispatchOnFpsEvent (stopFpsCollection, Periodic FPS reporting)
    - FrameRateImplementation::dispatchOnDisplayFrameRateChangingEvent (Display frame-rate change notifications)
    - FrameRateImplementation::dispatchOnDisplayFrameRateChangedEvent (Display frame-rate change notifications)
    - FrameRateImplementation::DispatchDSMGRDisplayFramerateChangeEvent (Display frame-rate change notifications)
    - FrameRateImplementation::OnDisplayFrameratePreChange (Display frame-rate change notifications)
    - FrameRateImplementation::OnDisplayFrameratePostChange (Display frame-rate change notifications)
    - FrameRateImplementation::OnDeviceSettingsActivated (DeviceSettings activation and deactivation)
    - FrameRateImplementation::OnDeviceSettingsDeactivated (DeviceSettings activation and deactivation)
    - Job::Job (Display frame-rate change notifications)
    - Job::~Job (Display frame-rate change notifications)
    - Job::Create (Display frame-rate change notifications)
    - Job::Dispatch (Display frame-rate change notifications)
    - Job::_params (Display frame-rate change notifications: frame-rate string carried by the job to the sinks)
    - DSVideoDeviceNotification::DSVideoDeviceNotification (Display frame-rate change notifications)
    - DSVideoDeviceNotification::OnDisplayFrameratePreChange (Display frame-rate change notifications)
    - DSVideoDeviceNotification::OnDisplayFrameratePostChange (Display frame-rate change notifications)
- plugin/FrameRate.config:
    - FrameRate.config (Plugin configuration)
- plugin/FrameRate.conf.in:
    - FrameRate.conf.in (Plugin configuration)
- plugin/CMakeLists.txt:
    - CMakeLists.txt (Plugin configuration)

---

## Open Queries

Gaps between the reference documentation (`FrameRate.md`, `IFrameRate.h`) and the current code, or behaviours worth a decision. The requirements above describe current behaviour; these items are candidates for follow-up changes.

1. **Frame-rate format.** The doc examples use `"60"` / `60` for `setDisplayFrameRate` and `getDisplayFrameRate`, but the code only accepts `WIDTHxHEIGHTxFPS` (for example `1920x1080x60`) and DeviceSettings returns the same form. Either the doc/examples or the validation should change.
2. **Error codes undocumented.** The doc lists only `Core::ERROR_NONE`. The code also returns `ERROR_INVALID_PARAMETER`, `ERROR_UNAVAILABLE`, `ERROR_ALREADY_CONNECTED`, `ERROR_GENERAL` and propagates arbitrary DeviceSettings errors. `@retval` entries are missing in `IFrameRate.h`.
3. **Minimum FPS seed of 60.** The aggregate minimum starts at 60, so if every sample is above 60 the reported `min` is still 60.
4. **Empty report values.** A tick with no samples reports `(-1, 60, -1)`, and the mixed sentinels are undocumented.
5. **`setCollectionFrequency` is not live.** It does not restart a running timer, so the new interval takes effect only on the next `startFpsCollection`. The doc says "during an active monitoring session".
6. **`stopFpsCollection` emits only with samples**, while the periodic tick emits even with none. The semantics are inconsistent.
7. **`updateFps` description.** The doc says the value "becomes active"; the code only adds it to the aggregate and does not set an FPS value elsewhere.
8. **Dispatch under locks.** `onFpsEvent` is dispatched while holding `m_callMutex`, and display-change events while holding `_adminLock`, so a sink that calls back into the plugin can deadlock.
9. **Event-job instance.** `OnDisplayFrameratePreChange` / `PostChange` use the static `_instance` rather than `this`.
10. **Doc example mismatch.** In `IFrameRate.h` the `getFrmMode` out-parameter is named `framerateMode` (mapped to `auto-frm-mode` by `@text:auto-frm-mode`), so the `@param` comment name differs from the JSON name. The `onDisplayFrameRateChanging` / `Changed` and `get/setDisplayFrameRate` examples in `FrameRate.md` show a numeric value instead of a string.
11. **Doc config table.** The doc lists `locator` as `libWPEFrameworkFrameRate.so`, whereas the `root` locator in the generated config points at `libWPEFrameworkFrameRateImplementation.so`.
12. **Performance.** No performance goals or measurements exist (for example latency of display-change events, timer accuracy). Should any be specified?
13. **Security.** No security requirements or threat model exist. Should access control for setters (`setDisplayFrameRate`, `setFrmMode`) be specified?
14. **Compatibility.** No backward/forward compatibility or migration policy is documented beyond version 1.0.0.
15. **Covered Code granularity.** `Module.cpp`, `Module.h`, `FrameRate.config`, `FrameRate.conf.in` and `CMakeLists.txt` have no named methods; they are listed by file name. Confirm that this is acceptable for the coverage tool.
16. **Coverage tooling scope.** `openspec_coverage.py` scans only `src/`, `include/` and `test/`, whereas this repository keeps its code in `plugin/` and `Tests/`, so no plugin code is counted until `CODE_DIRS` is updated. Its method regex also does not recognise most `.cpp` definitions in this style (brace on the next line, `override` after the parameter list).

## References

- `entservices-apis/docs/apis/FrameRate.md` (API documentation)
- `entservices-apis/apis/FrameRate/IFrameRate.h` (interface definition)
- `plugin/FrameRate.cpp`, `plugin/FrameRate.h`, `plugin/FrameRateImplementation.cpp`, `plugin/FrameRateImplementation.h`
- `Tests/L1Tests/tests/test_FrameRate.cpp`, `Tests/L2Tests/tests/FrameRate_L2Test.cpp`
- `.github/workflows/L1-tests.yml` (L1 coverage flow)

## Change History

- [2026-12-22] - openspec-explore - Initial spec generated from plugin code, tests and FrameRate.md.
- [2026-12-22] - openspec-templater - Restructured to match spec template.
