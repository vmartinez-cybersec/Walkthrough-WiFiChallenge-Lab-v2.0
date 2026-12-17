# aircrack-ng

## Basic information

- **Download/installation URL:** https://www.aircrack-ng.org/downloads.html
- **Description:** Tool to recover wireless network keys from .cap or .pcap capture files. It can crack WEP, WPA and WPA2 keys.

---

## Main parameters

Parameters with their corresponding description:

```
-w <wordlist>
Specifies the dictionary to use for the brute-force attack on WPA/WPA2 networks.

-b <bssid>
Filters by the BSSID (MAC) of the target AP.

-e <essid>
Specifies the network name (ESSID).

-a <amode>
Forces the attack mode: 1 for WEP or 2 for WPA/WPA2.

-l <file>
Saves the key found in a text file.

-p <nbcpu>
Sets the number of CPU cores to use during cracking.
```

---

## Usage examples

In challenge 08:
```
sudo aircrack-ng wifi/repte9/scan-01.cap -w /root/rockyou-top100000.txt
```

---
