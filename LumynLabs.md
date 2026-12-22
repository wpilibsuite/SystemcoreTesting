# Lumyn Labs Beta Software for 2027

> [!NOTE]
> Full documentation and migration notes are available at [docs.lumynlabs.com](https://docs.lumynlabs.com).

## Requirements

> [!IMPORTANT]
> During beta, breaking changes can happen between releases. Check the version compatibility below and review the changelogs before updating.

### WPILib to LumynLabs

- WPILib `2027.1-1.0-beta`
  - LumynLabs `v2027.1.0-beta-1`
- WPILib `2027.0.0-alpha-8`
  - LumynLabs `v2027.0.0-alpha-1` to `v2027.0.0-alpha-3`

### LumynLabs to Firmware

- `v2027.1.0-beta-1` and `v2027.0.0-alpha-1` to `v2027.0.0-alpha-3`
  - ConnectorX and ConnectorX Animate firmware `v4.4.0` or later (`v4.5.1` recommended; `v4.5.0` or later is required for `.lla` image sequence uploads from Lumyn Studio and vertical matrix text scrolling)

## LumynLabs

LumynLabs should be available in the vendor dependencies of WPILib VS Code, but you can also use this JSON URL directly:

```txt
https://packages.lumynlabs.com/LumynLabs.json
```

Refer to [WPILib Docs](https://docs.wpilib.org/en/latest/docs/software/vscode-overview/3rd-party-libraries.html) about installing 3rd party libraries.

<details>
<summary>Changelog</summary>

### LumynLabs v2027.1.0-beta-1

- Updates to WPILib `2027.1-1.0-beta`
- Removes `UARTPort` and `Connect(UARTPort, ...)` in Java and C++ (Systemcore has no UART port)
- Updates SimGUI light theme to render LEDs on a dark panel so white and dim LEDs stay visible

### LumynLabs v2027.0.0-alpha-3

- [Java] Builder chains now send only when `.Execute()` is called (`.RunOnce(...)` sets one-shot mode only)
- [Java] Renames methods to PascalCase (`ForTeam`, `IsDone`, `OnUpdate`, `CreateDirectLED`; 2026 spellings remain deprecated for 2027) and moves configuration to `new ConfigBuilder()`
- [Java/C++] Removes the 2026 direct LED calls that take a zone or group ID (`SetAnimation`, `SetGroupAnimation`, `SetText`, `SetGroupText`, `SetImageSequence`, `SetGroupImageSequence`)
- [C++] Renames module and builder methods to PascalCase (`OnUpdate`, `Start`, `Stop`, `Get`, `Execute`) and updates `RegisterModule` to take a payload-only callback (old spellings remain deprecated)
- [Sim] Simulates each connected board independently with its own LEDs, module readings, and saved configuration
- [Driver] Fixes late heartbeat disconnects, `RequestConfig` over 4 KB on USB, per-device alert isolation, and module data arriving during registration

### LumynLabs v2027.0.0-alpha-2

- Adds `SetLumynAnimation` for `.lla` animation files on zones and groups (requires firmware `v4.3.0` or later)
- Deprecates `SetImageSequence`, `ImageSequenceBuilder`, and `ConfigBuilder` bitmap methods
- Fixes high CPU usage when a board is unplugged from Systemcore and crashes when data arrives during disconnect

### LumynLabs v2027.0.0-alpha-1

- Adds support for Systemcore and WPILib `2027.0.0-alpha-8`
- Updates Java and C++ APIs to WPILib 2027 types (`org.wpilib.util.Color`, `org.wpilib.units`, `wpi::util::Color`, `wpi::units`)
- Makes `Connect(USBPort)`, `ApplyConfiguration` (returns `ConfigResult`), and `RequestConfig` (returns `RequestedConfig`) non-blocking
- Removes `lumyn::internal` headers from the public C++ API and `lumyn::connection::toHalSerialPort`
- Updates device alerts to WPILib 2027 alert levels and adds `ModuleHandle` for `RegisterModule`/`UnregisterModule`

</details>

## Lumyn Studio

[Lumyn Studio (Web)](https://studio.lumynlabs.com) - Connect over USB in a Chromium-based browser to configure devices, test animations in LED Commander, inspect live module readings, and update firmware.

A Systemcore IPK package for running Lumyn Studio directly on Systemcore is coming soon.

<details>
<summary>Changelog</summary>

### Lumyn Studio 4.8.1

- Updates generated Java and C++ examples on the Code page to use WPILib 2027 Beta 1 mode callbacks (`teleopStart()`, `disabledStart()`, etc.)

### Lumyn Studio 4.8.0

- Adds multi-computer configuration sync with side-by-side diffs and per-device upload/import History
- Combines live module graphs, latest values, JSON messages, and the Send pane in the Modules tab
- Fixes Code page output for the 2027 SDKs, duplicate zone/module ID validation, and image sequence sync across multiple matrix sizes

### Lumyn Studio 4.7.0

- Adds up and down matrix text scrolling in LED Commander (requires firmware `v4.5.0` or later)
- Switches image sequence uploads and exports to `.lla` Lumyn animation files only

</details>

## Firmware

ConnectorX and ConnectorX Animate firmware `v4.5.1` can be installed through Lumyn Studio, or downloaded directly:

- [ConnectorX v4.5.1](https://github.com/Lumyn-Labs/Releases/releases/download/fw/v4.5.1/connectorx-v4.5.1.uf2)
- [ConnectorX Animate v4.5.1](https://github.com/Lumyn-Labs/Releases/releases/download/fw/v4.5.1/connectorx-animate-v4.5.1.uf2)

<details>
<summary>Changelog</summary>

### ConnectorX and ConnectorX Animate v4.5.1

- Maintenance release with no protocol or compatibility changes

### ConnectorX and ConnectorX Animate v4.5.0

- Adds vertical (`Up` and `Down`) matrix text scrolling
- Maps `SetImageSequence` to play a matching `.lla` Lumyn animation file when present on the board
- Updates matrix text fonts and fixes upright orientation and scroll direction
- Fixes `.lla` playback on zigzag and column-wired matrices, frame timing, color accuracy, and restarts during file uploads
- Deprecates legacy bitmap image sequences

### ConnectorX and ConnectorX Animate v4.4.0

- Adds 11 built-in animations (37 total) and enables all 26 earlier animations on matrix zones
- Switches animation color blending to OKLab with color-corrected WS2812B output
- Applies uploaded configurations live without restarting the board and rejects invalid configurations while keeping the saved one
- Requires a FAT32 microSD card at boot and enforces module limits (five on ConnectorX, two on ConnectorX Animate)
- Adds crash reboot reporting and internal storage self-repair at boot

</details>

## Migrating from 2026

- Systemcore has no UART port. `UARTPort` and `Connect(UARTPort, ...)` are removed in `v2027.1.0-beta-1`; connect with `USBPort.kUSB1` or `USBPort.kUSB2` instead.
- Update WPILib types to 2027 packages: `org.wpilib.util.Color`, `org.wpilib.units`, and `org.wpilib.hardware.led.AddressableLEDBuffer` in Java; `wpi::util::Color` and `wpi::units::millisecond_t` in C++.
- Direct LED methods that take a zone or group ID (`SetAnimation`, `SetGroupAnimation`, `SetText`, `SetGroupText`, `SetImageSequence`, `SetGroupImageSequence`) are removed. Use the LED builders (`SetAnimation`, `SetText`, `SetLumynAnimation`) with `.ForZone(...)` or `.ForGroup(...)`. `SetColor` and `SetAnimationSequence` stay.
- In Java, end every LED builder chain with `.Execute()`. Calling `.RunOnce(...)` only sets one-shot mode and sends nothing on its own.
- `Connect`, `ApplyConfiguration` (returns `ConfigResult`), and `RequestConfig` (returns `RequestedConfig`) are non-blocking and return right away. Commands queued before the board connects go out in order once it connects.
- Java methods use PascalCase (`ForTeam`, `IsDone`, `OnUpdate`, `CreateDirectLED`; 2026 spellings are deprecated for 2027) and Java configuration uses `new ConfigBuilder()` instead of `LumynDeviceConfig.Builder()`. In C++, `lumyn::internal` names are removed in favor of public namespaces such as `lumyn::event::Event`, `lumyn::config::NetworkType`, and `lumyn::led::MatrixTextScrollDirection`.
- Boards running firmware `v4.4.0` or later require a FAT32 microSD card at boot and reject configurations with more modules than the board supports (five on ConnectorX, two on ConnectorX Animate).

### Basic Example

```java
// Java
var cx = new ConnectorXAnimate();
cx.Connect(USBPort.kUSB1);

cx.leds.SetAnimation(Animation.Fill)
    .ForZone("left-climber")
    .WithColor(new Color(new Color8Bit(0, 255, 0)))
    .Execute();
```

```cpp
// C++
lumyn::device::ConnectorXAnimate cx;
cx.Connect(lumyn::connection::USBPort::kUSB1);

cx.SetAnimation(lumyn::led::Animation::Fill)
    .ForZone("left-climber")
    .WithColor(wpi::util::Color{0, 255, 0});
```

See the [2027 upgrade guide](https://docs.lumynlabs.com/whats-new.html#upgrade-from-2026) and [full changelog](https://docs.lumynlabs.com/changelog.html) for complete details.
