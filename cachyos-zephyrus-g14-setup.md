# CachyOS Setup Notes — ASUS ROG Zephyrus G14 (Alan Walker Edition)

**Hardware:** Ryzen 9 5900HS + NVIDIA RTX 3050 Ti  
**Desktop Environment:** KDE Plasma  

---

## 1. Power Profile Switching (`asusctl` & ROG Control Center)

Install ASUS hardware utilities and disable `power-profiles-daemon` so `asusd` handles hardware profiles, fan curves, and AC/battery switching without daemon conflicts.

### Installation & Daemon Setup
```bash
sudo pacman -S asusctl rog-control-center
sudo systemctl disable --now power-profiles-daemon.service
sudo systemctl mask power-profiles-daemon.service
```

> **Important:** Reboot after running these commands so udev rules load cleanly and `Fn + F5` works properly.

### Recommended ROG Control Center Tweaks
* **Profile Hotkey:** Use `Fn + F5` to cycle between **Quiet**, **Balanced**, and **Performance**.
* **Battery Charge Limit:** Open **ROG Control Center -> Power** and set the limit to **80%** to protect battery health.
* **Auto-Switching:** In **Performance**, set your preferred defaults for **AC Power** (Balanced/Performance) and **Battery** (Quiet).
* **KDE Autostart (Optional):** Add **ROG Control Center** under **System Settings -> Autostart** so it launches minimized in the system tray on login.

---

## 2. Disabling CPU Boost

Disabling CPU boost caps the Ryzen 9 5900HS at its base clock (~3.0 GHz), dropping temperatures by ~10°C–15°C and reducing fan noise with minimal impact on GPU-bound games.

### Temporary Toggle (Test First)
```bash
# Disable boost immediately
echo 0 | sudo tee /sys/devices/system/cpu/cpufreq/boost

# Re-enable boost
echo 1 | sudo tee /sys/devices/system/cpu/cpufreq/boost
```

### Permanent Setup Across Reboots
```bash
echo 'w /sys/devices/system/cpu/cpufreq/boost - - - - 0' | sudo tee /etc/tmpfiles.d/disable-cpu-boost.conf
```

*To revert permanent disable:*
```bash
sudo rm /etc/tmpfiles.d/disable-cpu-boost.conf
```

---

## 3. Undervolting NVIDIA RTX 3050 Ti (LACT)

Undervolting via the voltage/frequency (VF) curve stops the GPU from hitting power/thermal limits, maintaining steady clocks with lower temperatures and virtually zero FPS loss.

### Install & Enable LACT
```bash
sudo pacman -S lact
sudo systemctl enable --now lactd
```

### Voltage / Frequency Curve Configuration
1. Make sure the RTX 3050 Ti is awake/active before launching **LACT**.
2. Open **LACT -> OC (Overclocking)** and open the **VF Curve Editor**.
3. **Target Sweet Spot:** Set **800 mV** to **1650 MHz** *(stock default at 800 mV is 1447 MHz)*.
   * *(Fallback if unstable in certain games: **1585–1600 MHz @ 800 mV** or **1650 MHz @ 825 mV**).*
4. **Flatten the Curve:** Flatten all voltage points to the right of `800 mV` to **1650 MHz** so the GPU never boosts past 800 mV.
5. **Apply & Verify:** Test stability in a demanding game for 15–20 minutes before enabling **Apply settings on boot** in LACT.

### Quick Monitoring Command
```bash
watch -n 1 nvidia-smi
```
