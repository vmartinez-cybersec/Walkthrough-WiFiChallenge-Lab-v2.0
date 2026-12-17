# aireplay-ng

## Basic information

- **Download/installation URL:** https://www.aircrack-ng.org/downloads.html
- **Description:** Tool to inject traffic into wireless networks. We have used it to deauthenticate clients from APs.

---

## Main parameters

Parameters with their corresponding description:

```
--deauth <count> or -0 <count>
Launches a deauthentication attack to disconnect clients from an AP. This forces them to reconnect and we can capture the handshake. The value indicates the number of packets to send (0 to send them continuously).

-a <bssid>
Specifies the BSSID (MAC) of the target AP of the attack.

-c <client>
Specifies the MAC of the specific client to deauthenticate.

-e <essid>
Specifies the target network name (ESSID).
```

---

## Usage examples

In challenge 08:
```
sudo aireplay-ng -0 10 -a F0:9F:C2:71:22:12 wlan0mon
```

In challenge 21:
```
sudo aireplay-ng -0 0 wlan0mon -a F0:9F:C2:7A:33:28 -c 64:32:A8:A9:DE:55
```

---
