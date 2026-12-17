# eaphammer

## Basic information

- **Download/installation URL:** https://github.com/s0lst1c3/eaphammer
- **Description:** Tool to perform targeted Evil Twin attacks against WPA-EAP networks. It deploys a malicious AP to impersonate a network and capture users' EAP credentials.

---

## Main parameters

Parameters with their corresponding description:

```
-i <interface>
Specifies the interface that will be used to create the malicious AP.

--auth <method>
Specifies the type of authentication of the attack.

--essid <name>
Defines the network name (ESSID) that the fake AP will advertise, impersonating the target network.

--creds
Enables the capture of credentials from victims trying to authenticate against the fake AP.

--negotiate <mode>
Sets the EAP authentication negotiation mode.

--channel <num>
Sets the channel on which the fake AP will operate.
```

---

## Usage examples

In challenge 18:
```
python3 ./eaphammer -i wlan3 --auth wpa-eap --essid wifi-corp --creds --negotiate balanced --channel 44
```

---
