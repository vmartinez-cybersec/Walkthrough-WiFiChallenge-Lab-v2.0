# berate_ap

## Basic information

- **Download/installation URL:** https://github.com/sensepost/berate_ap
- **Description:** Tool to create Rogue APs aimed at duplicating a legitimate AP to try to get clients to connect to the Rogue one.

---

## Main parameters

Parameters with their corresponding description:

```
-c <CH>
Specifies the channel on which the AP will operate.

--wpa-sycophant
Integrates the wpa_sycophant tool to send the credentials to the legitimate AP.

<SSID>
Defines the network name that the fake access point will advertise.

--mana
Enables MANA mode, so that the AP responds to client requests to impersonate the networks they have saved and capture more of them.

--eap
Enables EAP mode to attack WPA-Enterprise networks and capture the victims' credentials (EAP handshakes).
```

---

## Usage examples

In challenge 21:
```
./berate_ap --eap --mana-wpe --wpa-sycophant --mana-credout outputMana.log -c 44 wlan1 lo wifi-regional-tablets
```

---
