# air-hammer

## Basic information

- **Download/installation URL:** https://github.com/Wh1t3Rh1n0/air-hammer
- **Description:** Tool written in Python to perform brute-force attacks against WPA-EAP networks that use PEAP authentication.

---

## Main parameters

Parameters with their corresponding description:

```
-i <interface>
Specifies the interface that will be used to connect to the target network.

-e <essid>
Specifies the name of the network (ESSID) to attack.

-u <userlist>
Specifies the file with the list of users to try during the attack.

-p <password>
Specifies a single password to try against all users (password spraying).

-P <passwordlist>
Specifies a file with a list of passwords to try.
```

---

## Usage examples

In challenge 19:
```
python2 ./air-hammer.py -i wlan3 -e wifi-corp -p /root/rockyou-top100000.txt -u test.user
```

---
