# mdk4

## Basic information

- **Download/installation URL:** https://github.com/aircrack-ng/mdk4
- **Description:** Tool to perform stress tests and attacks on wireless networks.

---

## Main parameters

Parameters with their corresponding description:

```
<interface>
Specifies the monitor mode interface from which to launch the attack.

<mode>
Selects the type of attack:
b -> beacon flooding
d -> deauthentication
a -> authentication flooding
p -> SSID probing/brute force

-c <channel>
Sets the channel on which the attack will operate.

-t <MAC>
Specifies the target BSSID.

-f <file>
Specifies the dictionary file to be used.

-s <pps>
Sets the attack speed in packets per second.
```

---

## Usage examples

In challenge 04:
```
sudo mdk4 wlan0mon p -t F0:9F:C2:6A:88:26 -f ~/wifi-rockyou.txt
```

---
