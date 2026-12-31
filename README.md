<div align="center">
  <img src="assets/banner.svg" alt="ezy — developer" width="100%" />
</div>

## About Me

I'm **ezy**, a developer focused on turning ideas into working software: Windows desktop tools, full-stack systems, automation scripts and web experiments.

I care about things that work end to end — a backend that does the real work, an interface that stays out of the way, and an installer or README so someone else can actually pick it up and use it.

## What I Focus On

- **Desktop & Tools** — native Rust + egui applications and C# / WinForms utilities for Windows: installers, tray mode and background operation.
- **Full-stack & Web** — Java 17 + Spring Boot REST APIs with Spring Security, JPA and Flyway, paired with React and Vite frontends.
- **Networking** — WireGuard and sing-box routing, TUN interfaces and process-scoped tunneling.
- **Scripts & Automation** — Lua and automation scripts for tooling and quick experiments.

## Featured Projects

### [EzyLauncher](https://github.com/Igor590/ezylauncher)

<a href="https://github.com/Igor590/ezylauncher">
  <img src="https://raw.githubusercontent.com/Igor590/ezylauncher/main/docs/screenshots/home.png" alt="EzyLauncher — lightweight Minecraft launcher written in Rust" width="100%" />
</a>

Lightweight, minimalist Minecraft launcher written **100% in Rust** with **egui** — no Electron, no telemetry. Manages instances for **Vanilla, Fabric, Quilt, Forge and NeoForge**, installs mods and modpacks from **Modrinth and CurseForge**, picks the right Java automatically and ships as a single portable executable.

[![Release](https://img.shields.io/badge/release-v0.1.0-FF2A2A?style=flat-square)](https://github.com/Igor590/ezylauncher/releases/tag/v0.1.0)
[![License](https://img.shields.io/badge/license-MIT-18181B?style=flat-square)](https://github.com/Igor590/ezylauncher/blob/main/LICENSE)
[![Rust](https://img.shields.io/badge/Rust-100%25-18181B?style=flat-square&logo=rust&logoColor=FF2A2A)](https://github.com/Igor590/ezylauncher)

### [Rustbench](https://github.com/Igor590/rustbench)

<a href="https://github.com/Igor590/rustbench">
  <img src="https://raw.githubusercontent.com/Igor590/rustbench/main/docs/screenshots/ezy/editor.png" alt="Rustbench - native Rust rebuild of Blockbench with CPM support, editing the ezy_Model model" width="100%" />
</a>

Native Rust rebuild of **Blockbench** with a Blockbench-style interface (same dark palette, fonts, layout and menu structure) — focused on speed and on full **Customizable Player Models (CPM)** plugin support, built with **egui 0.38 + wgpu 30** and no Electron. Edit / Paint / Animate modes, outliner with multi-select, properties tabs, UV and paint canvases, a timeline with CPM keyframe editing and all seven CPM animation interpolators, CPM extrude slab rendering, and texture atlas packing. Imports, edits, previews and exports `.cpmproject` and `.bbmodel` with every CPM property, animation and extra file preserved, plus OBJ/MTL/PNG, binary STL, glTF 2.0, Java Block/Item and Bedrock geometry exports from the File menu or the `--export` CLI.

Two real models ship as fixtures: **`red - BASE`** (133 cubes, 139 groups, 0 animations) imports in **~5.6 ms** and exports in **~2.8 ms**; the animated **`ezy_Model`** (100 cubes, 106 groups, 14 CPM animations, 4096x4096 UV over a 512x512 skin) imports in **~6.4 ms** and exports in **~3.3 ms** (medians of 300 runs). The viewport holds **144 FPS** with a **~1.3 ms** mesh rebuild, in a single **~18.5 MB** executable.

[![License](https://img.shields.io/badge/license-MIT-18181B?style=flat-square)](https://github.com/Igor590/rustbench/blob/main/LICENSE)
[![Rust](https://img.shields.io/badge/Rust-100%25-18181B?style=flat-square&logo=rust&logoColor=FF2A2A)](https://github.com/Igor590/rustbench)
[![egui + wgpu](https://img.shields.io/badge/UI-egui%20%2B%20wgpu-18181B?style=flat-square&logo=rust&logoColor=FF2A2A)](https://github.com/Igor590/rustbench)
[![CPM](https://img.shields.io/badge/format-CPM%20.cpmproject-18181B?style=flat-square)](https://github.com/Igor590/rustbench)
[![Tests](https://img.shields.io/badge/tests-48%20passing-18181B?style=flat-square)](https://github.com/Igor590/rustbench)

**[Ezy Discord Tunneling](https://github.com/Igor590/Ezy-Discord-Tunneling)** — Routes Discord traffic through a WireGuard tunnel on Windows. C# / WinForms with the sing-box engine, installer, system tray mode and auto-start.

**[Squad 44 — Financing System](https://github.com/Igor590/Squad-44-Bradesco)** — Full-stack financing system with a Java 17 + Spring Boot REST API (Spring Security, JPA, Flyway) and an integrated React/Vite frontend.

## Stack

![Stack](https://skillicons.dev/icons?i=rust,cs,java,cpp,js,ts,lua,react,vite,spring,git,github&theme=dark)

![Rust](https://img.shields.io/badge/Rust-2024-18181B?style=flat-square&logo=rust&logoColor=FF2A2A)
![egui](https://img.shields.io/badge/UI-egui%200.38%20%2B%20wgpu%2030-18181B?style=flat-square&logo=rust&logoColor=FF2A2A)
![C#](https://img.shields.io/badge/C%23-WinForms-18181B?style=flat-square&logo=dotnet&logoColor=FF2A2A)
![Java](https://img.shields.io/badge/Java%2017-Spring%20Boot-18181B?style=flat-square&logo=springboot&logoColor=FF2A2A)
![React](https://img.shields.io/badge/React-Vite-18181B?style=flat-square&logo=react&logoColor=FF2A2A)
![Networking](https://img.shields.io/badge/Networking-WireGuard%20%2F%20sing--box-18181B?style=flat-square&logo=wireguard&logoColor=FF2A2A)
![Windows](https://img.shields.io/badge/Desktop-Windows%2010%2F11-18181B?style=flat-square)

## Contact

<div align="center">
  <img src="https://img.shields.io/badge/Discord-ezy.xyz-18181B?style=for-the-badge&logo=discord&logoColor=FF2A2A" alt="Discord: ezy.xyz" />
  <a href="https://instagram.com/ezykkj"><img src="https://img.shields.io/badge/Instagram-ezykkj-18181B?style=for-the-badge&logo=instagram&logoColor=FF2A2A" alt="Instagram: @ezykkj" /></a>
  <a href="https://github.com/Igor590"><img src="https://img.shields.io/badge/GitHub-Igor590-18181B?style=for-the-badge&logo=github&logoColor=FF2A2A" alt="GitHub: Igor590" /></a>
</div>
