# macchanger

## Basic information

- **Download/installation URL:** https://github.com/alobbs/macchanger
- **Description:** Tool to view and modify the MAC address of network interfaces.

---

## Main parameters

Parameters with their corresponding description:

```
<interface>
Specifies the network interface on which to perform the action.

-r or --random
Assigns a random MAC address.

-m <mac> or --mac=<mac>
Sets a specific MAC address given by the user.

-p or --permanent
Restores the original, permanent factory MAC address of the interface.

-s or --show
Shows the current MAC address.
```

---

## Usage examples

In challenge 06:
```
macchanger -m b0:72:bf:44:b0:49 wlan2
```

---
