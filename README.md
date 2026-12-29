# Galileo Motion Control Firmware

Firmware update packages for Galileo C1, C1W, E1, and E1W quadruped robots. Each archive contains the motion control software and supporting ARM64 packages for the hardware build listed below.

## Choose your package

Find the matching `.tar.gz` file under **Assets** on the [Releases page](https://github.com/GalileoRoboticsHQ/galileo-motion-firmware/releases). Match both the robot model and hardware build before you update.

| Robot model | Bundle version | Hardware build | Firmware archive |
| --- | --- | --- | --- |
| C1 | 2.0.38 | `grq05-v1d2-default` | `galileo-inter_2.0.38_release_grq05-v1d2-default_arm64.tar.gz` |
| C1W | 2.0.26 | `grq05w-v1d2-default` | `galileo-inter_2.0.26_release_grq05w-v1d2-default_arm64.tar.gz` |
| E1 | 2.0.21 | `grq20-v2d6-default` | `galileo-inter_2.0.21_release_grq20-v2d6-default_arm64.tar.gz` |
| E1W | 2.0.19 | `grq20w-v2d6-default` | `galileo-inter_2.0.19_release_grq20w-v2d6-default_arm64.tar.gz` |

C1 and C1W use different hardware builds. The same applies to E1 and E1W. If you cannot verify your hardware build, check with Galileo Robotics support before installing.

## Selected changes

These highlights describe the component builds included in each bundle.

| Model | Highlights |
| --- | --- |
| C1 | Added a low-speed response function in the motion controller. Updated the web interface layout and rendering, version lookup, and joint firmware update workflow. |
| C1W | Added a medium-speed motion policy. Updated the web interface layout and rendering, version lookup, and joint firmware update workflow. |
| E1 | Fixed joint disconnect detection and corrected the joint labels used for temperature readings in black-box CSV exports. |
| E1W | Fixed joint disconnect detection and improved log messages under poor network conditions. |

## Verify and install

1. Download the firmware archive and `SHA256SUMS.txt` from the same release. On Linux, keep both files in the same directory and run `sha256sum --check --ignore-missing SHA256SUMS.txt`. Confirm that your archive is listed as `OK`.
2. Keep the robot stationary and take it out of operation before starting the update. Use the update procedure for your model. For manual installation, extract the archive to a dedicated directory on the robot and keep the included `.deb` files beside `install.sh`.
3. Check the installation output and verify the reported firmware version before returning the robot to operation. The installer behavior differs by model:

| Models | Installer behavior |
| --- | --- |
| C1 and C1W | The bundled installer updates packages locally and verifies that required packages are installed at the expected versions. The web updater restarts the robot service after installation. For manual updates, follow the model's service restart procedure. |
| E1 and E1W | The bundled installer removes existing Galileo packages before installing replacements. Run it from the extracted package directory if your update procedure calls for a manual install. Review the result for each package because the final completion message can appear even when an individual package fails. |

For application development, see the [Galileo Motion SDK](https://github.com/GalileoRoboticsHQ/galileo-motion-sdk).
