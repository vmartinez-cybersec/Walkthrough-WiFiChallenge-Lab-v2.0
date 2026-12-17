# pcapFilter

## Basic information

- **Download/installation URL:** integrated in the VM
- **Description:** Tool that automates the filtering and extraction of information from .cap or .pcap files. It can extract specific data.

---

## Main parameters

Parameters with their corresponding description:

```
-f <.pcap>
Specifies the capture file (.cap/.pcap) or the folder of captures to process.

-C
Exports the EAP certificates present in the capture.

-I
Filters and extracts the captured WPA-EAP identities.

-P
Extracts passwords sent via HTTP POST.

-H
Extracts the handshakes from the capture.

-A
Runs all the available filters (all).
```

---

## Usage examples

In challenge 16:
```
bash pcapFilter.sh -f /home/user/wifi/scanc15-04.cap -C
```

---
