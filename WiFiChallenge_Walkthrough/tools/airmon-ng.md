# airmon-ng

## Basic information

- **Download/installation URL:** https://www.aircrack-ng.org/downloads.html
- **Description:** Tool to enable monitor mode on wireless interfaces.

---

## Main parameters

Parameters with their corresponding description:

```
- start <interface> [channel]
Enables monitor mode on an interface and allows a channel to be specified. In the special case of Madwifi-ng, 'start' must be used on Wi-Fi interfaces and 'stop' on `ath` interfaces.

- start <interface> [frequency]
Enables monitor mode on an interface and allows a frequency in MHz to be specified. In the special case of Madwifi-ng, 'start' must be used on Wi-Fi interfaces and 'stop' on 'ath' interfaces.

- stop <interface>
Disables monitor mode and returns to managed mode, except with Madwifi-ng, where it removes the virtual 'ath' interface.

- check [kill]
Shows all the programs that may interfere with the wireless card. If 'kill' is specified, it will try to terminate them all.

- --verbose
Increases the level of detail of the output to show additional useful information that is normally not needed for normal operations.

- --debug
Increases the level of detail up to debug mode to help diagnose 'airmon-ng' errors.

- --elite
Prevents 'airmon-ng' from removing interfaces. Its use is discouraged because this behaviour is known to be problematic and voids support from the Aircrack-ng team.
```

---

## Usage examples

In challenge 01:
```
sudo airmon-ng start wlan0
```

---
