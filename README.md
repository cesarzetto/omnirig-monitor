# ⚡ OmniRig Monitor — Portable All-in-One Hardware, Disk & Network Suite

[English (EN)](README.md) · [Português (PT-BR)](README.pt-BR.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Backend-Rust_1.100+-orange.svg)](https://www.rust-lang.org/)
[![Tauri v2](https://img.shields.io/badge/Framework-Tauri_v2-24c8db.svg)](https://v2.tauri.app/)
[![Platform](https://img.shields.io/badge/Platform-Windows_10%2F11_x64-0078D6.svg)](#)
[![Portable Size](https://img.shields.io/badge/Binary_Size-~3.1_MB-22c55e.svg)](#)

**OmniRig Monitor** is a **100% portable (single `.exe` / `.zip`)**, ultra-lightweight desktop suite built with **Rust + Tauri v2**. It consolidates essential PC diagnostics, disk benchmarking, storage analysis, and LAN monitoring tools into one fast interface with near-**0% idle CPU** usage.

![OmniRig Dashboard Preview](prints/omnirig_1.jpg)

---

## 🎯 Why OmniRig?

Instead of installing and opening 6 or 7 separate utilities whenever you need to diagnose a machine, **OmniRig** bundles them into a single **~3 MB** portable executable that runs from a USB drive or any folder:

| Traditional Tool | OmniRig Module | Key Highlights |
| :--- | :--- | :--- |
| **CPU-Z** | 🧠 **CPU & Cores** | Model, physical/logical core counts, average frequency, and per-thread load bars. |
| **HWiNFO64** | 🌡️ **Sensors & Thermals** | Continuous **Current**, **Min**, **Max**, and **Critical** thermal telemetry. |
| **MSI Afterburner** | 🚀 **Performance & OSD** | FPS/frametime tracking, visual **OSD Overlay** simulator, and low-latency profiles. |
| **Task Manager / RAMMap** | 💾 **Memory & Processes** | Physical RAM and Swap/Pagefile charts + on-demand Top 15 resource-consuming processes. |
| **CrystalDiskMark** | 💿 **Disk Health & Benchmark** | Mounted partition health + native **SEQ1M** (R/W) and **RND4K** (`MB/s` & `IOPS`) benchmarks. |
| **WinDirStat / WizTree** | 🗂️ **Disk Analyzer** | Fast Rust directory scanner with proportional **Treemap** blocks and folder rankings. |
| **Angry IP Scanner** | 🌐 **LAN & Port Scanner** | Live RX/TX throughput monitor + async (`tokio`) `/24` (254-IP) subnet scanner. |

---

## 🏗️ Low-Overhead Architecture

```mermaid
flowchart LR
    subgraph Frontend ["UI Layer (Native WebView2)"]
        A["Sidebar & Cards Grid"]
        B["Float32Array Ring Buffers"]
        C["HTML5 Canvas 2D Sparklines"]
    end

    subgraph IPC ["Tauri v2 IPC Bridge"]
        D["invoke('get_telemetry')"]
        E["invoke('run_disk_benchmark')"]
        F["invoke('scan_subnet')"]
        G["invoke('analyze_directory')"]
    end

    subgraph Backend ["Rust Native Engine (Ring 3 / Win32)"]
        H["Mutex<System> (Zero-Alloc Refresh)"]
        I["Tokio Async TCP/Port Prober"]
        J["Direct File I/O Benchmark"]
    end

    A --> B --> C
    A <--> D & E & F & G
    D <--> H
    E <--> J
    F <--> I
```

### 4 Performance Pillars
1. **Zero-Allocation Polling:** Both Rust (`Mutex<System>`) and frontend (`Float32Array` with `copyWithin`) allocate buffers once at startup.
2. **No Heavy WMI Loops:** Queries native OS APIs directly via the `sysinfo` crate.
3. **Lazy Process Enumeration:** Full process-tree scans only run when the **Memory & Processes** card is expanded.
4. **Automatic Background Hibernation:** Minimizing the window or pausing the sidebar interval suspends Canvas rendering (`0.0%` CPU/GPU).

---

## 🖥️ User Interface

- **Left Sidebar:** Switch between **Home / All Cards** and any individual module, and tune polling rate (`500ms`, `1000ms`, `2.5s`, or `Paused`).
- **Smart Card Grid (Home):** Live summaries and 60-cycle sparklines for all modules simultaneously.
- **Maximized Mode (`⛶` / `🗗`):** Expand any card to full workspace width for detailed tables, controls, and active tools.

---

## 🚀 Download & Run (Portable)

1. Open the **[Releases](../../releases)** tab.
2. Download `OmniRig-Portable-v0.1.0.zip` (**~1.3 MB**).
3. Extract and run `OmniRig-Portable.exe` on Windows 10/11 x64 (no installer or admin rights required for standard usage).

---

## 🛠️ Build from Source

### Prerequisites
- **Rust Toolchain** (`rustup`, `cargo`, `rustc` 1.80+)
- **Visual Studio 2022 C++ Build Tools** (*Desktop development with C++*)
- **Microsoft Edge WebView2 Runtime** (pre-installed on Windows 10/11)

```powershell
git clone https://github.com/cesarzetto/omnirig-monitor.git
cd omnirig-monitor

# Optimized Release build (LTO + Strip enabled)
cargo build --release --manifest-path src-tauri/Cargo.toml

# Output binary:
# src-tauri/target/release/omnirig-monitor.exe
```

---

## 📂 Project Structure

```text
omnirig-monitor/
├── docs/github-actions-ci.yml   # Windows portable CI/CD pipeline
├── prints/omnirig_1.jpg         # Official UI screenshot
├── src-tauri/                   # Rust backend & Tauri v2 config
├── ui/                          # HTML/CSS/JS frontend & Canvas sparklines
├── CHANGELOG.md                 # Version history (SemVer)
├── CONTRIBUTING.md              # Contribution guide
├── LICENSE                      # MIT License
├── README.md                    # English documentation
└── README.pt-BR.md              # Documentação em Português (PT-BR)
```

---

## 📄 License

Distributed under the **MIT** License. See [LICENSE](LICENSE) for details.

Developed by **César Zeneratto** ([@cesarzetto](https://github.com/cesarzetto)).
