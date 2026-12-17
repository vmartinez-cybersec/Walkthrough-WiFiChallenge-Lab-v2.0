# WiFiChallenge Lab 2.0 - Walkthrough

Step-by-step walkthrough of the 28 challenges of the [WiFiChallenge Lab 2.0](https://github.com/r4ulcl/WiFiChallengeLab-docker), written as part of two course assignments (EAC1 and EAC2).

The goal of this repository is to document **how** each challenge is solved: the reconnaissance, the tools, the commands and the reasoning behind each step. It does **not** provide the flags.

---

## Disclaimer

This content is for **educational purposes only**. All the techniques were carried out inside the WiFiChallenge Lab, an isolated and intentionally vulnerable virtual environment. Do not use these techniques against networks or devices you do not own or do not have explicit written permission to test.

---

## Repository structure

```
.
├── README.md                          # This file
├── WifiChallenge 2.0 Walkthrough.md   # Full walkthrough (28 challenges)
├── images/                            # Screenshots, named challengeNN(.M).png
└── tools/                             # One file per tool: description, main parameters and usage examples
```

---

## Reading notes

- **No flags:** the flag sections have been removed. The walkthrough shows how to reach each flag, not the flag itself.
- **Censored screenshots:** flags, passwords, hashes, cookies, credentials and answers are covered with black boxes.
- **Placeholders:** sensitive values in the text are replaced with placeholders that you will obtain while doing the lab:

| Placeholder | Meaning |
|---|---|
| `<PASSWORD>` | Password obtained in that challenge |
| `<WEP_KEY>` | WEP key of the network |
| `<NETNTLM_HASH>` | Captured NetNTLM hash |
| `<COOKIE_VALUE>` | Session cookie value |
| `<USERNAME>` | Username obtained in that challenge |
| `<DOMAIN>` | Domain of the users |
| `<EMAIL_ADDRESS>` | Email address of the certificate |
| `<EAP_METHOD>` | Supported EAP method |
| `<CHANNEL>`, `<CLIENT_MAC>`, `<PROBED_SSID>`, `<HIDDEN_SSID>` | Answers to the reconnaissance challenges |
| `<HIDDEN_DIRECTORY>` | Hidden directory on the web server |

---

## Challenges

- [EAC-1-00. Inici](WifiChallenge%202.0%20Walkthrough.md#eac-1-00-inici)
- [EAC-1-01. Canal AP wifi-global](WifiChallenge%202.0%20Walkthrough.md#eac-1-01-canal-ap-wifi-global)
- [EAC-1-02. MAC client wifi-IT](WifiChallenge%202.0%20Walkthrough.md#eac-1-02-mac-client-wifi-it)
- [EAC-1-03. Prove 78:C1:A7:BF:72:46](WifiChallenge%202.0%20Walkthrough.md#eac-1-03-prove-78c1a7bf7246)
- [EAC-1-04. ESSID oculto](WifiChallenge%202.0%20Walkthrough.md#eac-1-04-essid-oculto)
- [EAC-1-05. Flag AP hidden](WifiChallenge%202.0%20Walkthrough.md#eac-1-05-flag-ap-hidden)
- [EAC-1-06. Flag AP wifi-guest](WifiChallenge%202.0%20Walkthrough.md#eac-1-06-flag-ap-wifi-guest)
- [EAC-1-07. Flag AP wifi-old](WifiChallenge%202.0%20Walkthrough.md#eac-1-07-flag-ap-wifi-old)
- [EAC-1-08. Password AP wifi-mobile](WifiChallenge%202.0%20Walkthrough.md#eac-1-08-password-ap-wifi-mobile)
- [EAC-1-09. IP web server wifi-mobile](WifiChallenge%202.0%20Walkthrough.md#eac-1-09-ip-web-server-wifi-mobile)
- [EAC-1-10. Flag server wifi-mobile](WifiChallenge%202.0%20Walkthrough.md#eac-1-10-flag-server-wifi-mobile)
- [EAC-1-11. Flag 192.168.2.7 wifi-mobile](WifiChallenge%202.0%20Walkthrough.md#eac-1-11-flag-19216827-wifi-mobile)
- [EAC-1-12. Contrasenya wifi-offices](WifiChallenge%202.0%20Walkthrough.md#eac-1-12-contrasenya-wifi-offices)
- [EAC-1-13. Flag web AP wifi-management](WifiChallenge%202.0%20Walkthrough.md#eac-1-13-flag-web-ap-wifi-management)
- [EAC-1-14. Flag AP wifi-IT](WifiChallenge%202.0%20Walkthrough.md#eac-1-14-flag-ap-wifi-it)
- [EAC-2-15. Domini wifi-regional](WifiChallenge%202.0%20Walkthrough.md#eac-2-15-domini-wifi-regional)
- [EAC-2-16. Email of Certificate](WifiChallenge%202.0%20Walkthrough.md#eac-2-16-email-of-certificate)
- [EAC-2-17. EAP method supported](WifiChallenge%202.0%20Walkthrough.md#eac-2-17-eap-method-supported)
- [EAC-2-18. Juan's Flag on wifi-corp](WifiChallenge%202.0%20Walkthrough.md#eac-2-18-juans-flag-on-wifi-corp)
- [EAC-2-19 CONTOSO\test flag wifi-corp](WifiChallenge%202.0%20Walkthrough.md#eac-2-19-contosotest-flag-wifi-corp)
- [EAC-2-20. Flag user wifi-corp](WifiChallenge%202.0%20Walkthrough.md#eac-2-20-flag-user-wifi-corp)
- [EAC-2-21. Flag wifi-regional-tablets](WifiChallenge%202.0%20Walkthrough.md#eac-2-21-flag-wifi-regional-tablets)
- [EAC-2-22. Flag wifi-regional](WifiChallenge%202.0%20Walkthrough.md#eac-2-22-flag-wifi-regional)
- [EAC-2-23. Password RogueAP](WifiChallenge%202.0%20Walkthrough.md#eac-2-23-password-rogueap)
- [EAC-2-24. Flag wifi-regional after](WifiChallenge%202.0%20Walkthrough.md#eac-2-24-flag-wifi-regional-after)
- [EAC-2-25. Flag Administrator wifi-corp](WifiChallenge%202.0%20Walkthrough.md#eac-2-25-flag-administrator-wifi-corp)
- [EAC-2-26. Flag wifi-global](WifiChallenge%202.0%20Walkthrough.md#eac-2-26-flag-wifi-global)
- [EAC-2-27. MAC Nzyme](WifiChallenge%202.0%20Walkthrough.md#eac-2-27-mac-nzyme)

---

## Tools

- [air-hammer](tools/air-hammer.md)
- [aircrack-ng](tools/aircrack-ng.md)
- [airdecap-ng](tools/airdecap-ng.md)
- [aireplay-ng](tools/aireplay-ng.md)
- [airmon-ng](tools/airmon-ng.md)
- [airodump-ng](tools/airodump-ng.md)
- [arp-scan](tools/arp-scan.md)
- [berate_ap](tools/berate_ap.md)
- [besside-ng](tools/besside-ng.md)
- [dhclient](tools/dhclient.md)
- [eaphammer](tools/eaphammer.md)
- [hashcat](tools/hashcat.md)
- [hostapd-mana](tools/hostapd-mana.md)
- [iwconfig](tools/iwconfig.md)
- [macchanger](tools/macchanger.md)
- [mdk4](tools/mdk4.md)
- [openssl](tools/openssl.md)
- [pcapFilter](tools/pcapFilter.md)
- [sqlitebrowser](tools/sqlitebrowser.md)
- [wget](tools/wget.md)
- [wifi_db](tools/wifi_db.md)
- [wireshark](tools/wireshark.md)
- [wpa_supplicant](tools/wpa_supplicant.md)
- [wpa_sycophant](tools/wpa_sycophant.md)

---

## Credits

- WiFiChallenge Lab and original walkthrough by [r4ulcl](https://r4ulcl.com/posts/walkthrough-wifichallenge-lab-2.0/).
- Each tool belongs to its respective authors (links in the files of the `tools/` folder).
