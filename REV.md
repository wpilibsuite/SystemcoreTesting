# REV Beta Software for 2027

> [!NOTE]
> If you are testing the A301, see [A301.md](A301.md) for everything you need: firmware downloads, version compatibility, and getting started with the API.

## REVLib

REVLib should be available in the vendor dependencies of WPILib VS Code, but you can also use this JSON URL directly:

```txt
https://software-metadata.revrobotics.com/REVLib-2027.json
```

[Offline Install](https://github.com/REVrobotics/REV-Software-Binaries/releases/download/revlib-2027.0.0-beta-1/REVLib-offline-v2027.0.0-beta-1.zip)

Refer to [WPILib Docs](https://docs.wpilib.org/en/latest/docs/software/vscode-overview/3rd-party-libraries.html) about installing 3rd party libraries.

> [!IMPORTANT]
> REVLib 2027.0.0-beta-1 requires WPILib 2027.1-1 or later

> [!NOTE]
> REVLib version requirements for A301 firmware are listed in [A301.md](A301.md).

<details>
<summary>Changelog</summary>

### REVLib v2027.0.0-beta-1

#### Major Changes

- [REVLib] Updates to WPILib 2027.1
- [REVLib] Adds Windows ARM64 (`windowsarm64`) builds
- [SPARK] Adds support for SPARK Lite: `SparkLite`, `SparkLiteConfig`, and `SparkLiteConfigAccessor`
  - Configuring a feature or feedback sensor that SPARK Lite does not have returns `kParamUnsupportedByDevice` or `kFeedbackSensorUnsupportedByDevice`
- [SPARK] Reworks simulation to run the real SPARK firmware on WPILib's simulated CAN bus and clock.
  - Adds `REVPlant`: built-in flywheel, elevator, arm, and motor-shaft models, set with `SparkSim.setPlant()` and loaded with `setLoad()`
  - Adds `REVSim` for the shared simulated battery, CAN bus, sensor noise, and stepping
  - Adds `SensorNoise` and `SensorLink` to add noise to simulated sensors or drive them from another quantity
  - Adds `SparkSim.getState()` and `SparkSim.setBusFidelity()`
  - Adds `REVSimExtension` (JUnit) and `rev::sim::REVSimTest` (GoogleTest) for deterministic simulation tests
  - Adds REVLib device windows to WPILib's simulation GUI, and a websocket for external tools

#### Breaking Changes

- [REVLib] Removes `disable()` from SPARK and A301 devices, following its removal from WPILib's `MotorController`. Use `setThrottle(0)` or `stopMotor()` instead.
- [REVLib] Replaces the `Presets` classes with the `MotorPreset` and `EncoderPreset` enums
  - For example, `SparkMaxConfig.Presets.REV_NEO` is now `MotorPreset.kREV_NEO`
  - `REV_SplineEncoder` is now `kREV_MAXSplineEncoder`
- [SPARK] Moves features that SPARK Lite does not have from the `SparkBase` classes to the new `SparkExtended`, `SparkExtendedConfig`, and `SparkExtendedConfigAccessor`, which SPARK MAX and SPARK Flex use. Code that reaches these through a `SparkBase`, `SparkBaseConfig`, or `SparkBaseConfigAccessor` reference must use the `SparkExtended` equivalent.
  - Affects absolute encoders, analog sensors, limit switches, secondary current limits, and the smart current free limit and limit RPM
  - Call these config methods before any `SparkBaseConfig` method in a chain: `config.smartCurrentLimit(40, 20).inverted(true)`
- [SPARK] `SparkBaseConfig` can no longer be instantiated. Use `SparkMaxConfig`, `SparkFlexConfig`, or `SparkLiteConfig` instead.
- [SPARK] Changes `SparkSim` to work with the new simulation
  - Adds `iterate(AngularVelocity)` and `iterate(AngularVelocity, Angle)`, and deprecates `iterate(double, double, double)`, which now ignores `vbus` and `dt`. Tests must step WPILib's simulated time.
  - Removes `setAppliedOutput()`, `setPosition()`, `setVelocity()`, and `setMotorCurrent()`
  - Deprecates getters such as `getAppliedOutput()` and `getVelocity()`. Read these values from the SPARK itself instead.
  - A simulated SPARK with no model now spins its motor's bare shaft when commanded. Use `REVPlant.none()` to keep it still.
- [SPARK] Removes `SparkSimFaultManager`, `NoiseGenerator`, and `MovingAverageFilterSim`
- [SPARK] Removes simulated sensor methods that did not reach the device: `setInverted()`, `getInverted()`, `setZeroOffset()`, `getZeroOffset()`, `SparkLimitSwitchSim.getEnabled()`, and `SparkAnalogSensorSim`'s `setPosition()`, `setVelocity()`, and `iterate()`

#### Other Changes

- [SPARK] `configureAsync()` now returns an error when the configuration is invalid for the device, instead of `kOk`
- [SPARK] `apply()` on SPARK configs now returns the config's own type, fixing chained calls that silently dropped settings
- [SPARK] Fixes `measurementPeriod()` on `AlternateEncoderConfig` and `ExternalEncoderConfig` applying half the requested period. Remove any workaround that doubled the value.
- [SPARK] Fixes deprecated `AbsoluteEncoderConfig.zeroCentered(false)` enabling zero centering
- [SPARK] Java: Fixes `SparkAnalogSensor.getVelocity()` returning the voltage instead of the velocity
- [SPARK] Fixes status frames still being polled after a SPARK is closed
- [SPARK] Fixes leaked resources when a SPARK constructor throws
- [Encoder] Adds `dutyCycleRangeOffset()` to `DetachedEncoderConfig` and deprecates `dutyCycleZeroCentered()`
- [Encoder] Adds absolute encoder average depth configuration to `DetachedEncoderConfig`
- [Encoder] Java: Adds `DetachedEncoderAccessor.getCountsPerRevolution()` and `DetachedEncoder.Faults.hasReset`
- [Encoder] Java: Fixes `DetachedEncoderAccessor.getVelocityAverageDepth()` returning the absolute encoder's average depth
- [Encoder] Fixes the hardware major version reported by `getFirmwareVersion()`
- [Encoder] Refreshes cached status periods when the device's configuration changes
- [Servo Hub] Java: Fixes `getStickyWarnings()` and `hasStickyWarning()` reporting active warnings instead of sticky ones
- [Servo Hub] C++: Fixes `ServoHubConfigAccessor::channel()` returning the first Servo Hub's channels when using more than one
- [Servo Hub] Fixes `ServoHubSimFaultManager` not applying most simulated faults and warnings
- [StatusLogger] Logs the simulated CAN bus in simulation once `start()` is called
- [REVLib] Fixes error messages accumulating every earlier error
- [REVLib] Fixes a deadlock when a device is destroyed while an error is being printed

### REVLib v2027.0.0-alpha-9

- [REVLib] Desktop drivers for macOS are now universal binaries (x86-64 and Apple Silicon)
- [StatusLogger] Writes REVLOG format version 2, featuring a number of fixes, changes, additions, and optimizations. Requires `@rev-robotics/revlog-converter` 2.0.0 or newer (or an AdvantageScope release that bundles it) to open
- [SPARK] Re-adds ClosedLoopConfig.positionWrappingMinInput, ClosedLoopConfig.positionWrappingMaxInput, and ClosedLoopConfig.positionWrappingInputRange, now in rotations of the feedback sensor. Requires SPARK firmware with configurable wrap bounds.
- [REVLib] Fixes dangling pointer/memory leak in the JNI layer
- [REVLib] Fixes CAN receive buffer overflow on HAL errors

### REVLib v2027.0.0-alpha-8

- [A301] Fixes construction segfault when specifying a Motioncore port
- [A301] Implements some simulation in the driver
- [REVLib] Fixes alpha-7 read timeouts

### REVLib v2027.0.0-alpha-7

- [REVLib] Updates to WPILib 2027 Alpha 7
- [REVLib] Device constructors now take the WPILib CANPort enum instead of a raw int for the CAN bus ID
- [REVLib] Renames getBusId() to getCanPort()
- [A301] Updates CAN specs and fixes inversion. Requires latest A301 firmware.
- [SPARK] Deprecates AbsoluteEncoderConfig.zeroCentered(). Use rangeOffset() instead.
- [SPARK] Removes hall sensor velocity averaging configurations in favor of new firmware filtering system
- [SPARK] Adjusts default encoder average depth to 8 and sample delta to 20
- [REVLib] Removes Conversion Factors in SPARKs and MAXSplineEncoder
- [SPARK] Removes ClosedLoopConfig.positionWrappingMinInput, ClosedLoopConfig.positionWrappingMaxInput, and ClosedLoopConfig.positionWrappingInputRange
- [REVLib] C++ - Replace usage of fmt library with std

### REVLib v2027.0.0-alpha-6

- [A301] Java: Fixes setCurrent()

### REVLib v2027.0.0-alpha-5

- [REVLib] Java: Fixes crash in getPeriodicStatus8()
- [A301] Adds IdleMode getter and setter
- [A301] Fixes inconsistencies when inverted
- [A301] Adds a busId-only constructor to C++
- [A301/SPARK] Adds ability to modify the absolute position range about zero -- (-1.0, 0] to [0, 1.0)

### REVLib v2027.0.0-alpha-4

- [REVLib] Removes deprecated functions
- [REVLib] Fixes links in documentation
- [REVLib] Fixes Sim classes to include CAN Bus ID in name
- [A301] - Adds new A301-specific CAN specifications
- [A301] - Removed isContinuous argument from setAbsolutePosition(); replaced with (En/Dis)ableAbsolutePositionContinuousInput()
- [A301] - Adds a setRelativePositionWithSpeed() and setAbsolutePositionWithSpeed() to run position closed loop control with a speed constraint
- [A301] - Updates A301(int busId) constructor to autodetect the device ID instead of requiring the device to be the factory default value of 3

### REVLib v2027.0.0-alpha-3

- [A301] Adds setRelativeEncoderPosition()
- [A301] Fixes setInverted() and getInverted()
- [ServoHub] Fixes internal crash when calling Status getters
- [A301] Renames getOutputCurrent() to getMotorCurrent()

### REVLib v2027.0.0-alpha-2

- [A301] Adds support for A301
- [REVLib] Java/C++: Creates a Signal wrapper type for signals, allowing a user to know if a value is outdated. This is a breaking change and will require user code to call `.get()` / `.get(default)` in Java or `Get()` in C++. User code can query `.isValid()` in Java or `IsValid()` in C++ to know whether the value is recent.

### REVLib v2027.0.0-alpha-1

- [REVLib] Adds support for Systemcore and the WPILib 2027 alpha
- [SPARK, Servo Hub] Adds `busId` parameter to class constructor to specify which CAN bus the device is on

</details>

## Hardware Client 2

REV Hardware Client 2 (RHC2) is used to configure, update, and test REV devices. Download the desktop client here: [RHC2 for Desktop](https://rhc2.revrobotics.com/download/download.html)

### Installing on Systemcore

RHC2 can also run directly on Systemcore, giving you access to the devices connected to it.

#### From the desktop client (recommended)

With your computer connected to the Systemcore (via ethernet, wifi, or usb-c), open the "Local Devices" menu in the desktop client and click "Install" next to your Systemcore:

![rhc2 systemcore install](img/rhc2_systemcore_install.png)

After installing, open the same menu and click "Connect" to use the Systemcore's RHC2 from your desktop client. Alternatively, access the Systemcore's RHC2 webpage from its homepage.

#### Manual install

Download the [RHC2 IPK for Systemcore](https://rhc2.revrobotics.com/download/debian/rev-robotics-rev-hardware-client_1.6.1_arm64.ipk), then click "Add Package" on the home screen of Systemcore and select the file. It will take a minute or so to start up.

<details>
<summary>Changelog</summary>

## RHC2 1.6.1

- Improves FTC device detection reliability
- Fixes the application not starting on Linux after installing the .deb
- Fixes SPARK Lite showing up as an A301 when in bootloader mode
- Fixes Expansion Hub firmware version sometimes showing as N/A
- Fixes failed Expansion Hub firmware updates over USB showing as complete
- Fixes keyboard navigation not working within FTC Log Viewer utility

## RHC2 1.6.0

- Adds support for SPARK Lite
- Adds CAN Monitor utility for inspecting raw CAN traffic
- Adds a setpoint monitor to the SPARK and A301 run tabs to display data without using the Telemetry tab
- Adds shortcuts to jump to relevant parts of the app to improve quality of life
- Adds restore defaults button to the A301 configuration tab
- Adds configuration import/export to the A301 configuration tab
- Fixes FTC device cards not showing the "Update Available" badge until the device drawer is opened
- Fixes the update button showing "Install" instead of "Re-install" when the current and selected firmware versions are the same
- Fixes Systemcore showing up as a roboRIO
- Fixes a white border appearing around the window when opening a device on Windows

## RHC2 1.5.0

- Switches from JCEF to Electron for the desktop application for various general improvements:
  - Adds option to match application theme with system theme
  - Improves UI redrawing when resizing the window
  - Improves startup time
  - Improves splash screen
  - Improves experience when trying to open a second instance of the application by focusing the first instance
  - Fixes user getting flashbanged on startup if application is set to dark mode

## RHC2 1.4.7

- Adds a System theme option that follows the computer's light/dark mode
- Improves the remote connection menu
- Improves CPU and memory usage on Systemcore while idle
- Changes the default theme to dark mode
- Changes startup to always open on local devices instead of reconnecting to the last remote host
- Changes update, release notes, DFU driver, and remote version prompts to notifications instead of popups
- Changes the update prompt on Systemcore connected to the internet to show manual update instructions instead of failing silently
- Fixes Driver Station and Robot Controller app updates failing when downgrading or replacing a differently signed app

## RHC2 1.4.6

- Adds Control Hub, Driver Hub, and Android phone logs to issue reports (optional)
- Fixes Expansion Hub firmware updates failing on macOS
- Fixes Expansion Hubs appearing twice on macOS

## RHC2 1.4.5

- Adds parameter refresh mechanism when configuration is changed externally e.g. via a robot program or mode button press for SPARK, MAXSpline Encoder, and A301 (requires compatible firmware)
- Fixes downloads and issue reports failing on Windows computers whose network filter or security software inspects HTTPS
- Fixes Control Hub not being detected when its active robot configuration includes an Expansion Hub that isn't connected
- Fixes the app being unable to connect to REV USB devices such as SPARK MAX on Linux unless the user was in the dialout group
- Fixes crash when opening a MAXSpline Encoder with 1.1.0 firmware

## RHC2 1.4.4

- Adds offline firmware packs (FRC/FTC, latest or all public versions) to the download page, kept up to date with each firmware release, and an Import Pack button on the Downloads page to install them without internet
- Adds support for installing the Robot Controller app on Android phones
- Improves MAXSpline Encoder and CAN Encoder Adapter configuration
- Removes conversion factors to match SPARK and encoder firmware
- Fixes Android phones always being labeled as a Driver Station

## RHC2 1.4.3

- Fixes app crashing on startup on Intel Macs
- Renames Expansion Hub Firmware to Expansion/Control Hub Firmware
- Displays Robot Controller and Driver Station app versions in major.minor format

## RHC2 1.4.2

- Adds download location prompt for download actions from Control Hub's Robot Controller Console
- Improves recovery of wireless Control Hub connections after a Wi-Fi drop

## RHC2 1.4.1

- Adds a prompt on startup when an update is available, with the option to update now, on exit, or ignore it
- Adds a prompt on startup showing the changelog after the app has been updated
- Adds visualizer for absolute encoder utility
- Add inversion configuration to A301
- Adds support for opening the update manager directly from a device's update tab to enable updating multiple devices of the same type
- Uses Control Hub's friendly name in device list
- Improves general experience with the FTC Log Viewer
- Updates the supported devices list on the About page to reflect all currently supported devices
- Fixes UI crash on Systemcore
- Fixes Robot Controller Console not working as expected for Control Hubs connected over USB
- Fixes Expansion Hub firmware version not showing up for Control Hub devices
- Fixes Control Hub menu labels being illegible in light mode
- Fixes false positive error toast when attempting to run an A301

## [1.4.0]

- Adds controller support for running motors
- Adds auto-fetching latest releases on startup
- Adds toast to show when an action failed due to being in read-only mode
- Adds setpoint presets to A301/SPARK run pages
- Adds FTC Log Viewer
- Fixes crash when adding closed loop control telemetry for a SPARK
- Fixes reset safe parameters showing the incorrect number of changes made
- Fixes run multiple checkbox not working with A301
- Fixes moving app to applications folder on macOS
- Fixes selecting an A301 opening a SPARK with the same CAN ID on the same bus

## RHC2 1.3.1

- Fixes crash on run tab with A301 on versions before prerelease 16

## RHC2 1.3.0

- Adds support for connecting to a remote RHC2 instance (like Systemcore) from a desktop client
- Adds support for installing/updating a Systemcore's RHC2 from the desktop client
- Adds ability for leader to release control and read only-clients to claim control
- Adds a prompt for Windows users to install DFU drivers if none are found
- Adds support for A301's absolute range offset parameter
- Adds tooltip and animation for identify button
- Improves robustness of leader/reader mechanism when clients disconnect
- Updates robot program override to only be controlled by the leader
- Fixes Systemcore serving a stale, cached UI after an update. You will need to empty cache and refresh the UI for this to take effect.
- Fixes frontend crash when downloads database file gets corrupted, particularly on Systemcore
- Fixes sorting of Motioncore buses in telemetry tab

## RHC2 1.2.1

- Adds support for new A301 CAN specification introduced in firmware version 27.0.0-prerelease.15
- Adds ability to specify a speed for position control in A301's run utility
- Adds a toggle on the Motioncore card to override the robot program to run motors without a driver station
- Adds gearbox and motor health status cards for A301
- Fixes devices not showing up on the Hardware page in Safari

## RHC2 1.2.0

- Adds support for REV FTC devices (Control Hub, Expansion Hub, Driver Hub, Driver Station Phone)
- Adds support for CAN Encoder Adapter
- Adds search bar for signals on Telemetry page
- Adds search bar for SPARK configuration tab
- Adds relative encoder utility to MAXSpline Encoder
- Fixes sidebar on telemetry expanding when a device has an alert in either run tab
- Fixes issue reporting
- Fixes issue where signals would freeze after closing a device
- Fixes issue with A301 CAN ID change not persisting
- Fixes issue where firmware versions sometimes do not populate in the update page

### Known Issues

- When connecting to a Control Hub via Wi-Fi, no other computer will be able to see the Control Hub until it is power cycled. The same laptop can continue to see and use the Control Hub even if it reconnects or RHC2 is reopened.

## RHC2 1.1.1

- Adds missing applied output signal for A301
- Adds indicator to navigation bar to show whether you are in read-only mode
- Improves startup time
- Improves CPU and memory utilization during runtime
- Improves leader/reader behavior
- Improves download page
- Improves update progress status display
- Fixes update progress status when updating multiple devices across separate buses

### RHC2 1.1.0

- Adds support for A301
- Adds support for Linux Arm64
- Adds support for multiple separate CAN buses
- Adds support for updating the bootloader of supported devices
- Adds support for devices connected via Motioncore when running on Systemcore
- Adds relative encoder utility for resetting relative position
- Improves SPARK setpoint handling to minimize interfering with a connected robot's setpoint commands
- Fixes issue where SPARKs with pre-2025 firmware are not detected on the CAN bus

</details>

## Firmware

### A301

A301 firmware downloads, update instructions, and the firmware changelog can be found in [A301.md](A301.md).

### SPARK MAX and SPARK Flex

SPARK MAX and SPARK Flex firmware `v27.0.1` can be installed through RHC2, or downloaded directly:

- [SPARK MAX v27.0.1](https://github.com/REVrobotics/REV-Software-Binaries/releases/download/sm-27.0.1/spark_max_27_0_1.dfu)
- [SPARK Flex v27.0.1](https://github.com/REVrobotics/REV-Software-Binaries/releases/download/sf-27.0.1/spark_flex_27_0_1.dfu)

<details>
<summary>Changelog</summary>

#### SPARK MAX and SPARK Flex v27.0.1

- (SPARK MAX only) Fixes Status 8 (setpoint) and Status 9 (MAXMotion setpoint) not turning on when requested by REVLib, which caused "Message not found" errors when reading the setpoint unless the frame was set to always on
- Fixes MAXMotion Position Control briefly driving the wrong way, then snapping back to the setpoint, when a new motion starts while moving toward a lower setpoint at or above the max velocity
- Fixes MAXMotion Position Control running past the setpoint and jumping back when the motor is moving too fast to stop before it. It now slows down, comes back, and settles on the setpoint

#### SPARK MAX and SPARK Flex v27.0.0

- Removes the position and velocity conversion factor parameters for all sensors. Positions are now reported in native sensor units (rotations for encoders, volts for the analog sensor) and velocities in units per minute
- Position PID Min/Max Input (the position PID wrap range) is now in rotations of the feedback sensor instead of conversion factor units
- Removes the duty cycle zero centered and mode parameters, and adds a duty cycle range offset parameter to shift the reported duty cycle value within [-1, 1)
- Adds a 4-bit Config Generation counter to Status 1 (bits 49-52) that advances whenever any parameter changes, so host tools can detect and refetch changed configuration
- (SPARK MAX only) Reworks hall sensor velocity filtering for improved responsiveness and reduced noise. Removes the hall averaging configuration parameters
- Changes the default encoder CPR to 8192
- Changes the default encoder average depth to 8 and sample delta to 20
- Fixes follower mode applied output running approximately 1% slower than the leader
- Fixes follower mode voltage compensating the applied output twice when voltage compensation is enabled on both the leader and follower
- Fixes a case where setpoints aren't accepted through USB
- Fixes kS causing motor output when the velocity setpoint is 0
- (SPARK MAX only) Fixes closed loop control using the wrong sensor after a reboot when the closed loop sensor is not the main encoder and idle mode is brake, the motor is inverted, or the control type is not duty cycle

</details>

### MAXSpline Encoder

MAXSpline Encoder firmware `v1.1.0` can be installed through RHC2, or downloaded directly:

- [MAXSpline Encoder v1.1.0](https://github.com/REVrobotics/REV-Software-Binaries/releases/download/spline-1.1.0/SplineEncoder_1_1_0.dfu)

<details>
<summary>Changelog</summary>

#### MAXSpline Encoder v1.1.0

- Removes the angle, position, and velocity conversion factors and their commands
- Replaces zero-centered mode with a range offset (-0.5 to +0.5) that shifts the absolute angle output window
  - Existing zero-centered settings are converted to the equivalent range offset on update
- Status 1 is now 3 bytes and reports the config generation, which steps whenever a parameter changes
- Fixes 'Set Absolute Averaging Depth' rejecting valid requests
- Improves handling of queued CAN commands

</details>

### Other Devices

These devices do not have 2027 firmware yet. Use the latest 2026 release, which can be installed through RHC2:

- Power Distribution Hub: `v26.1.4`
- Pneumatic Hub: `v26.1.4`
- Servo Hub: `v26.1.4`
