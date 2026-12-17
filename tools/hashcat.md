# hashcat

## Basic information

- **Download/installation URL:** https://hashcat.net/hashcat/
- **Description:** Password recovery tool by cracking hashes.

---

## Main parameters

Parameters with their corresponding description:

```
-m <hash-type>
Specifies the type of hash to crack (22000 for WPA/WPA2 handshakes).

-a <attack-mode>
Selects the attack mode: 0 for dictionary, 3 for brute force (mask), 6 and 7 for combined.

-o <file>
Saves the passwords found in the specified output file.

--show
Shows the passwords already cracked.

--force
Ignores warnings and errors.
```

---

## Usage examples

In challenge 12:
```
sudo hashcat -a 0 -m 22000 hostapd.hccapx /root/rockyou-top100000.txt --force
```

In challenge 18:
```
hashcat -a 0 -m 5500 hashcat.5500 /root/rockyou-top100000.txt --force
```

---
