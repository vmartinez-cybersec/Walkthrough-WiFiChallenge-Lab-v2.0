# dhclient

## Basic information

- **Download/installation URL:** https://www.isc.org/dhcp/
- **Description:** Tool that allows obtaining or renewing the network configuration from a DHCP server.

---

## Main parameters

Parameters with their corresponding description:

```
<interface>
Specifies the network interface on which to request the DHCP configuration.

-r
Releases the current DHCP lease of the specified interface.

-v
Verbose. Shows detailed information about the process.

-4
Forces the use of the DHCP protocol over IPv4.

-6
Forces the use of the DHCP protocol over IPv6.
```

---

## Usage examples

In challenge 05:
```
sudo dhclient wlan2 -v
```

In challenge 18:
```
sudo dhclient wlan3 -v
```

---
