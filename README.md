<p align="center">
  <img src="./assets/phone.png" alt="Phone Info - OSINT & Lookup CLI Suite Banner" width="100%" />
</p>

<h1 align="center">Phone Info — OSINT & Lookup CLI Suite</h1>

<p align="center">
  <strong>Author:</strong> Elijah Atienza (CEO of TokemekiAi) &bull;
  <strong>Group:</strong> The Shadow Group &bull;
  <strong>Version:</strong> 2.1.0 &bull;
  <strong>Release Date:</strong> 2026-12-06
</p>

---

## About Phone Info

**Phone Info** is an animated terminal-based OSINT and lookup suite featuring a centered yellow ASCII dragon emblem, side-by-side tool panels, loading and policy animations, single-account storage at `/root/accounts/phoneuser.data` (with a 2-hour live lock after 10 failed login attempts and owner verification via `ElijahAtienza`), and **100 categorized tools (10 categories &times; 10 tools each)**.

---

## Installation (Download Tools-installer First)

> **Important:** Download and set up **`https://github.com/kalilinux175/Tools-installer.git`** first before accessing **Phone Info**.

```bash
# 1. Download and run Tools-installer first
git clone [https://github.com/kalilinux175/Tools-installer.git](https://github.com/kalilinux175/Tools-installer.git)
cd Tools-installer
ls -la
# Run the installer script inside Tools-installer according to its instructions

# 2. Download Phone Info and install Python dependencies
cd ..
git clone [https://github.com/](https://github.com/)<YOUR_GITHUB_USER>/<YOUR_REPO>.git
cd <YOUR_REPO>
pip install requests phonenumbers pillow

# 3. Run Phone Info (use sudo if writing to /root/accounts/phoneuser.data)
sudo python3 phone_info.py
