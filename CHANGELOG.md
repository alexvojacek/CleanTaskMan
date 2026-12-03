# Changelog

## 0.7.2

- Connects valid readings across missing samples in logical CPU graphs so spikes and traces stay connected.

## 0.7.1

- Restores the saved Performance view on the first draw while Windows discovers the devices.
- Adds an opt-in setting to skip the End task confirmation.
- Opens the Windows Run dialog from the right-aligned Run new task button.
- Moves About and credits to Settings and removes the top-right overflow menu.
- Enables or disables supported startup entries and starts or stops eligible services from their row menus.

## 0.7.0

- First GitHub release of CleanTaskMan. Download a per-user Windows installer or the portable ZIP.
- The title bar and Windows app metadata use the Clean Task Manager name. The About dialog credits Reed, Morgan, and Alex.
- Reformatted the C++ source and tests for readability and added build and contribution instructions.

The Performance views show live CPU, memory, disk, network, and GPU activity. Run new task, Services Start and Stop, and startup item controls are still in development.

The app and installer are unsigned. The **Replace Task Manager** option starts off. If you enable it, turn it off before uninstalling the associated copy. The installer preserves your settings and window placement files.

The release passed the native UI, telemetry, and settings checks and an install, reinstall, and uninstall test on Windows 11 x64.
