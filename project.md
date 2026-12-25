# DietPi Project Documentation

## Overview

DietPi is an extremely lightweight Debian-based OS for single-board computers (SBCs). It is highly optimized for minimal CPU and RAM resource usage.

## Project Structure

- `dietpi/`: Contains the main DietPi scripts and tools.
  - `dietpi-config`: Feature-rich configuration tool.
  - `dietpi-software`: Tool to install optimized software titles.
  - `dietpi-update`: System update tool.
  - `func/`: Shared functions used by multiple scripts.
    - `dietpi-globals`: Core variables and functions.
- `rootfs/`: Contains the base file system structure and templates (e.g., `/etc`, `/var`).
- `dietpi.txt`: Main configuration file for automated installations.
- `CHANGELOG.txt`: History of changes and versions.

## Core Scripts

| Script | Path | Description |
| :--- | :--- | :--- |
| `dietpi-config` | `dietpi/dietpi-config` | System configuration (hardware, network, security, etc.). |
| `dietpi-software` | `dietpi/dietpi-software` | Installation and uninstallation of optimized software. |
| `dietpi-update` | `dietpi/dietpi-update` | Checks for and applies DietPi updates. |
| `dietpi-services` | `dietpi/dietpi-services` | Manages services and their priorities. |
| `dietpi-launcher` | `dietpi/dietpi-launcher` | A menu-driven launcher for all DietPi tools. |

## Function Libraries (dietpi/func/)

DietPi uses a library-driven approach where common functionality is moved to the `dietpi/func/` directory.

### dietpi-globals

This is the most critical file. It contains global variables, error handling, and common utility functions used by almost every other script.

Key functions in `dietpi-globals`:
- `G_INIT`: Initializes the script environment, handles concurrent execution (locking), and sets up exit traps.
- `G_DIETPI-NOTIFY`: A unified notification system for console output, supporting various levels (OK, FAILED, INFO, etc.) and processing animations.
- `G_CHECK_ROOT_USER`: Checks if the script is running with root privileges and offers to elevation via sudo if needed.
- `G_WHIP_*`: Standardized wrappers for `whiptail` to create consistent terminal-based user interfaces (menus, input boxes, message boxes).
- `G_EXEC`: A wrapper to execute commands with standardized logging and error handling.

### Other libraries
- `dietpi-set_hardware`: Functions to configure various hardware settings.
- `dietpi-set_software`: Functions to configure installed software.
- `dietpi-obtain_hw_model`: Detects the specific SBC hardware model and sets related hardware variables.

## Software Management (dietpi-software)

`dietpi-software` is a central tool for managing software on DietPi. It uses a database of software titles defined within the script itself.

### Software Title Definition

Each software title is defined in the `Software_Arrays_Init` function using several associative arrays:

- `aSOFTWARE_NAME[$software_id]`: Human-readable name of the software.
- `aSOFTWARE_DESC[$software_id]`: Short description.
- `aSOFTWARE_CATX[$software_id]`: Category ID.
- `aSOFTWARE_DOCS[$software_id]`: Link to documentation.
- `aSOFTWARE_DEPS[$software_id]`: Space-separated list of dependencies (other software IDs or special keywords like `webserver`).
- `aSOFTWARE_AVAIL_G_*`: Constraints for hardware models, architectures, or Debian distributions.

Example:
```bash
software_id=23
aSOFTWARE_NAME[$software_id]='LXDE'
aSOFTWARE_DESC[$software_id]='ultra lightweight desktop'
aSOFTWARE_CATX[$software_id]=0
aSOFTWARE_DOCS[$software_id]='https://dietpi.com/docs/software/desktop/#lxde'
aSOFTWARE_DEPS[$software_id]='5 6 browser'
```

## Configuration Tool (dietpi-config)

`dietpi-config` is a comprehensive configuration tool for the system. It is structured as a series of nested menus.

### Menu Navigation (TARGETMENUID)

The script uses a global variable `TARGETMENUID` to track the current menu. Each menu is implemented as a function.
- The `Menu_Main` function (ID 0) is the entry point.
- Most functions handle user input via `G_WHIP_MENU` and then set `TARGETMENUID` to the ID of the next menu.
- A `Back_or_Exit` function manages returning to parent menus or exiting the tool.

### Hardware-Specific Logic

`dietpi-config` contains extensive logic to show or hide options based on the detected hardware (`G_HW_MODEL`). For example, Raspberry Pi specific options like GPU memory split or HDMI rotation are only shown when running on an RPi.

## Shared Logic and Scripts

- `dietpi-launcher`: A simple tool that provides a menu to launch other DietPi tools.
- `dietpi-update`: Handles the update process by checking the current version against the GitHub repository and applying patches.
- `dietpi-services`: Manages systemd services, allowing for easy starting, stopping, and priority adjustment (nice, affinity).

## Configuration (dietpi.txt)

The `dietpi.txt` file is the heart of DietPi's automation system. It allows for "unattended" installations where the OS is configured and software is installed without any user interaction.

### Automation Settings (`AUTO_SETUP_*`)

- `AUTO_SETUP_GLOBAL_PASSWORD`: Sets the initial password for `root` and `dietpi` users.
- `AUTO_SETUP_LOCALE`, `AUTO_SETUP_TIMEZONE`: Regional settings.
- `AUTO_SETUP_NET_*`: Ethernet and WiFi configuration.
- `AUTO_SETUP_AUTOMATED=1`: Enables the non-interactive first-run setup.
- `AUTO_SETUP_INSTALL_SOFTWARE_ID`: A space-separated list of software IDs to install automatically.

### Tool-Specific Settings

`dietpi.txt` also stores persistent settings for various DietPi tools:
- `CONFIG_CPU_GOVERNOR`, `CONFIG_CPU_MAX_FREQ`: Performance settings.
- `SOFTWARE_VNCSERVER_WIDTH`, `SOFTWARE_VNCSERVER_HEIGHT`: VNC configuration.
- `SOFTWARE_NEXTCLOUD_DATADIR`: Custom data directory for Nextcloud.

## Development Workflow

1.  **Shared Functions**: If you need a utility function, check `dietpi/func/dietpi-globals` first. If it doesn't exist, consider adding it there or in a more specific library in `dietpi/func/`.
2.  **New Software**: To add a new software title, update the `Software_Arrays_Init` function in `dietpi/dietpi-software`.
3.  **UI consistency**: Always use the `G_WHIP_*` functions for user interaction to ensure a consistent look and feel.
4.  **Hardware Awareness**: Use the `G_HW_MODEL` and `G_HW_ARCH` variables to tailor scripts for specific devices.
