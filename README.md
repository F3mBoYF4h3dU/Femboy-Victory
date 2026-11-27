# VIctory — Auto-Tuned Fork (`F3mBoYF4h3dU`)

A Windows DirectX 12 compatibility layer for running Xbox Series titles natively from user-supplied files, enhanced with **automatic hardware profiling (`auto-tune`)**, **two-stage submission unfolding (`victory-unfold`)**, and **release LTO + native CPU optimizations**.

> **Disclaimer:** This repository contains **no game files, assets, or copyrighted title code**. You must supply your own legally obtained dump. This project is not affiliated with or endorsed by any game developer or publisher.

---

## What's New in This Fork

* **Built-in Hardware Auto-Tune (`victory auto-tune` & `scripts/auto-tune.ps1`):**
  * Automatically detects host **CPU thread count**, **system RAM**, **GPU vendor (NVIDIA / AMD)**, and **dedicated VRAM** via DXGI / WMI.
  * Computes optimal `VICTORY_*` parameters (worker thread count, output resolution `720p` / `1080p` / `1440p`, card buffer sizing, batching limits, and ambient lighting balance) with **zero hardcoded paths**.
  * Generates a portable **`Start-VIctory-AutoTuned.bat`** launcher that works both inside this repository and as a standalone folder anywhere on Windows.
* **Two-Stage Submission Unfolding (`victory-unfold`):**
  * Unfolds completed recording batches outside the main queue mutex and pre-unfolds ready submissions on a dedicated worker thread (`victory-unfold`) while `victory-submit` dispatches to D3D12, reducing queue contention and frame-time spikes.
* **Release Compiler Profile (`Cargo.toml` & `.cargo/config.toml`):**
  * Configured with fat LTO (`lto = "fat"`), single codegen unit (`codegen-units = 1`), and native host CPU instruction sets (`target-cpu=native`).

---

## Quick Start

### 1. Build from Source
Requirements: **Windows 10/11 x64**, a **Direct3D 12 GPU** (Shader Model 6.6 + Mesh Shaders), the **Rust toolchain** (`rust-toolchain.toml`), and **MSVC C++ Build Tools** with a Windows SDK.

```powershell
cargo build --release --locked -p victory
```

### 2. Generate Your Portable Auto-Tuned Launcher
Run the built-in hardware profiler to inspect your system and generate **`Start-VIctory-AutoTuned.bat`**:

```powershell
.\target\release\victory.exe auto-tune --write-bat
```

*(Add `--boats` if you need GPU-to-CPU texture read-back enabled for water buoyancy).*

### 3. Launch the Title
You can start the title in any of three ways:
* **Drag & drop** `game_scarlett_master.exe` onto **`Start-VIctory-AutoTuned.bat`**.
* Set `VICTORY_GAME_DIR` (or `VICTORY_GAME_EXE`) in your environment variables and double-click **`Start-VIctory-AutoTuned.bat`**.
* Run the PowerShell auto-tuner directly:
  ```powershell
  .\scripts\auto-tune.ps1 -Exe "D:\Games\MyDump\game_scarlett_master.exe"
  ```

### Optional: Pre-warm Shader & Pipeline Cache
To eliminate shader compilation stutters after a driver or build update:

```powershell
.\target\release\victory.exe warm --used
```

---

## Known Visual & Performance Notes

* **NVIDIA (`Wave32`) GPUs:** Transmissive shaders (`ptfx_PS_Transmission`) may show purple tinting on certain glass/foliage surfaces, and software `-RayTracing` is disabled by default in `auto-tune` for stability and frame-rate consistency.
* **Memory:** **32 GB RAM** (with a fixed 48–64 GB NVMe pagefile) or **64 GB RAM** is recommended for open-world streaming.

---

## Credits

This project builds upon the work of the original creators and contributors:

* **VIctory** by **Marvisak** and contributors — core loader, runtime HLE services, Direct3D 12 backend, and GCN/RDNA-to-DXIL shader recompiler.
* **`codec-d/cool_fox`** (`codec_d`) — `pareto-residency` Windows build, portable launcher, and upstream optimizations (building on `fxceless/victory-fork`, `DexNom/VIctory`, `Belobug/VIctory-Belobug-AMD`, `FQY55kai/ZJOU-VICTORY`, `myokex/victory-amd`, and `Geckomacabre`).
* **`F3mBoYF4h3dU`** — native hardware `auto-tune` CLI & portable launcher integration, `victory-unfold` queue concurrency improvement, and release build tuning.

## License

Licensed under **GPL-3.0-or-later** (see `LICENSE` and `docs/asset-policy.md`).
