# besside-ng

## Basic information

- **Download/installation URL:** https://www.aircrack-ng.org/downloads.html
- **Description:** Automation tool of the Aircrack-ng suite that autonomously attacks wireless networks. It integrates detection, deauthentication and capture.

---

## Main parameters

Parameters with their corresponding description:

```
-b <bssid>
Specifies the BSSID (MAC) of the target AP in order to attack that network.

-c <channel>
Limits the attack to the specified channel.

-W
Attacks only WPA networks.

-v
Verbose. Increases the level of detail of the output.
```

---

## Usage examples

In challenge 07:
```
sudo besside-ng -c 3 -b F0:9F:C2:71:22:11 wlan2 -v
```

---
