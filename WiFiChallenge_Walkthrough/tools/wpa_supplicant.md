# wpa_supplicant

## Basic information

- **Download/installation URL:** https://w1.fi/wpa_supplicant/
- **Description:** Tool that acts as a client to connect to wireless network APs with WPA encryption.

---

## Main parameters

Parameters with their corresponding description:

```
-i <interface>
Specifies the wireless network interface that will be used to connect.

-c <configuration file>
Specifies the configuration file with the definition of the networks and the credentials.

-D <driver>
Sets the driver to use for the interface (for example, 'nl80211').

-B
Runs wpa_supplicant in the background.

-d
Increases the level of detail (debug) of the output.
```

---

## Usage examples

In challenge 18:
```
sudo wpa_supplicant -Dnl80211 -i wlan3 -c 18.conf
```

---
