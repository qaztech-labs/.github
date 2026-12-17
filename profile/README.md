# QAZTECH

**Fabless embedded hardware, cybersecurity and edge robotics R&D.**
Operated by AISC Technologies Ltd, London, United Kingdom · [qaz.tech](https://qaz.tech)

We design proprietary multi-layer PCBs, custom ESP-IDF firmware with end-to-end encrypted device links, and RISC-V / ESP32-powered autonomous systems, from pocket tactical analyzers to swarm robotics.

---

### Kickstarter: QAZTECH Keyfob (pre-launch)

[**QAZTECH Keyfob: Finds Hidden Cameras, Trackers, Fake Wi-Fi**](https://www.kickstarter.com/projects/hybttechnologies/qaztech-keyfob-finds-hidden-cameras-trackers-fake-wi-fi) · campaign by HYBT Technologies, Inc. · press **Notify me on launch** on the campaign page to get the launch-day email.

A keyfob that checks hotel rooms, rentals and cafés for hidden Wi-Fi cameras, Bluetooth trackers and fake Wi-Fi networks. It only listens: it does not connect to, block or jam anyone's device. Current units are working prototypes; Secure Boot, flash encryption and debug lock are planned for production units.

---

### Live demo

[**QAZTECH working prototype demo**](https://youtu.be/Diu_YUT-eBQ) · 8 min 38 s · unedited single take · voiceover · English subtitles

Two working QAZTECH prototypes go through every tile of the current firmware on real hardware: Wi-Fi, Cameras, Security, Monitor, Packets and the encrypted device-to-device Link. The device only listens; it does not connect to, block or jam any device. The networks, camera and tracker in the video belong to the presenter.

---

### Engineering tracks

| Track | Scope | Silicon |
|---|---|---|
| **01 · Tactical cybersecurity and RF auditing** | Pocket and handheld instruments that listen to the radio environment and report what is in it: rogue Wi-Fi access point indicators, likely cameras, Bluetooth trackers separated from their owner, plus encrypted messaging between paired devices. | ESP32-S3 |
| **02 · Edge robotics and autonomous systems** | Flight and motion control electronics for surveillance UAVs and robotic manipulators, with low-latency mesh telemetry for coordinated multi-unit (swarm) operation. | ESP32-C6 · ESP32-C5 · ESP32-P4 |
| **03 · Custom silicon and PCB engineering** | Full-cycle design of multi-layer boards, from RF layout and power electronics to proprietary modules, with a fabless path toward custom RISC-V SoCs. | ESP32-S3 · ESP32-C6 · ESP32-P4 · RISC-V |

### Silicon matrix

| Platform | Core / radio | QAZTECH application | Phase |
|---|---|---|---|
| ESP32-S3 / ESP32-S31 | S3: 2× Xtensa LX7, Wi-Fi 4, BLE 5, vector extensions. S31: 2× RISC-V, Wi-Fi 6, BLE 5.4, 802.15.4, Gigabit Ethernet MAC. | Pocket radio-awareness devices, touch HMI, cryptographic gateways | Active |
| ESP32-C6 / ESP32-C5 | C6: RISC-V HP + LP core, Wi-Fi 6 (2.4 GHz), BLE 5, 802.15.4. C5: RISC-V, dual-band Wi-Fi 6 (2.4 / 5 GHz), BLE 5, 802.15.4. | Swarm mesh nodes, relays, UAV telemetry links | Active |
| ESP32-P4 | 2× RISC-V up to 400 MHz, MIPI-CSI / DSI, ISP, H.264 encoder. No integrated radio; paired with a C-series companion. | On-board computer vision and edge AI for UAVs and manipulators | Evaluation |
| Custom RISC-V SoC | Application-specific RISC-V silicon through fabless foundry and OSAT partners | Consolidation of proven modules into dedicated silicon at volume | Roadmap |

<sub>Chip data per Espressif public datasheets. Phase indicates QAZTECH internal programme status.</sub>

### Technology stack

```text
firmware    C / C++ · ESP-IDF · FreeRTOS · LVGL · ESP-NOW
security    X25519 · AES-256-GCM · ESP32 Secure Boot v2 / flash encryption / eFuse (production roadmap)
hardware    multi-layer PCB · RF and power integrity · KiCad / Altium
process     Spec → Schematic → Layout → EVT → DVT → PVT → MP (fabless, gated)
```

### Security posture

Stated as on [qaz.tech/#security](https://qaz.tech/#security). We separate what runs on devices today from what is planned for production units.

| Layer | Status | Detail |
|---|---|---|
| Application | Implemented | `> QAZTECH_` interface joins no network: no Wi-Fi association, no access point, no IP address, no open ports. |
| Link | Implemented, verified on prototypes | Per-device X25519 key pairs, pairing by 6-digit code comparison, AES-256-GCM on every message and voice chunk, replayed messages rejected. |
| Privacy | Implemented | No cloud, account or phone app. On air only probe requests during scans and Link traffic to paired devices. |
| Storage | **Planned** | Flash encryption (XTS-AES) with keys in eFuse. Supported by ESP32-S3; not enabled on current prototypes. |
| Boot | **Planned** | Secure Boot v2 with signature digest in eFuse. Supported by ESP32-S3; not enabled on current prototypes. |
| Silicon | **Planned** | JTAG and UART download lock, eFuse key blocks, HMAC / Digital Signature peripherals. Supported by ESP32-S3; not enabled on current prototypes. |

Prototype firmware (v21) runs without Secure Boot, flash encryption or debug lock and is updated over USB. No key material, closed firmware source or production design data is ever published in this organization.

Vulnerability reports: see [SECURITY.md](https://github.com/qaztech-labs/.github/blob/main/SECURITY.md) or write to **rd@qaz.tech**.

### Contact

| | |
|---|---|
| Engineering / R&D | [rd@qaz.tech](mailto:rd@qaz.tech): design reviews, custom hardware and firmware, technical questions |
| Partnerships / investors | [partners@qaz.tech](mailto:partners@qaz.tech): ecosystem and manufacturing partners, B2B programmes, engineering deck requests |

For a useful first reply, include target silicon, expected annual volume, timeline and whether a mutual NDA is required before technical disclosure.

---

<sub>
QAZTECH® is a registered trade mark (UK IPO, classes 7, 9, 35, 38, 41, 42, 45) operated by AISC Technologies Ltd, registered in England &amp; Wales, Company No. 16665302. Registered office: 71-75 Shelton Street, Covent Garden, London, WC2H 9JQ, United Kingdom.<br>
The QAZTECH pocket device programme is owned by HYBT Technologies, Inc. (Delaware, United States), a separate legal entity in the same group under common management.<br>
ESP32, ESP-IDF and Espressif are trademarks of Espressif Systems (Shanghai) Co., Ltd. They are used here to identify compatible silicon and do not imply endorsement or partnership. All other trademarks belong to their respective owners.
</sub>
