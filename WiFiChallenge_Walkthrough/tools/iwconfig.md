# iwconfig

## Basic information

- **Download/installation URL:** https://www.onworks.net/software/app-auto-iwconfig
- **Description:** Tool to configure and query information or parameters of wireless network interfaces. It allows viewing or modifying them.

---

## Main parameters

Parameters with their corresponding description:

```
<interface>
Specifies the wireless interface on which to query or apply the configuration.

mode <mode>
Sets the operating mode of the interface, such as 'Managed' for a normal connection or 'Monitor' to capture traffic.

channel <num>
Specifies the channel on which the interface will operate.

essid <name>
Sets the network name (ESSID).
```

---

## Usage examples

In challenge 04:
```
sudo iwconfig wlan0mon channel 11
```

---
