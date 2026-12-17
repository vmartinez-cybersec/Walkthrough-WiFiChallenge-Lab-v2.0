# arp-scan

## Basic information

- **Download/installation URL:** https://github.com/royhills/arp-scan
- **Description:** Tool to discover hosts on a local network by sending ARP requests.

---

## Main parameters

Parameters with their corresponding description:

```
-l or --localnet
Scans the local network.

-I <interface> or --interface=<interface>
Specifies the network interface.

-g or --ignoredups
Ignores duplicate responses from the same address.

-r or --retry=<num>
Sets the number of send attempts for each host.
```

---

## Usage examples

In challenge 11:
```
sudo arp-scan -I wlan3 -l
```

In challenge 21:
```
sudo arp-scan -I wlan3 -l
```

---
