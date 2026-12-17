# airodump-ng

## Basic information

- **Download/installation URL:** https://www.aircrack-ng.org/downloads.html
- **Description:** Allows detecting WiFi access points and clients from an interface in monitor mode. It shows information about the APs and clients such as the SSID, BSSID, channel, encryption and other data.

---

## Main parameters

Parameters with their corresponding description:

```
-w or --write <prefix>
Specifies where to save the capture files and the prefix for their names.

--band abg
Scans the 2.4 and 5 GHz bands.

-c <channel> or --channel <channel>
Limits the capture to the specified channel.

--bssid <bssid>
Filters the APs by BSSID (MAC).

--essid <essid>
Filters the APs by network name.

--manufacturer
Shows the manufacturer.

--wps
Shows the WPS (Wifi Protected Setup) information.

-r <file>
Reads packets from the specified file.

--output-format <formats>
Selects the output formats such as `pcap` or `csv`.

--update <secs>
Sets the screen refresh time.

-a
Hides clients not associated with an AP.
```

---

## Usage examples

In challenge 01:
```
sudo airodump-ng wlan0mon -w ~/wifi/scan --manufacturer --wps --band abg
```

In challenge 15:
```
sudo airodump-ng wlan0mon -w wifi/scanc15 -c 44 --wps
```

---
