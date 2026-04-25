# old

Vitals reads sensor data from the /sys directory. If sensor data exists, it will show it. A handful of motherboards do not provide metrics for voltage and/or fan. In this case, Vitals will not display data. Personally I have a Dell XPS 13 and cannot track voltage data.

Some laptop fans run at 0 RPM until your CPU heats up, in which case you can also turn off the option "Hide Zero Values", then log out and back in to Gnome Shell.

Most distributions have a command called `sensors` which will output the same information as Vitals. If you think you are missing a sensor, you can run `sensors-detect` to see if additional hardware is detected. If it is, log out of Gnome and back in for Vitals to see the changes.


# new 

Vitals reads sensor data from the /sys directory. If sensor data exists, it will show it. A handful of motherboards do not provide voltage and/or fan metrics out of the box. In these situations, you may need to run a sensor scan or load additional kernel modules.

# Scanning for available sensors

To see if your hardware is supported, you must have `lm-sensors` installed:

* Ubuntu/Debian: `sudo apt install lm-sensors`
* Fedora/Arch: `sudo dnf install lm_sensors`

Once installed, run `sudo sensors-detect` and answer "YES" to all prompts. This will attempt to identify your specific sensor chips. If new hardware is detected, log out of GNOME and back in for Vitals to see the changes.

# Loading additional kernel modules

For many modern motherboards (like X870E series), you may need to manually load specific kernel modules to expose voltage and fan data to the system:

* ASUS & ASRock: These often use the NCT6687 chip. Try loading the driver with `sudo modprobe nct6687`.
* Gigabyte: These often require the WMI driver. Try loading it with `sudo modprobe gigabyte-wmi`.

To make these changes permanent, add the module name to a new row/line in /etc/modules.

# Fan Monitoring

Some laptop fans run at 0 RPM until your CPU heats up. If your fan isn't showing, try turning off the "Hide Zero Values" option in Vitals settings, then log out and back in to Gnome Shell.

# new 2

Vitals reads sensor data from the `/sys` directory. If sensor data exists, it will show it. A handful of motherboards do not provide voltage and/or fan metrics out of the box. In these situations, you may need to run a sensor scan or load additional kernel modules.

## Scanning for available sensors

To see if your hardware is supported, you must have `lm-sensors` installed:

* **Ubuntu/Debian:** `sudo apt install lm-sensors`
* **Fedora/Arch:** `sudo dnf install lm_sensors`

Once installed, run `sudo sensors-detect` and answer "YES" to all prompts. This will attempt to identify your specific sensor chips. If new hardware is detected, log out of GNOME and back in for Vitals to see the changes.

## Loading additional kernel modules

For many modern motherboards (like X870E series), you may need to manually load specific kernel modules to expose voltage and fan data to the system:

* **ASUS & ASRock:** These often use the NCT6687 chip. Try loading the driver with `sudo modprobe nct6687`.
* **Gigabyte:** These often require the WMI driver. Try loading it with `sudo modprobe gigabyte-wmi`.

To make these changes permanent, add the module name to a new row/line in `/etc/modules`.

## Fan Monitoring

Some laptop fans run at 0 RPM until your CPU heats up. If your fan isn't showing, try turning off the "Hide Zero Values" option in Vitals settings, then log out and back in to Gnome Shell.