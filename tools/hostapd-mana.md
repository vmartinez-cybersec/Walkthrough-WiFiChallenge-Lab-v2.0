# hostapd-mana

## Basic information

- **Download/installation URL:** https://github.com/sensepost/hostapd-mana
- **Description:** Tool to create a Rogue AP. It is so that clients connect to the Rogue AP when we manage to deauthenticate the clients from the legitimate APs.

---

## Main parameters

This tool is controlled through a configuration file, not with commands. Parameters with their corresponding description:

```
<configuration file>
Specifies the path of the configuration file (.conf) with the AP parameters (SSID, interface, channel, etc.).

ssid=<name>
Defines the network name (SSID) that the malicious access point will advertise.

interface=<interface>
Specifies the wireless interface that will be used to create the access point.

mana_wpe=1
Enables MANA mode to capture credentials on networks with authentication (for example, EAP handshakes).

mana_loud=1
Enables "loud" mode, which makes the AP respond to all the networks requested by the clients to maximise the victims captured.
```

---

## Usage examples

In challenge 12:
```
sudo hostapd-mana wifi/repte13/hostapd.conf
```

---
