# wifi_db

## Basic information

- **Download/installation URL:** https://github.com/r4ulcl/wifi_db
- **Description:** Tool that processes airodump-ng capture files and imports the information into an SQLite database.

---

## Main parameters

Parameters with their corresponding description:

```
<capture file>
Specifies the airodump-ng capture file (.cap/.pcap) to process.

-d <database>
Specifies the path of the SQLite database where the data will be saved. If it does not exist, it creates it.

-t <table>
Specifies a specific table for the imported data.

-v
Verbose. Increases the level of detail of the output during the import process.
```

---

## Usage examples

In challenge 15:
```
python3 wifi_db.py -d wifichallenge.SQLITE /home/user/wifi/scanc15-04.cap
```

---
