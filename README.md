# Canon LBP2900 / LBP2900B Linux Driver for Modern Ubuntu & Debian

A standalone, easy-to-install driver package and wrapper for getting the **Canon LBP2900 and LBP2900B** laser printers working on modern **Ubuntu (24.04 LTS, 26.04 LTS), Kubuntu, Linux Mint, and Debian** systems—without hunting down broken legacy dependencies or manual `i386` hacks.

---

## Problems This Repo Fixes

If you have tried installing the official Canon CAPT driver on a modern Linux distribution, you have likely run into one or more of these errors:

- `E: Unable to locate package libglade2-0`
- `E: Unable to locate package libpangox-1.0-0`
- `ccpd service failed to start` or crashes immediately
- Printer shows as **"Idle"** or **"Sending data to printer"** in CUPS, but nothing prints
- Missing 32-bit (`i386`) compatibility libraries on 64-bit Ubuntu/Debian

This repository automates the setup and resolves these dependency and service issues cleanly.

---

## Tested Compatibility

| Distribution | Version | Architecture | Status |
| :--- | :--- | :--- | :--- |
| **Ubuntu** | 24.04 LTS / 26.04 LTS | 64-bit (`amd64`) | ✅ Working |
| **Kubuntu** | 24.04 LTS / 26.04 LTS | 64-bit (`amd64`) | ✅ Working |
| **Linux Mint** | 22.x | 64-bit (`amd64`) | ✅ Working |
| **Debian** | 12 (Bookworm) / 13 | 64-bit (`amd64`) | ✅ Working |

*(If you successfully test this on another distro or version, feel free to open a PR or Issue to add it to the list!)*

---

## Quick Start Installation

1. **Connect your Canon LBP2900 / LBP2900B via USB** and power it on.
2. **Clone this repository:**
   ```bash
   git clone https://github.com/Lakshay-Gaur/Canon-LBP2900-Linux-Drivers-.git
   cd Canon-LBP2900-Linux-Drivers-
   ```
   *(Note: Update this URL if you rename the repository to remove the trailing hyphen.)*
3. **Run the installer script:**
   ```bash
   chmod +x install.sh
   ./install.sh
   ```
   *(Replace `install.sh` with your actual script or setup command if named differently.)*
4. **Verify the printer is detected:**
   ```bash
   sudo /etc/init.d/ccpd status
   ```

---

## Troubleshooting & FAQ

### 1. The printer is stuck on "Idle" or won't print
Check if the `ccpd` daemon is running and restart it:
```bash
sudo systemctl restart ccpd
```
If it still does not respond, unplug the USB cable, wait 5 seconds, plug it back in, and restart `ccpd`.

### 2. How do I check the printer status directly?
You can query the Canon CAPT status monitor with:
```bash
captstatusui -P LBP2900
```

### 3. Does this work with the Canon LBP2900B?
Yes. Both the **LBP2900** and **LBP2900B** use the same CAPT driver protocol and work with this setup.

### 4. Printing stopped after a system update
Restart the CUPS and `ccpd` services:
```bash
sudo systemctl restart cups
sudo systemctl restart ccpd
```

---

## Contributing

Found a bug, a distro quirk, or an easier fix?
1. Fork the repository
2. Create a feature branch (`git checkout -b fix/my-improvement`)
3. Commit your changes and open a Pull Request

If this repo saved you hours of troubleshooting, **please consider giving it a ⭐ star** so other Linux users can find it more easily on Google and GitHub!

---

## License

This project is open source. See the [LICENSE](LICENSE) file for details.
