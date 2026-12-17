# airdecap-ng

## Basic information

- **Download/installation URL:** https://www.aircrack-ng.org/downloads.html
- **Description:** Tool to decrypt .cap or .pcap files that contain wireless network information.

---

## Main parameters

Parameters with their corresponding description:

```
-b <bssid>
Specifies the MAC of the AP.

-e <essid>
Specifies the network name (SSID).

-p <pass>
Specifies the password to access the WPA network.

-w <key>
Specifies the WEP key of the network in hexadecimal.

-k <pmk>
Specifies the Pairwise Master Key (PMK) in hexadecimal, as an alternative to the password in WPA/WPA2.

-l
Does not remove the 802.11 headers.
```

---

## Usage examples

In challenge 09:
```
sudo airdecap-ng -e wifi-mobile -p <PASSWORD> wifi/repte9/scan-01.cap
```

---
