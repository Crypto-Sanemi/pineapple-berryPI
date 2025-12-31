# 🍍 Raspberry Pi Cyber Tool (Wi-Fi Pineapple Alternative)

![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-4-red)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Platform](https://img.shields.io/badge/Platform-Linux-blue)
![Security](https://img.shields.io/badge/Use-Ethical%20Hacking-orange)

A comprehensive open-source project that transforms a **Raspberry Pi 4** into a **portable wireless security auditing platform**, inspired by the **Hak5 Wi-Fi Pineapple**.

This project is intended for **learning, ethical hacking, penetration testing, and wireless security research** on networks you **own or are explicitly authorized to test**.

> ⚠️ **DISCLAIMER**
> This project is for **educational and authorized security testing only**.
> Unauthorized interception, access, or attacks on networks you do not own or have permission to test are **illegal**.
> The authors are **not responsible** for misuse.

---

## 📋 Project Overview

### 🎯 Objectives

* Build a **low-cost Wi-Fi Pineapple alternative**
* Replicate Pineapple-style features using **open-source tools**
* Provide hands-on learning for **wireless security**
* Support **automation, scripting, and extensibility**

### 🔍 Core Capabilities

* Monitor mode & packet injection
* Rogue Access Point (Evil Twin)
* PineAP-style SSID spoofing
* Client sniffing & traffic capture
* Man-in-the-Middle (MITM) attacks
* Optional web-based management interface
* Scriptable attack workflows

---

## 🧱 Architecture Overview

```
┌──────────────────────┐
│   Web Interface      │  (Optional)
│  Apache / Flask UI   │
└─────────▲────────────┘
          │
┌─────────┴────────────┐
│   Control Scripts    │
│ Bash / Python        │
└─────────▲────────────┘
          │
┌─────────┴────────────┐
│ Wireless Toolchain   │
│ aircrack-ng          │
│ hostapd, bettercap  │
└─────────▲────────────┘
          │
┌─────────┴────────────┐
│ Wi-Fi Adapters       │
│ Monitor / Injection  │
└──────────────────────┘
```

---

## 🛠 Hardware Requirements

| Component          | Description                            |
| ------------------ | -------------------------------------- |
| **Raspberry Pi 4** | 2GB / 4GB / 8GB RAM (4GB+ recommended) |
| **MicroSD Card**   | 16GB+ Class 10                         |
| **Power Supply**   | 5V/3A USB-C                            |
| **Wi-Fi Adapters** | Monitor mode + packet injection        |
| **Optional**       | Power bank, cooling case, Ethernet     |

### ✅ Recommended Wi-Fi Adapters

* **ALFA AWUS036NHA** (AR9271)
* **Panda PAU05** (RT3070)
* **ALFA AWUS036ACH** (RTL8812AU)

> 💡 Two adapters are recommended: one for the rogue AP and one for monitoring/sniffing.

---

## 🚀 Getting Started

### Step 1: Install Kali Linux

1. Download Kali Linux (ARM):
   [https://www.kali.org/get-kali/#kali-arm](https://www.kali.org/get-kali/#kali-arm)

2. Flash the image using Balena Etcher:
   [https://www.balena.io/etcher/](https://www.balena.io/etcher/)

3. Boot and log in:

```
Username: kali
Password: kali
```

4. Update the system:

```bash
sudo apt update && sudo apt full-upgrade -y
```

5. Enable SSH:

```bash
sudo systemctl enable ssh
sudo systemctl start ssh
```

---

## 📡 Wi-Fi Adapter Setup

### Verify Detection

```bash
lsusb
iwconfig
```

### Install Firmware

```bash
sudo apt install firmware-atheros firmware-ralink firmware-realtek
```

### Enable Monitor Mode

```bash
sudo airmon-ng start wlan0
```

### Test Packet Injection

```bash
sudo aireplay-ng --test wlan0mon
```

---

## 🧰 Wireless Tools

### Core Tools

| Tool        | Purpose            |
| ----------- | ------------------ |
| aircrack-ng | WPA/WPA2 auditing  |
| hostapd     | Rogue access point |
| dnsmasq     | DHCP/DNS services  |
| Kismet      | Wireless discovery |
| Wireshark   | Packet analysis    |
| bettercap   | MITM attacks       |

Install manually if needed:

```bash
sudo apt install aircrack-ng hostapd dnsmasq kismet wireshark bettercap
```

---

## 🍍 Pineapple-Style Features

### Rogue Access Point (Evil Twin)

**hostapd.conf**

```ini
interface=wlan1
ssid=Free_WiFi
hw_mode=g
channel=6
auth_algs=1
ignore_broadcast_ssid=0
```

**dnsmasq.conf**

```ini
interface=wlan1
dhcp-range=192.168.1.100,192.168.1.200,12h
```

Start services:

```bash
sudo systemctl stop NetworkManager
sudo airmon-ng check kill
sudo ifconfig wlan1 192.168.1.1
sudo hostapd /etc/hostapd/hostapd.conf &
sudo dnsmasq
```

---

### PineAP-Style SSID Spoofing

```bash
sudo airbase-ng -e "Free_WiFi;Public_WiFi;Coffee_Shop" wlan0mon
```

---

### Packet Sniffing

```bash
sudo kismet
```

Web UI:

```
http://localhost:2501
```

---

### Man-in-the-Middle (MITM)

```bash
sudo bettercap -iface wlan1
```

---

## 🌐 Optional Web Interface

Install Apache:

```bash
sudo apt install apache2
```

Possible features:

* Start/stop rogue AP
* Toggle monitor mode
* View connected clients
* Launch attack profiles
* View logs & captures

---

## 🤖 Automation & Scripting

Suggested scripts:

* `start_ap.sh`
* `stop_ap.sh`
* `monitor_mode.sh`
* `mitm_attack.sh`

Use `systemd` for auto-start on boot.

---

## 📁 Project Structure

```
raspberry-pi-cyber-tool/
├── docs/
│   └── setup.md
├── scripts/
│   ├── start_ap.sh
│   ├── stop_ap.sh
│   └── monitor_mode.sh
├── configs/
│   ├── hostapd.conf
│   └── dnsmasq.conf
├── web/
│   └── dashboard/
├── README.md
└── LICENSE
```

---

## 🔐 Security & Ethics

* Test only networks you own or are authorized to test
* Do not intercept private communications unlawfully
* Follow local laws and regulations
* Log activity responsibly

---

## 🛣 Roadmap

* [ ] Web-based dashboard
* [ ] PineAP-style SSID harvesting
* [ ] Captive portal support
* [ ] Auto-start attack profiles
* [ ] Logging & reporting
* [ ] Plugin architecture
* [ ] Dockerized services

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Submit a pull request

---

## 📄 License

MIT License — see `LICENSE` file for details.

---

## ⭐ Acknowledgments

* Hak5 Wi-Fi Pineapple (inspiration)
* Kali Linux Team
* aircrack-ng contributors
* Open-source security community
