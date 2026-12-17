# wpa_sycophant

## Basic information

- **Download/installation URL:** https://github.com/sensepost/wpa_sycophant
- **Description:** Tool that acts as an intermediary of the authentication between the victim and the legitimate network.

---

## Main parameters

Parameters with their corresponding description:

```
-c <configuration file>
Specifies the configuration file with the parameters for relaying the EAP authentication.

-i <interface>
Specifies the wireless interface that will be used to connect to the legitimate target network.

-s <essid>
Specifies the name of the legitimate network (ESSID) to which the authentication is relayed.
```

---

## Usage examples

In challenge 21:
```
./wpa_sycophant.sh -c wpa_sycophant_example.conf -i wlan3
```

---
