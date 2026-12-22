# Systemcore, Motioncore & A301 testing

This repository is for Alpha and Beta testing of the Systemcore, Motioncore, and A301.

Note that all updated documentation for 2027 WPILib changes, new features, etc. can be found on the '2027' version of the WPILib Docs site: https://docs.wpilib.org/en/latest/

> [!IMPORTANT]
> Software posted here is Alpha/Beta software, and is not compatible with the Control Hub or roboRIO.

[Systemcore Specification PDF](https://downloads.limelightvision.io/documents/systemcore_specifications_june15_2025_alpha.pdf)

[Systemcore Cables PDF](https://downloads.limelightvision.io/documents/systemcore_motioncore_cable_specifications.pdf)

[Systemcore CAD Download](https://docs.limelightvision.io/docs/resources/downloads#cad)

[A301 Details](A301.md)


## Alpha vs Beta/Production Systemcore units

Systemcore units originally shipped to teams during the initial FRC Alpha test are Alpha Systemcore units.  Units shipped to FTC Alpha testing teams are Beta Systemcore units. Units received by FRC teams either in the KOP or from FIRST are Production Systemcore units

| Alpha Systemcore | Beta Systemcore | Production Systemcore |
|---|---|---|
| ![SystemcoreTopHousing](https://ik.imagekit.io/llimi/controlsystem/tophousingcrop) | <img width="800" alt="image" src="https://github.com/user-attachments/assets/82149596-f0b2-470d-be5e-3c5dd2cd9cc0" /> | |

> [!NOTE]
> Alpha units do not have port labels:
> ![SystemcoreUnboxing](https://ik.imagekit.io/llimi/controlsystem/scunboxing.png)

## Alpha/Beta Software Directory

### Tooling

- [2027 Beta 1 WPILib Installer](https://github.com/wpilibsuite/allwpilib/releases/tag/v2027.1-1.0-beta)
- [2027 Driver Station](https://github.com/wpilibsuite/FirstDriverStation-Public)
- [OS Releases, Toolchain, Package Examples, Cross-Compilation Examples](https://github.com/LimelightVision/systemcore-os-public)
- Limelight Hardware Manager 2.0.13 - [Windows](https://downloads.limelightvision.io/software/LimelightHardwareManagerSetup2_0_13.exe) | [macOS (Apple Silicon)](https://downloads.limelightvision.io/software/LimelightHardwareManager-macOS-AppleSilicon2_0_13.dmg) | [macOS (Intel)](https://downloads.limelightvision.io/software/LimelightHardwareManager-macOS-Intel2_0_13.dmg) | [Linux x86_64 AppImage](https://downloads.limelightvision.io/software/LimelightHardwareManager-x86_64_2_0_13.AppImage.zip) | [Linux ARM64 AppImage BETA](https://downloads.limelightvision.io/software/LimelightHardwareManager-aarch64_2_0_13.AppImage.zip)


### Vendor Libraries

* [CTR Electronics Phoenix 6](CTR-Phoenix.md)
* [REV Robotics](REV.md)
* [AdvantageKit](AdvantageKit.md)
* [ChoreoLib](ChoreoLib.md)
* [PathPlannerLib](PathPlannerLib.md)
* [PhotonLib](PhotonVision.md)
* [ThriftyLib](ThriftyLib.md)
* [LimelightLib2](LimelightVision.md)
* [YASS (YAGSL/YAMS)](YASS.md)
* [Grapple Robotics](Grapple.md)
* [Redux Robotics](Redux.md)
* [Lumyn Labs](LumynLabs.md)

### Other

* [AdvantageScope 2027 Beta](AdvantageScope.md)
* [Elastic 2027 Alpha](Elastic.md)

### Software Compatibility

| Systemcore Alpha/Beta Image Version | WPILib | NI Driver Station | 2027 Driver Station |
|---:|---|---|---|
| <= 9 | v2027.0.0-alpha-1 or v2027.0.0-alpha-2 | Compatible | Not compatible |
|10-13 |  v2027.0.0-alpha-5/6 | Compatible\* | Compatible |
| >= 14 | >= v2027.0.0-alpha-7/8 | Compatible\* | Compatible |
| = 2027.1.x | = v2027.1-x.x | Not Compatible | Compatible |

\* The NI Driver Station will only function with Alpha images. Beta and later will require the 2027 Driver Station. Some newer Driver Station features (for example, OpMode selection and Alerts) are only available in the 2027 Driver Station and require Systemcore images >= 10 and WPILib >= v2027.0.0-alpha-5.

> [!IMPORTANT]
> If you plan to use Systemcore at an offseason event, check with the offseason event to see if the version of FMS they are using is compatible with the FIRST Driver Station or not.

#### Third Party Library Compatibility by WPILib Version

| Library | WPILib v2027.0.0-alpha-2 | WPILib v2027.0.0-alpha-5/6 |  WPILib v2027.0.0-alpha-7/8 | WPILib 2027.1-1.x |
|---|---|---|---|---|
| CTRE Phoenix 6 | 25.90.0-alpha-1 or 25.90.0-alpha-2 | v26.50.0-alpha-1 | v26.70.0-alpha-2 | :x: |
| REVLib | v2027.0.0-alpha-1 | v2027.0.0-alpha-2 | v2027.0.0-alpha-7 | :x: |
| ReduxLib | v2027.0.0-alpha-2 | v2027.0.0-alpha-6 | v2027.0.0-alpha-7p1 | :x: |
| PathPlannerLib | 2027.0.0-alpha-2 | v2027.0.0-alpha-3 | v2027.0.0-alpha-4.1 | :x: |
| PhotonLib | 2027.0.0-alpha-2 | :x: | latest dev release | :x: |
| ChoreoLib | 2027.0.0-alpha-1 | :x: | v2027.0.0-alpha-3 | :x: |
| AdvantageKit | v27.0.0-alpha-3 | v27.0.0-alpha-4 | v27.0.0-alpha-5 to v27.0.0-alpha-7 | :x: |
| ThriftyLib | :x: | v2027.0.0-alpha-1 | 2027.0.0-alpha-5 | :x: |
| LimelightLib2 | LimelightHelpers | [LimelightLib-alpha-5-6](https://limelightvision.github.io/limelightlib-public/LimelightLib-alpha5-6.json) | [LimelightLib-alpha7](https://limelightvision.github.io/limelightlib-public/LimelightLib-alpha7.json) | Included in WPILib |
| YAMS | :x: | :x: | 2026.11.24 | :x: |
| YAGSL | :x: | :x: | 2026.11.24 | :x: |
| Grapple | :x: | :x: | 27.0.0 | :x: |
| Lumyn Labs | :x: | :x: | v2027.0.0-alpha-1 to v2027.0.0-alpha-3 | v2027.1.0-beta-1 |

- :x: — No compatible release currently available for this WPILib version.

## Known Issues:

| Issue | Affects Alpha Units | Affects Beta Units |  Affects SoCal Units | Affect Production Units
|---|---|---|---|---|
| Unreliable USB 3 Drive Mounting / USB 3 Instability | Yes | Yes | No | No
| Analog Input Values Gradually Rise | Yes | No | No | No
| Risk of stuck eMMC | Maybe | Maybe | Yes | No

https://docs.limelightvision.io/reports/systemcore-beta-emmc-failure

https://docs.limelightvision.io/reports/systemcore-beta-lockup

## Systemcore Quick Start

|  |  |
|-----------------------------------------------------|-----------------------|
| Built-in Wi-Fi Access Point SSID (pre image 17)     | `SYSTEMCORE`          |
| Built-in Wi-Fi Access Point Password (pre image 17) | `PASSWORD`            |
| Built-in Wi-Fi Access Point SSID (image 17+)        | `SYSTEMCORE-[RANDOM]` |
| Built-in Wi-Fi Access Point Password (image 17+)    | Check display         |
| Systemcore Wi-Fi Access Point IP                    | `172.30.0.1`          |
| Systemcore USB IP (Windows)                         | `172.26.0.1`          |
| Systemcore USB IP (Linux, Mac)                      | `172.27.0.1`          |
| Systemcore Ethernet IP                              | Check display         |
| Default User                                        | `systemcore`          |
| Default Password                                    | `systemcore`          |
| Default Mount Locations for USB Storage             | `/U`, `/V`, etc       |
| CAN Bus Interface Names                             | `can_s0` through `can_s4` for Systemcore, `can_d0` through `can_d19` for Motioncore |

### Powering On

For Alpha units, connect your Systemcore to your robot's power distribution board. We recommend the use of 18AWG wire with white Weidmuller ferrules.

> [!CAUTION]
> Do not use both power inputs on Alpha units (Bridge + Weidmuller) simultaneously.

For Beta units, the only way to power is through the MicroFit Pwr/Bridge port. If using Motioncore, connect the Pwr/Bridge port on Systemcore to the Bridge port on Motioncore using one of the provided Microfit cables. If using Expansion Hubs or raw power, use the MicroFit to XT30 cable included in your kit. (If you need raw wires, either cut off the XT30 or buy an XT30 extension cable off of Amazon and cut the wires off of that.)

> [!CAUTION]
> Do not use a regulator to power the device. It expects to receive battery voltage directly. Some regulators (such as the VRM) cannot provide enough power to the device under full load.

### Flashing OS Updates with the Web UI

If your Systemcore is running image 12 or later, you should flash your device using the web based OTA (over-the-air) update feature. To do this, follow these steps.

1. Download the latest .llupdate release from the [systemcore-os-public repository](https://github.com/LimelightVision/systemcore-os-public). Make sure to grab the correct one for your hardware revision. Alpha boards use Alpha images, Beta and Production boards use Beta images.
2. Navigate to the web dashboard at http://robot.local/configure
3. Scroll to the bottom. There will be a button to select the image to flash.
4. Once selected, the system will give you the option of what to save during the update. We recommend keeping everything.

See the [WPILIB Docs](https://docs.wpilib.org/en/latest/docs/zero-to-robot/step-3/imaging-your-systemcore.html) for more detailed instructions.

### Flashing OS Updates with Flash Mode (Backup/Before Image 12)
Update to the latest stable release of the Limelight Hardware Manager to get started.

For Alpha units, if the USB-C port is attached before power is applied, Systemcore will boot into flash mode.

For Beta/Production units, hold down the Config button while powering the unit with USB connected to boot Systemcore into flash mode.

[Systemcore Flash Tutorial Video (60s)](https://player.vimeo.com/video/1095423117)

1. Download the latest release from the [systemcore-os-public repository](https://github.com/LimelightVision/systemcore-os-public). Make sure to grab the correct one for your hardware revision. Alpha boards use Alpha images, Beta and Production boards use Beta images.
2. Make sure the latest Limelight Hardware Manager is installed (see [Tooling](#tooling) above)
3. Open Limelight Hardware Manager
3. Navigate to the Flash OS Tab
4. Boot Systemcore into Flash Mode (see [Flash Mode](#flash-mode) section above). You should see activity in the log window. If you don't see anything, click the 'reinstall drivers' button at .
5. Select an OS .zip or .img to flash, and wait for extraction to complete
6. Refresh drives and select the one marked as Limelight/Systemcore
7. Click the “Flash” Button after it starts flashing. Full system images will take several minutes to flash.
8. Once complete, remove USB and power from Systemcore


### Accessing the Web Interface and Setting Your Team Number

1. Boot Systemcore normally
2. Connect via USB-C, Ethernet, or Wi-Fi
3. Navigate to http://robot.local in a web browser
4. Configure your team number in the configuration tab, and click the red "Change Team Number" Button:
   ![](https://ik.imagekit.io/llimi/controlsystem/teamnumber.png)
5. Open the Driver Station software and configure it with a matching team number
6. The Driver Station should establish communications with Systemcore at this point:
   ![](https://ik.imagekit.io/llimi/controlsystem/dsconnectivity.png)

### Deploying Your First Robot Program to Systemcore (C++/Java)

1. Boot and establish connectivity with your Systemcore
2. Ensure WPILib 2027 has been installed
3. Open '2027 WPILib VS Code'
4. Make a new WPILib project as you normally would, and make sure to set the correct team number during the project creation step
5. Deploy the project as you normally would
6. The Driver Station should reflect the presence of robot code:
   ![](https://ik.imagekit.io/llimi/controlsystem/dscode.png)
7. You're now ready to enable.
8. After initial testing with this new, simple, project, you can return to VS Code and open existing robot projects, which should trigger the Importer to create new 2027 projects based on those existing projects.

### Deploying Your First Robot Program to Systemcore (Python)

See [RobotPy specific notes](robotpy.md)

### Exploring On-Robot Telemetry with Elastic and AdvantageScope

[Package Installation Tutorial Video (30s)](https://player.vimeo.com/video/1095497571)

1. Download the Elastic and AdvantageScope IPK packages.
2. Navigate to the web interface.
3. Click the "Add Package" card.
4. Install one package at a time.
5. Click the new "Elastic" or "AdvantageScope Lite" launch cards.
6. Use Elastic and AdvantageScope as you normally would. A quick way to add live telemetry to your robot is the use of the Telemetry API ```Telemetry.log("key",value);```.

> [!NOTE]
> Elastic and AdvantageScope Lite packages will soon be pre-baked into the OS.

### Enabling CANivore Support

[Package Installation Tutorial Video (30s)](https://player.vimeo.com/video/1095497571)

1. [Download the CANivore IPK package](CTR-Phoenix.md#downloads)
2. Navigate to the web interface
3. Click the "Add Package" card
4. Install the package

### Making Cables

[Systemcore Cables PDF](https://downloads.limelightvision.io/documents/systemcore_motioncore_cable_specifications.pdf)

### Transitioning from roboRIO
#### I2C

The I2C pinout does not match that of the roboRIO. Cables such as https://www.revrobotics.com/rev-11-1729/?searchid=4554778&search_query=4+wire+i2c will need to be modified - SCL and SDA will need to be swapped. The Systemcore pinout matches the Qwiic and Control/Expansion Hub pinout.

#### IO

On Alpha units, the IO signal pins have a 4.7K pulldown resistor. Limit switches will need to short the SIGNAL pin to the +3.3V pin on Systemcore.

On Beta and Production units, the IO signal pins have a pull-up configuration, matching the roboRIO and Control/Expansion Hub.
