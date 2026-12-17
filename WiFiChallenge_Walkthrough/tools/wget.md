# wget

## Basic information

- **Download/installation URL:** https://www.gnu.org/software/wget/
- **Description:** Tool to download content from web servers without a graphical interface.

---

## Main parameters

Parameters with their corresponding description:

```
-r
Recursive. Downloads all links in cascade.

-np
Does not download from the parent directory. It does so from the specified path.

-A <pattern>
Only downloads files that match the pattern.

-R <pattern>
Discards files that match the pattern.

-nH
Does not create the folder with the host name in the download.
```

---

## Usage examples

In challenge 24:
```
sudo wget -r -np -nH --cut-dirs=1 -R "index.html*" http://192.168.7.1/<HIDDEN_DIRECTORY>/
```

---
