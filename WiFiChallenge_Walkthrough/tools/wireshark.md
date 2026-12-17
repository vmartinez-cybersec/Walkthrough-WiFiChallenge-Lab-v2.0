# wireshark

## Basic information

- **Download/installation URL:** https://www.wireshark.org/download.html
- **Description:** Tool to analyse networks or network captures. It allows inspecting in detail the traffic flowing through an interface.

---

## Main parameters

Wireshark is a graphical tool but it has some parameters. Parameters with their corresponding description:

```
-r <file>
Opens and reads an existing capture file (.cap/.pcap) to analyse it.

-i <interface>
Specifies the network interface from which to capture live traffic.

-k
Starts the capture immediately when opening the program, without having to press the start button.

-Y <filter>
Applies a display filter when opening the capture, to show only the traffic of interest.

-f <filter>
Applies a capture filter to save only the traffic that meets the condition.
```

---

## Usage examples

In challenge 09:
```
sudo wireshark wifi/repte9/scan-01-dec.cap
```

In challenge 15:
```
sudo wireshark wifi/scanc15-04.cap
```

---
