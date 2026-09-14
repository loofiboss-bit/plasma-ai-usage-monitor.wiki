# Installation Guide

AI Usage Monitor is engineered as a hybrid KDE Plasma 6 application consisting of two synchronized components:
1. **Frontend Plasmoid:** The declarative Kirigami/QML interface (`com.github.loofi.aiusagemonitor`).
2. **Native Qt 6 C++20 Plugin:** A compiled shared library (`AIUsageMonitorPlugin.so`) handling secure KWallet D-Bus communication, pinned TLS loopback daemon discovery, local SQLite database queries, and the Prometheus metrics server.

Both components must be installed and share the exact same version number (currently **`20.1.0`**).

---

## Supported Platforms & Methods

| Distribution / Platform | Recommended Method | Native C++ Plugin Included? |
| :--- | :--- | :---: |
| **Fedora Linux (40, 41, 42, Rawhide)** | Official COPR Package (`dnf`) | ✅ Yes |
| **Arch Linux / Manjaro / EndeavourOS** | AUR Package (`yay` / `paru`) | ✅ Yes |
| **Generic Plasma 6 / Source Build** | CMake Build (`install_bootstrap.sh`) | ✅ Yes |
| **KDE Store ("Get New Widgets")** | Store Plasmoid + Matching Plugin | ⚠️ Frontend Only (See Caveat) |

---

## 1. Fedora Linux (Official COPR)

The Fedora COPR repository provides automated, pre-compiled RPM packages containing both the Plasma 6 widget and the native C++ library.

### Installation:
```bash
sudo dnf copr enable loofitheboss/plasma-ai-usage-monitor
sudo dnf install plasma-ai-usage-monitor
```

### Post-Install Step:
Log out of your desktop session and log back in (or restart Plasmashell), then add **AI Usage Monitor** from the widget explorer.

### Upgrading:
```bash
sudo dnf upgrade plasma-ai-usage-monitor
```

### Checking Installed Version:
```bash
rpm -q plasma-ai-usage-monitor
```

### Clean Uninstallation:
```bash
sudo dnf remove plasma-ai-usage-monitor
sudo dnf copr remove loofitheboss/plasma-ai-usage-monitor
```
*(Note: Removing the RPM does not delete your encrypted KWallet keys or local history database).*

---

## 2. Arch Linux & Derivatives (AUR)

For Arch Linux, EndeavourOS, and Manjaro, use the official AUR package:

### Using an AUR Helper (`yay` or `paru`):
```bash
yay -S plasma-ai-usage-monitor
# or
paru -S plasma-ai-usage-monitor
```

### Manual PKGBUILD Build:
```bash
git clone https://aur.archlinux.org/plasma-ai-usage-monitor.git
cd plasma-ai-usage-monitor
makepkg -si
```

---

## 3. KDE Store ("Get New Widgets") & The Native Plugin Trap

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/plugin-recovery.png" alt="Native Plugin Recovery Screen" width="560"><br>
  <i>In-widget recovery screen: Triggers automatically if the frontend plasmoid cannot link against a matching native Qt plugin.</i>
</p>

### Important Caveat for KDE Store Users:
The KDE "Get New Widgets" store installer is sandboxed by design—it can only unpack QML plasmoid files into your user directory (`~/.local/share/plasma/plasmoids/`). **It cannot install system-level compiled C++ shared libraries**.

If you install AI Usage Monitor solely through the KDE Store without the matching native plugin installed on your system:
1. The widget will not crash into a blank void. Instead, it activates the **Plugin Recovery Screen** (shown above).
2. The recovery screen displays the detected plasmoid version, missing plugin state, and exact recovery instructions.
3. **To resolve:** Install the native package via Fedora COPR, Arch AUR, or run the guided source install below.

---

## 4. Guided Source Installation (All Distributions)

If your distribution does not offer pre-built packages, build directly from source.

### Build Dependencies:
* CMake ≥ 3.22
* Modern C++20 compiler (`g++` ≥ 12 or `clang++` ≥ 15)
* Qt 6.5+ (`qt6-base-devel`, `qt6-declarative-devel`, `qt6-network`, `qt6-sql`)
* KDE Frameworks 6 (`extra-cmake-modules`, `kf6-kwallet-devel`, `kf6-ki18n-devel`, `kf6-knotifications-devel`, `kf6-kcoreaddons-devel`, `libplasma-devel`)
* OpenSSL development headers
* Google Protocol Buffers (`protobuf-devel` & `protobuf-compiler`)
* SQLite 3

### Quick Automated Bootstrap:
The repository includes an interactive bootstrap script that verifies dependencies and builds the project:

```bash
git clone https://github.com/loofiboss-bit/plasma-ai-usage-monitor.git
cd plasma-ai-usage-monitor

# Optional: On Fedora, automatically install missing build dependencies:
./scripts/install_bootstrap.sh --method source --install-missing

# Standard build and installation:
./scripts/install_bootstrap.sh
```

### Manual CMake Build:
```bash
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/usr

cmake --build build --parallel $(nproc)
sudo cmake --install build
```

---

## 5. Session Reload & Verification

After installing or updating, restart Plasmashell to load the new binary into memory without rebooting your computer:

```bash
./scripts/reload_plasma.sh
# Or via systemd on modern Plasma 6:
systemctl --user restart plasma-plasmashell.service
```

### Verification Commands:
Run the diagnostic helper scripts to confirm that both layers are perfectly synchronized:

```bash
# Check installed versions and detection paths:
./scripts/show_installed_versions.sh

# Run the automated plasmoid smoke test:
./scripts/smoke_test_plasmoid.sh
```

### Resolving Version Shadowing:
If you previously installed from the KDE Store and later switched to the COPR/AUR system package, an old plasmoid in `~/.local/share/plasma/plasmoids/` will take precedence over the system package in `/usr/share/plasma/plasmoids/`.

To remove the stale user-local override:
```bash
kpackagetool6 --type Plasma/Applet --remove com.github.loofi.aiusagemonitor
./scripts/reload_plasma.sh
```
Open **Settings → Diagnostics** to confirm that both layers report `20.1.0` from the system layer.
